## Module 1: Scan Process

### Change 1: There is a new callback function added in **'GProScanListener'** Listener for the scan process

    @Override
    public void onScanModulesList(List<String> moduleList) {
        Log.d(TAG, "Number of modules available: " + moduleList.size());
        // Returns a list of module names available for scanning the selected vehicle
    }

### Change 2: Call **'selectScanModuleList(List<String> moduleList)'** function

    gProScanProcess.selectScanModuleList(moduleList);
You can choose to display the list of module names to the user for selection, any number of modules can be selected for scan. After selection, call this function with the list and the scan process continues as before. 

*NOTE - If you want to keep the process as it is, and only want to perform full scan, you can directly call **'selectScanModuleList(List<String> moduleList)'** function with the module list returned in **'onScanModulesList(List<String> moduleList)'***  


## Module 2: Clear Process

### Change 1: There is a new callback function added in **'GProScanListener'** Listener for the clear process

    @Override
    public void onClearModulesList(List<String> moduleList) {
        Log.d(TAG, "Number of modules available: " + moduleList.size());
        // Returns a list of module names available for clearing the selected vehicle
    }

### Change 2: Call **'selectClearModuleList(List<String> moduleList)'** function

    gProScanProcess.selectClearModuleList(moduleList);
You can choose to display the list of module names to the user for selection, any number of modules can be selected for clear codes. After selection, call this function with the list and the clear process continues as before. 

*NOTE - If you want to keep the process as it is, and only want to perform full clear, you can directly call **'selectClearModuleList(List<String> moduleList)'** function with the module list returned in **'onClearModulesList(List<String> moduleList)'***  
