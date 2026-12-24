This chapter explains how to run the SDK on an **NLC400 BLE scanner** that your app connects to
itself: VIN check, full scan, clear codes and **live data**. NLC400 support was added in SDK
version 29 (**0.3.2**); live data needs **0.6.6** or later (see *Requirements*).

Your app owns the Bluetooth permissions, the device scan and the BLE connection. You hand the
connected scanner to the SDK, and the SDK runs every diagnostic over it without showing any dialogs
or permission prompts of its own. Results and failures arrive through the same
**'GProScanListener'** / **'GProLiveScanListener'** callbacks described in *Chapter 3* and
*Chapter 5*.

## Requirements

- **SDK 0.6.6** or later. On earlier versions, standard OBD live values such as engine speed and
  coolant temperature come back empty on this scanner. We recommend the latest version (see
  *Upgrade*).
- **An authenticated session.** Call `GProAuthentication` as described in
  [Chapter 2: Authentication](https://github.com/zymbia-carpm/garagepro_sdk/wiki/Chapter-2:-Authentication),
  using the integration token issued to you for this mode. With any other token, every operation
  ends in `onScanAuthenticationFailure` / `onLiveScanAuthenticationFailure` with
  "Master authentication failed".
- **Bluetooth permissions held by your app.** On Android 12 and above these are `BLUETOOTH_SCAN`
  and `BLUETOOTH_CONNECT`. The SDK never requests them.

## Step 1: Connect to the scanner

Create the connection with the scanner's GATT UUIDs, then connect using the SDK's callback:

    GProDeviceConnection connection = GProDeviceConnection.forBle(
            UUID.fromString("0000d0f0-0000-1000-8000-00805f9b34fb"),   // service
            UUID.fromString("f3ef0320-f04f-47b0-4620-4921b116d133"),   // write characteristic
            UUID.fromString("6825da15-2f00-8b21-6967-d1508b232801"));  // notify characteristic

    BluetoothGatt gatt = device.connectGatt(context, false, connection.getGattCallback());
    connection.attachGatt(gatt);

*`device` is the scanner's `BluetoothDevice`, taken from your own BLE scan. The UUIDs above are the
NLC400's.*

*Newer scanner firmware answers on a second notify characteristic. From **0.18.0** you name it as a
fourth argument; see* A second notify characteristic (0.18.0) *below.*

While the connection is attached:

- Pass **`connection.getGattCallback()`** to `connectGatt` exactly as returned. Do not wrap it or
  substitute your own callback.
- Call **`attachGatt(gatt)`** straight after `connectGatt`.
- The SDK discovers the services and turns on notifications itself. Do not run your own GATT
  operations on this `gatt`.
- The SDK never disconnects or closes the `gatt`. That stays with your app (see *Step 5*).

You can start an operation straight away. The SDK waits up to 15 seconds for the scanner to become
ready before it reports a connection failure.

## Step 2: VIN check, full scan and clear codes

Pass the connection to **'GProScanProcess'** and call the functions you already use:

    GProScanProcess gProScanProcess = new GProScanProcess(context, connection, scanListener);

    gProScanProcess.initVinCheck(makeName, registrationNumber, jobCardId);    // read the vehicle VIN
    gProScanProcess.initScan(makeName, registrationNumber, jobCardId);        // full fault scan
    gProScanProcess.initClearCodes(makeName, registrationNumber, jobCardId);  // clear fault codes

The callbacks are the ones described in
[Chapter 3: Scan and Clear Process](https://github.com/zymbia-carpm/garagepro_sdk/wiki/Chapter-3:-Scan-and-Clear-Process).

## Step 3: Live data

Pass the same connection to **'GProLiveScanProcess'**:

    GProLiveScanProcess gProLiveScanProcess = new GProLiveScanProcess(context, connection, liveListener);
    gProLiveScanProcess.initLiveScan(makeName, modelName, variantName, registrationNumber, jobCardId);

From here the flow is the one in Steps 4 to 8 of
[Chapter 5: Live Data Scan Process](https://github.com/zymbia-carpm/garagepro_sdk/wiki/Chapter-5:-Live-Data-Scan-Process):

1. `onLiveScanModulesList(moduleList)` gives the modules. Pick one with
   `selectLiveScanModule(moduleName)`.
2. `onLiveScanModuleCommandList(commandList)` gives that module's commands. Pick the ones to run
   with `selectLiveScanModuleCommands(commandList)`.
3. `onLiveScanResultUpdate(resultHashMap)` then delivers fresh values repeatedly, until you stop.
4. `endLiveScan()` ends the session and saves the readings gathered so far. Live data does not end
   on its own.

## What is different from the SDK-managed flow

- **Skip the activity launchers.** Step 2 of *Chapter 3* and *Chapter 5* (activity result launchers
  and forwarding `onRequestPermissionsResult`) is not needed.
- **No SDK screens.** The SDK shows no scanner list and no Bluetooth or permission prompts.
  `onPermissionRequest` / `onPermissionFailure` and `onLiveScanPermissionRequest` /
  `onLiveScanPermissionFailure` are not called.
- **Errors arrive as callbacks.** Where the SDK-managed flow would show an error dialog, you receive
  the failure callback instead, for example `onLiveScanFailed(...)` for live data.
- `onScannerConnectionCompleted` / `onLiveScanScannerConnectionCompleted` still tell you when the
  SDK has started talking to the scanner.

## Step 4: One operation at a time

One connection can carry a VIN check, a scan, clear codes and live data one after another. You do
not need to reconnect in between.

The scanner runs one operation at a time. Let the current one finish, or end it (for example with
`endLiveScan()` or `abruptEndScan()`), before starting the next. An operation started while another
is still running is refused straight away through its failure callback, with the message
"Another operation is already in progress".

## Step 5: Stop and disconnect

**Force stop.** `forceStop()` on either process stops the current operation immediately and
releases the connection, as described in
[Chapter 7](https://github.com/zymbia-carpm/garagepro_sdk/wiki/Chapter-7:-Wired-UART-Transport-and-Force-Stop-%28v0.3.5-update%29).
A connection that has been force-stopped cannot be used again: close the `gatt` and connect again
with a new `GProDeviceConnection`.

**When you are finished with the scanner:**

    connection.release();
    gatt.disconnect();
    gatt.close();

**If the scanner disconnects** during an operation, the operation ends with an error callback.
Reconnecting is up to your app: connect again with a new `GProDeviceConnection` (Step 1), then start
the operation again.

## What the NLC400 supports

| Function | On the NLC400 |
|---|---|
| VIN check | Yes |
| Full scan and clear codes | Yes |
| Live data | Yes, on SDK 0.6.6 or later |
| Battery voltage (live data) | Not available; the reading shows no value |
| K-Line modules | Yes, see *Chapter 9* and *K-Line Start Communication* below |

## K-Line Start Communication (0.8.4)

From **0.8.4** the SDK opens each K-Line control unit with the scanner's Start Communication command
(`$apkss`) before reading it, following the scanner's K-Line Start Communication documents.

If a scanner does not acknowledge the command, for example because its firmware predates it, the SDK
reads K-Line as in 0.8.3 for the rest of that connection. From **0.8.5** it does so only after two
K-Line control units in a row go unacknowledged and only if the scanner has never acknowledged the
command on that connection; scanners with firmware SV 2.39 or later always keep using it. To use
the 0.8.3 behaviour on every scanner, turn it off **before creating the connection**:

    GProDeviceConnection.setNlc400KlineStartCommunicationEnabled(false);

The scanner takes 8 to 10 seconds to open a K-Line control unit, and the SDK waits up to 12 seconds
for it, after first waiting for the scanner to be ready. Leave that wait at its default unless we ask
you to change it:

    GProDeviceConnection.setNlc400KlineStartTimeoutMs(0);   // 0 = the built-in 12 seconds

Both settings are static, affect the whole process, and have no effect on CAN control units.

## Closing K-Line sessions (0.11.0)

The scanner keeps a K-Line control unit's session open until it is told to close it. From
**0.11.0**, when a scan moves from one K-Line control unit to the next, the SDK first closes the open
session with the scanner's session-close command (`$tmendcan#`) and waits for the scanner to confirm
it. It does the same before the scan moves on to CAN control units. This applies to scans, clearing
codes and live data, and needs no code changes.

This needs scanner firmware **SV 2.41** or later. On earlier firmware the SDK reads K-Line as in
0.10.1. Waiting for the confirmation takes at most 3 seconds each time.

From **0.12.0** the SDK also closes the session of a control unit that did not answer, before it
opens the next one. If the scanner still refuses to open a control unit, the SDK closes the open
session and asks once more. On scanner firmware **SV 2.42** and **SV 2.43**, earlier SDK versions
could read no fault codes from the K-Line control units asked after one that is not fitted to the
vehicle, so use 0.12.0 or later with that firmware.

## Missing fault codes on firmware SV 2.42 and 2.43 (0.13.0)

From **0.13.0** the SDK reads two kinds of fault codes that earlier versions could leave out of a
scan with the NLC400:

- **K-Line.** On scanner firmware **SV 2.42** and **SV 2.43**, a K-Line control unit that is fitted
  could be reported as not answering, and its fault codes were then missing. On some vehicles this
  was the engine.
- **CAN.** A control unit that had two or more stored fault codes could be left out of the scan
  result, although the same control unit was read correctly on another scan of the same vehicle.

Both apply to scans, clearing codes and live data, and need no code changes. Use 0.13.0 or later
with that firmware.

A scan of a K-Line vehicle can take up to about a minute longer, because control units that were
left out before are now read. A scan of a CAN-only vehicle can take a few seconds longer.

## Scans while the scanner is busy (0.14.0)

Earlier, a K-Line control unit that could not be opened the first time it was asked was left out for
the rest of the scan. On some vehicles this was the engine, in particular when the scan was made with
the engine running. From **0.14.0**:

- The SDK asks such a control unit once more later in the scan, and asks it again whenever it is
  seen answering. A control unit that is not fitted to the vehicle is not asked again.
- A K-Line request finishes as soon as it is answered. With the engine running it could take 6
  seconds each time.
- A K-Line address that is not fitted takes about 3 seconds less.

This applies to scans, clearing codes and live data, and needs no code changes.

A scan made with the engine running can still miss a K-Line control unit. For a complete result,
scan with the ignition on and the engine off.

## K-Line control units that fail to open, and repeat scans on one connection (0.15.0)

Earlier, on some scanners a K-Line control unit could fail to open although it is fitted and
working, and its fault codes were then missing from the scan. On some vehicles this was the engine.
From **0.15.0**:

- The SDK gives the scanner a short pause before it opens a K-Line control unit.
- If the control unit still does not open, the SDK tries once more a few seconds later and then
  moves on to the next control unit. A control unit that is not fitted to the vehicle is not tried
  a second time.
- Every scan, clear, VIN check and live-data run asks all control units again. Earlier, when your
  app kept the scanner connected and started another scan, a K-Line control unit that had not
  opened in the earlier scan was not asked again.

This applies to scans, clearing codes and live data, and needs no code changes.

A scan that includes K-Line control units takes longer: about 3.5 seconds each time the SDK opens
one. Where a vehicle's scan includes several, this can add up to about a minute. Scans with no
K-Line control units are unchanged.

For a complete result, scan with the ignition on and the engine off. Your app should send nothing
else to the scanner while a scan, clear, VIN check or live-data run is in progress.

## K-Line control units the scanner has opened (0.17.0)

Earlier, on some scanners the SDK did not recognise that a K-Line control unit had opened. It then
moved on to the next control unit, and the first one's fault codes were missing from the scan. On
some vehicles this was the engine. From **0.17.0**:

- The SDK recognises a K-Line control unit that the scanner has opened and reads it.
- On those scanners a K-Line control unit that is not fitted to the vehicle is tried once instead
  of twice, which saves roughly 20 seconds for each such control unit in the vehicle's scan.

This applies to scans, clearing codes and live data, and needs no code changes.

For a complete result, scan with the ignition on and the engine off. Your app should send nothing
else to the scanner while a scan, clear, VIN check or live-data run is in progress.

## A second notify characteristic (0.18.0)

Newer NLC400 firmware answers on a second notify characteristic as well as the first. Earlier the
SDK listened on one, so a scan on such a scanner could come back with no results. From **0.18.0**
`forBle` takes the second characteristic as a fourth argument, and the SDK listens on both:

    GProDeviceConnection connection = GProDeviceConnection.forBle(
            UUID.fromString("0000d0f0-0000-1000-8000-00805f9b34fb"),   // service
            UUID.fromString("f3ef0320-f04f-47b0-4620-4921b116d133"),   // write characteristic
            UUID.fromString("6825da15-2f00-8b21-6967-d1508b232801"),   // notify characteristic
            UUID.fromString("00001603-0000-1000-8000-00805f9b34fb"));  // second notify characteristic

- **One call for every scanner.** If a scanner does not have the second characteristic, the SDK
  listens on the first alone. Your app does not need to know which firmware a scanner carries.
- With `null` as the fourth argument, the call is the same as the three-argument `forBle`, which
  is unchanged.
- The rest of *Step 1* is the same: pass `connection.getGattCallback()` to `connectGatt` exactly as
  returned, then call `attachGatt(gatt)`. The SDK turns on notifications for both characteristics
  itself.

The second UUID above is the one on the newer NLC400 firmware. If your scanner supplier gives a
different one, pass theirs.

This applies to the VIN check, scans, clearing codes and live data. The callbacks and results are
unchanged.

## Control units missing from a scan (0.18.1)

Earlier, on some vehicles, Ford and Honda among them, a scan could complete without the replies of
some CAN control units, and their fault codes were then missing. On Ford this affected control units
other than the engine, such as Parking Assist, ABS and Airbag. On Honda it could affect every
control unit, the engine included. From **0.18.1** the SDK receives these replies.

This applies to scans, clearing codes and live data, and needs no code changes. The callbacks and
results are unchanged.

We recommend scanning again any Ford or Honda vehicle whose earlier scan on this scanner showed no
fault codes, with the ignition on and the engine off.

## Troubleshooting

If a scan or live data comes back empty, turn on diagnostic logging **before creating the
connection**, repeat the scan and send us the Logcat output (tag `GProDiag`) together with the
vehicle's registration number:

    GProDeviceConnection.setDiagnosticLogging(true);

Off by default. Leave it off in production.

## Upgrade

    implementation ('com.github.zymbia-carpm:garagepro_sdk:v0.18.1') {
        transitive = true
    }

*NOTE — If you are upgrading from 0.4.1 or earlier, read the breaking changes in the
[v0.6.0 release notes](https://github.com/zymbia-carpm/garagepro_sdk/releases/tag/v0.6.0) first.
Among them, all listener callbacks are now delivered on the main thread.*
