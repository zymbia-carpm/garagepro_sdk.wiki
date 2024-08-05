This chapter explains how to run live data scan process. Please make sure that [Chapter 2: Authentication](https://github.com/zymbia-carpm/garagepro_sdk/wiki/Chapter-2:-Authentication) is implemented and the SDK is authenticated successfully before you proceed with this chapter.   
**Also this feature is implemented in SDK version 10 (0.1.0) and later.**


### Step 1: Instantiate **'GProLiveScanProcess'** class
    Context context = <YourActivity>.this;
    GProLiveScanProcess gProLiveScanProcess = new GProLiveScanProcess(context);
There is only one parameter required to instatiate **'GProLiveScanProcess'** class - 
1. **Context** -> Pass the activity context in which this class is instantiated and used.

### Step 2: Initialize Activity Launchers 
*(You can skip this step if already done for Scan or Clear process, but just keep in mind that these result launchers should be available in the activity where you are using this Live Data Scan feature.)*  

    private ActivityResultLauncher<Intent> mBtResultLauncher;
    private ActivityResultLauncher<Intent> mSettingsResultLauncher;
    .
    .
    .
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        ....
        ..
        .
        initializeActivityLaunchers();
    }
    
    private void initializeActivityLaunchers() {
        mBtResultLauncher = registerForActivityResult(
                new ActivityResultContracts.StartActivityForResult(),
                result -> {
                    if (result.getResultCode() == Activity.RESULT_OK) {
                        Log.i(TAG, "Bluetooth Enabled!");
                        if (mGProLiveScanProcess != null)
                            mGProLiveScanProcess.checkPermissions();
                    } else {
                        Log.i(TAG, "Bluetooth NOT Enabled!");
                        onLiveScanPermissionFailure("Your bluetooth is not ENABLED!");
                    }
                }
        );

        mSettingsResultLauncher = registerForActivityResult(
                new ActivityResultContracts.StartActivityForResult(),
                result -> {
                    if (result.getResultCode() == Activity.RESULT_OK) {
                        Log.i(TAG, "Permission given!");
                        if (mGProLiveScanProcess != null)
                            mGProLiveScanProcess.checkPermissions();
                    } else {
                        Log.i(TAG, "Permission denied!");
                        onLiveScanPermissionFailure("Near by devices, bluetooth and location permissions needed for searching and connecting with OBDII scanner.");
                    }
                }
        );
    }

    @Override
    public void onRequestPermissionsResult(int requestCode, @NonNull String[] permissions, @NonNull int[] grantResults) {
        super.onRequestPermissionsResult(requestCode, permissions, grantResults);
        mGProLiveScanProcess.onRequestPermissionsResult(requestCode, permissions, grantResults);
    }

First create two global ActivityResultLauncher objects - 
1. **mBtResultLauncher** -> This result launcher is to get activity result callback when the SDK checks if the bluetooth is enabled on the device or not.
2. **mSettingsResultLauncher** -> This result launcher is to get activity result callback when the SDK opens device settings page to let the user enable the location and near by devices permissions, so that the SDK is able to connect to the scanner.  

In the onCreate() function of your activity, please call **initializeActivityLaunchers()** function before you start with the live data scan process.  
*NOTE - Please copy the above **initializeActivityLaunchers()** function and **onRequestPermissionsResult()** as it is in your activity.*  

### Step 3: Call **'initLiveScan(String makeName, String modelName, String variantName, String registrationNumber, String jobCardId)'** function
    String makeName = <Make/Manufacturer Name>;
    String modelName = <Model Name>;
    String variantName = <Variant Name>;
    String registrationNumber = <Registration Number/License Plate Number>;
    String jobCardId = <Unique Job Card ID>;
    gProLiveScanProcess.initLiveScan(makeName, modelName, variantName, registrationNumber, jobCardId);
Parameters required for calling **'initLiveScan(...)'** function are -
1. **Make Name** -> This is the make or manufacturer name of the vehicle being scanned, for example Maruti Suzuki, Hyundai, Honda etc.
2. **Model Name** -> This is the model name of the vehicle scanned, for example Baleno, Scorpio, Elite i20 etc.
3. **Variant Name** -> This is the variant name of the vehicle scanned, for example Delta AMT, S10, Asta etc.
4. **Registration Number** -> This is the registration number or the license plate number of the vehicle being scanned.
5. **Job Card ID** -> This is a unique ID used to identify which job card this scan will belong to, or to create a connection between a job card, vehicle and it's scan report/data.  

When you call the **'initLiveScan(...)'** function, the SDK will perform a series of checks and steps before the live data scan starts - 
1. **Authentication Check** -> The scan process begins with an authentication check to ensure that the user is authorized to access the GaragePro SDK functionalities.
2. **Permissions Check** -> The SDK initiates checks for location and nearby devices permissions. These permissions are crucial for identifying and connecting to nearby Bluetooth scanners. If the required permissions are not granted by the user, the process halts and returns a failure callback. Permission dialogs and their callbacks are handled by the SDK itself.
3. **Bluetooth Status Check** -> After obtaining necessary permissions, the SDK checks the Bluetooth status on the device. If Bluetooth is disabled, the SDK prompts the user to enable Bluetooth before proceeding further.
4. **Connect to Bluetooth Scanner** -> Once Bluetooth is enabled, the SDK opens a Bluetooth OBDII scanners dialog, displaying a list of available OBDII scanners. The user selects a scanner from the list and initiates the connection process by pressing **'Connect'**.
5. **Start Scanning Process** -> Upon successful connection to the selected scanner, the SDK begins the scanning process. It fetches all the modules available for live data scan and returns a list of module names to the calling activity.  
6. **Display Live Scan Modules** -> The callback function is **onLiveScanModulesList** 
