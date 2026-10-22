This update (SDK version **0.9.0**) makes the SDK use **one Bluetooth connection** for VIN checks, scans, clears and live data, makes every run end in **exactly one callback that says what happened**, and adds two optional listeners: one gives you the **VIN of a fault scan**, the other tells you **which live readings a vehicle supports**.

Most of it changes behaviour that an existing integration may rely on. Read *Module 3* (stopping), *Module 4* (the callbacks) and *Module 5* (VIN checks) before you upgrade. The new listeners (*Modules 6 and 7*) are optional.

## What to check before you upgrade

1. **If you run VIN checks, implement `onVinFailed` and `onVinAbrupted`.** A VIN check that fails or is stopped no longer ends in `onVinCompleted`, and these two have empty defaults.
2. **A lost connection now arrives as Failed, not Abrupted** (`onScanFailed`, `onClearFailed`, `onLiveScanFailed`). Abrupted now means only that your app stopped the run.
3. **`forceStop()` during live data now ends in `onLiveScanAbrupted`**, not `onLiveScanCompleted`.
4. **Starting an operation while another one is running now fails at once** when the SDK manages the connection.
5. **A VIN of 17 identical characters is reported as no VIN.**

## Module 1: One connection for every stage (SDK-managed connection)

This module is about the connection the SDK opens itself, when you create `new GProScanProcess(context)` or `new GProLiveScanProcess(context)` and the SDK shows its scanner list. With a connection you pass in through `GProDeviceConnection` (Chapters 7, 8 and 12), your app owns the connection and nothing in this module changes.

Before 0.9.0, every process object connected to the scanner on its own. A classic Bluetooth OBDII scanner accepts only one connection, so a VIN check, a scan and a live data screen that were each a separate object needed a `forceStop()` in between.

From 0.9.0, the SDK keeps **one** connection and every process object uses it:

    GProScanProcess gProScanProcess = new GProScanProcess(context);
    gProScanProcess.initVinCheck(makeName, registrationNumber, jobCardId);
    // ... onVinCompleted ...
    gProScanProcess.initScan(makeName, registrationNumber, jobCardId);
    // ... onScanCompleted ...

    // another screen, another object, no forceStop() in between:
    GProLiveScanProcess gProLiveScanProcess = new GProLiveScanProcess(context);
    gProLiveScanProcess.initLiveScan(makeName, modelName, variantName, registrationNumber, jobCardId);

- **When a connection is reused.** The open connection is reused while it is still up and points at the scanner the user selected. Otherwise the SDK closes it and connects again. Choosing a different scanner (**'selectScanner()'**) closes the old connection first.
- **No scanner dialog.** When the connection is reused, the SDK does not show its scanner dialog. **'onScannerConnectionCompleted'** and **'onLiveScanScannerConnectionCompleted'** still fire.
- **DPF regeneration** (Chapter 11) still uses its own connection. It closes an idle SDK connection before it opens its own, and your scan and live data objects connect again the next time they start. It does not start while another operation is running: it reports **'onDpfFailed'**.

## Module 2: One operation at a time

The scanner runs one operation at a time. While an operation is sending commands to the scanner, **starting another one fails at once**, whether you start it on the same process object or on another one.

The failure callback of the operation you tried fires, with the message **"Another operation is already in progress; end it before starting a new one"**:

| You tried | Callback |
|---|---|
| `initVinCheck(...)` | `onVinFailed` |
| `initScan(...)` | `onScanFailed` |
| `initClearCodes(...)` | `onClearFailed` |
| `initLiveScan(...)` | `onLiveScanFailed` |

The operation that was already running is not affected. Two things to know -
1. The callback can arrive **before the `init...()` call returns**, so do not assume your code after the call runs first.
2. Start the next operation after the running one's final callback (Completed, Failed or Abrupted), or end the running one first: **'endLiveScan()'**, **'abruptEndScan()'**, **'abruptEndClearCodes()'** or **'abruptEndVinCheck()'**.

A run that is waiting between steps, for example for your module selection, does not hold the connection. If another operation is sending commands when that run needs it, the run ends in its Failed callback with the operation's usual "failed to start" message.

*A connection you pass in through `GProDeviceConnection` already worked this way. See Chapter 12, Step 4.*

## Module 3: Stopping with `forceStop()`

**'forceStop()'** was introduced in [Chapter 7](https://github.com/zymbia-carpm/garagepro_sdk/wiki/Chapter-7:-Wired-UART-Transport-and-Force-Stop-%28v0.3.5-update%29). From 0.9.0 it behaves like this -

    gProScanProcess.forceStop(new GProConnectionClosedListener() {
        @Override
        public void onConnectionClosed(String message) {
            // this object can start a new run from here
            gProScanProcess.initScan(makeName, registrationNumber, jobCardId);
        }
    });

1. **It ends whatever operation is running on the connection** (SDK-managed connection), except in the case in point 2. That operation reports its own Abrupted callback. Then the connection closes. The connection is already closed when `forceStop()` returns, and **'onConnectionClosed'** follows. A running DPF regeneration ends with **'onDpfFailed'**.
2. **On an object that has nothing running, it leaves a just-started run alone.** While another object has a run on the connection that started in the last 30 seconds, at any step from connecting to scanning, `forceStop()` stops only the object you called it on. The connection and the other run carry on, and **'onConnectionClosed'** still follows for the stopped object. So a `forceStop()` in the previous screen's `onStop()`, or in its `onDestroy()` when that screen finishes, does not end the next screen's run. A run that started earlier, for example one that a closed screen left running, is stopped as in point 1, so a `forceStop()` on any object still cleans it up. A screen that stays open behind the new one gets its `onDestroy()` much later, and a `forceStop()` there then ends whatever is running: call `forceStop()` from `onStop()`, or only on the object whose run you want to end.
3. **Idle objects stay usable.** They connect again the next time they start.
4. **The same object can start again after `onConnectionClosed`,** with an `init...()` call. A `select...()` call on a stopped object is ignored. In the SDK-managed mode it connects to the scanner again. With a connection you pass in, the handle is released, and a released handle is single-use: **every** process object built on it has to be rebuilt with a new **'GProDeviceConnection'**.
5. **A start before `onConnectionClosed` is turned away** through that operation's failure callback, with the message "Still stopping; start again after onConnectionClosed".
6. **On a scan or live object, `forceStop(listener)` always notifies its listener**, including on a repeated call, and at once if the close has already completed. The form without a listener gives no close callback. It is safe to call from any thread.
7. **The Abrupted callback of a run that had something to upload usually arrives after `onConnectionClosed`**, because it waits for the upload. If you start a new run from inside `onConnectionClosed`, you can see the previous run's Abrupted callback during the new run.
8. **An object whose run was ended by another object's `forceStop()`** gets its Abrupted callback, but you get no `onConnectionClosed` for it, and a start on it is turned away with "Still stopping" until its own close completes (up to about half a second). To know when it can start again, call `forceStop(listener)` on it as well. That stops nothing more, and the listener hears the close.
9. **When `forceStop()` closes the connection, another object's run that is between steps is not stopped** (vehicle lookup, command fetch, module selection). That run ends in its Failed callback when it next needs the connection. A connection attempt that the stop cuts ends as a failed connection (the scanner dialog's connection error, or **'onScannerConnectionFailed'**).
10. `selectScanner()` during a stop reports "Still stopping" through **'onScannerConnectionFailed'**.
11. **`selectScanner()` while any operation is sending commands is refused** through **'onScannerConnectionFailed'**, with "Another operation is already in progress; end it before choosing a scanner", and the connection is left alone. While a run is only waiting between steps, it works as before.

## Module 4: Every run ends in exactly one callback

For a VIN check, a fault scan, clear codes and live data, each run ends in **exactly one** of three callbacks -

| Flow | Completed | Failed | Abrupted | Your app stops it with |
|---|---|---|---|---|
| VIN check (`GProScanProcess`) | `onVinCompleted` | `onVinFailed` | `onVinAbrupted` | `abruptEndVinCheck()`, `forceStop()` |
| VIN check (`GProLiveScanProcess`) | `onVinCompleted` | `onVinFailed` | `onVinAbrupted` | `abruptEndVinCheck()`, `forceStop()` |
| Fault scan | `onScanCompleted` | `onScanFailed` | `onScanAbrupted` | `abruptEndScan()`, `forceStop()` |
| Clear codes | `onClearCompleted` | `onClearFailed` | `onClearAbrupted` | `abruptEndClearCodes()`, `forceStop()` |
| Live data | `onLiveScanCompleted` | `onLiveScanFailed` | `onLiveScanAbrupted` | `forceStop()` (`endLiveScan()` ends in Completed) |

- **Completed** means the run finished normally. For live data, that is **'endLiveScan()'**. A VIN check that finishes without finding a VIN is also Completed: `decodedVin` is null.
- **Failed** means the run ended on its own: the connection to the scanner was lost, the adapter stopped responding, a vehicle or command lookup failed, or another operation was already in progress.
- **Abrupted** means your app stopped the run, at any stage: connecting, vehicle lookup, module selection or while it was sending commands. A stop for an operation that is not running on that object is ignored.

**Endings with no final callback.** These still have only their own callback, as before: the scanner never connects (**'onScannerConnectionFailed'**), authentication fails (**'onScanAuthenticationFailure'**, **'onLiveScanAuthenticationFailure'**), and a permission or Bluetooth prompt is declined (**'onPermissionFailure'**, **'onLiveScanPermissionFailure'**). Backing out of the SDK's scanner list counts as Exit and ends the run with **'onScannerConnectionFailed'**.

**Timing.** Callbacks arrive on the main thread. When you stop a run on the main thread and the run has nothing to upload yet (for example it is still connecting or looking up the vehicle), its final callback runs **inside your stop call**. A run that has something to upload delivers its final callback after the upload attempt, later on the main thread.

**In the SDK's own dialogs**, the error and Bluetooth prompts can no longer be dismissed with back or an outside tap: the user must choose a button, so a run cannot be left without a callback.

**With a connection you pass in** (Chapter 12), a connection that was made and is later lost fires **'onScannerConnectionFailed'** first, and the run's Failed callback follows. Start the next run after the Failed callback: a run started from inside **'onScannerConnectionFailed'** is rejected as busy. On a dead connection both callbacks can arrive inside your own `select...()` or `init...()` call.

**Live data after End.** If you select a module again after **'endLiveScan()'**, a new live data session starts. If the scanner connection is down by then, the new session ends with **'onLiveScanFailed'**; start again with **'initLiveScan(...)'**.

## Module 5: VIN checks and blank VINs

### Implement `onVinFailed` and `onVinAbrupted`

Before 0.9.0, a VIN check always ended in **'onVinCompleted'**, even when it failed or was stopped. From 0.9.0 it ends in the callback that matches what happened (Module 4). **'onVinFailed'** and **'onVinAbrupted'** have empty defaults, so **a VIN check that fails or is stopped gives your app no callback at all unless you implement them.**

With `GProScanListener`:

    @Override
    public void onVinFailed(String makeName, String registrationNumber, String jobCardId, String message, int ucmId) {
        // the VIN check ended on its own, for example the connection was lost
    }

    @Override
    public void onVinAbrupted(String makeName, String registrationNumber, String jobCardId, String message, int ucmId) {
        // your app stopped the VIN check: abruptEndVinCheck() or forceStop()
    }

With `GProLiveScanListener` the two methods also carry the model and variant:

    @Override
    public void onVinFailed(String makeName, String modelName, String variantName, String registrationNumber, String jobCardId, String message, int ucmId) { }

    @Override
    public void onVinAbrupted(String makeName, String modelName, String variantName, String registrationNumber, String jobCardId, String message, int ucmId) { }

### Blank VINs are reported as no VIN

When a control unit has never had its VIN programmed, it answers with a blank placeholder: 17 identical characters, such as `00000000000000000`. From 0.9.0 the SDK treats a VIN made of 17 identical characters as **no VIN**, everywhere -
1. **'onVinCompleted'** (in both listeners) gets `decodedVin == null`.
2. **'GProScanVin'** (Module 6) has a null VIN and the status **STATUS_NOT_PROGRAMMED**.
3. The VIN is not sent with the scan record.

The VIN also no longer carries over from one vehicle to the next, and a scan that finishes offline keeps its VIN when it syncs.

## Module 6: The VIN of a fault scan (`GProScanVinListener`)

A fault scan reads the vehicle's VIN as its first step. Register a listener to receive it as soon as that step ends, before the first module is scanned:

    gProScanProcess.setScanVinListener(new GProScanVinListener() {
        @Override
        public void onScanVinRead(GProScanVin scanVin) {
            if (GProScanVin.STATUS_READ.equals(scanVin.getStatus())) {
                String vin = scanVin.getVin();
                // show the VIN while the scan carries on
            } else {
                // scanVin.getVin() is null: see the status below
            }
        }
    });
    gProScanProcess.initScan(makeName, registrationNumber, jobCardId);

**'GProScanVin'** is in the package **'com.zymbia.garageprosdk.dataContracts'**.

| Method | Returns |
|---|---|
| `getVin()` | The VIN, or null unless the status is `STATUS_READ` |
| `getStatus()` | One of the four statuses below. More may be added in later versions. |
| `getMakeName()`, `getRegistrationNumber()`, `getJobCardId()` | The values the scan was started with |
| `getLocalScanId()` | The same id as `gProScanProcess.getLocalScanId()` |

| Status | Meaning |
|---|---|
| `STATUS_READ` | A VIN was read. |
| `STATUS_NOT_PROGRAMMED` | No VIN was read, and at least one control unit answered with a blank placeholder. The vehicle's VIN was never programmed. |
| `STATUS_NO_ANSWER` | The VIN step finished, but no control unit returned a VIN. |
| `STATUS_STOPPED` | The scan ended before its VIN step finished, and no VIN had been read by then. The scan's own Failed or Abrupted callback follows. |

When it fires -
1. At most once per scan started with **'initScan(makeName, registrationNumber, jobCardId)'**, on the main thread, whether or not a VIN was found.
2. If the scan ends after you selected its modules but before its VIN step finished, it still fires (`STATUS_STOPPED`), before the scan's own final callback. It does not fire if the scan ends before you selected its modules, for example when the scanner connection fails.
3. **'initScan(int ucmId)'** has no VIN step and never fires it.
4. It can be called from inside **'abruptEndScan()'** or **'forceStop()'**, so do not start a new run from it.
5. Pass `null` to **'setScanVinListener(...)'** to unregister.

It is a separate interface, so your **'GProScanListener'** implementation compiles unchanged. A VIN check started with `initVinCheck(...)` still reports its VIN in **'onVinCompleted'**.

## Module 7: Which live readings does this vehicle support? (`GProLiveDataSupportListener`)

The live data catalogue of a module lists every reading the SDK knows, whether or not this vehicle answers it. Register a listener to find out which ones it supports, and offer only those:

    private GProLiveDataSupport mSupport;     // a field of your activity

    gProLiveScanProcess.setLiveDataSupportListener(new GProLiveDataSupportListener() {
        @Override
        public void onLiveDataSupportChecked(GProLiveDataSupport support) {
            mSupport = support;
        }
    });
    gProLiveScanProcess.initLiveScan(makeName, modelName, variantName, registrationNumber, jobCardId);

    @Override
    public void onLiveScanModuleCommandList(HashMap<Integer, String> commandList) {
        for (Map.Entry<Integer, String> reading : commandList.entrySet()) {
            if (mSupport != null && !mSupport.isSupported(reading.getKey())) continue;
            // offer this reading
        }
    }

**'GProLiveDataSupport'** is in the package **'com.zymbia.garageprosdk.dataContracts'**. Its ids are the keys of the command list.

| Method | Returns |
|---|---|
| `getModuleName()` | The module the check was for |
| `getStatus()` | One of the four statuses below |
| `isCheckComplete()` | True when the status is `STATUS_COMPLETE` |
| `getSupportedIds()` | Readings the vehicle reports as supported |
| `getUnsupportedIds()` | Readings the vehicle reports as not supported: polling them returns no value |
| `getUncheckedIds()` | Readings that could not be checked. Keep offering them. |
| `isSupported(int commandId)` | True for supported and unchecked readings, false otherwise |

| Status | Meaning |
|---|---|
| `STATUS_COMPLETE` | Every checkable reading was checked. |
| `STATUS_PARTIAL` | Some checkable readings could not be checked (no answer, or the time limit ran out). |
| `STATUS_UNAVAILABLE` | The vehicle did not answer the check. Nothing was checked. |
| `STATUS_NOT_CHECKED` | No check could run: there are no checkable readings in this module, the check is not available, there is no answer yet and the connection is down or busy with another step, or the previous check had not finished within the wait. This is the result for heavy commercial vehicles. |

How it works -
1. **When it fires.** Each time you select a module with **'selectLiveScanModule(...)'**, on the main thread, just before **'onLiveScanModuleCommandList'**. While the listener is registered, the selection waits for a short check of the vehicle before the command list arrives. The wait is usually 1 to 3 seconds, but can reach about 20 seconds when the adapter is barely answering, so **show a progress indicator after the module tap and ignore further module taps until the command list arrives**. If you call **'forceStop()'** or **'endLiveScan()'** inside **'onLiveDataSupportChecked'**, no command list follows. Without the listener, nothing changes.
2. **The list is not filtered for you.** **'onLiveScanModuleCommandList'** still carries the full list, and the SDK polls exactly the readings you select with **'selectLiveScanModuleCommands(...)'**.
3. **Unchecked readings.** Only standard OBD readings can be checked. Battery voltage, manufacturer-specific readings and any reading the vehicle gave no answer about are *unchecked*. They are worth offering, and `isSupported(...)` returns true for them.
4. **The vehicle is asked once per live scan.** A module selected later in the same live scan, also while readings are running, is checked against that answer with no extra wait. If the answer does not cover it, the vehicle is asked again when the connection is free, or the module is checked as far as the answer goes (`STATUS_PARTIAL`) while readings are running. A quick repeat tap waits for the earlier check. If the vehicle gave no answer at all, the next selection asks again.
5. Pass `null` to **'setLiveDataSupportListener(...)'** to unregister.

It is a separate interface, so your **'GProLiveScanListener'** implementation compiles unchanged.

## Live data keeps one session

If you select readings again while a live data session is running, the session continues: it keeps its one record, and the new readings are added in order.

## Upgrade

    implementation ('com.github.zymbia-carpm:garagepro_sdk:v0.9.0') {
        transitive = true
    }

*NOTE — Your existing `GProScanListener` and `GProLiveScanListener` implementations compile unchanged, but the behaviour changes at the top of this chapter apply to every integration. The full list is in the [v0.9.0 release notes](https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.9.0).*
