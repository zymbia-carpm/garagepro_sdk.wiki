This SDK is hosted on github and can be integrated through jitpack.io repository. Please follow the below steps - 

### Step 1: Add jitpack.io repository
Add the following code in your project level **'build.gradle'** file at the end: 

    allprojects {
        repositories {
            mavenCentral()
            maven {
                url "https://jitpack.io"
            }
        }
    }

### Step 2: Add GaragePro SDK dependency
Add the following code in your app level **'build.gradle'** file: 

    implementation ('com.github.zymbia-carpm:garagepro_sdk:v0.0.1') {
        transitive = true
    }
Sync your project now.  
     
That's it! This will integrate GaragePro android SDK into your project and you're free to use any public functions available.  

*NOTE – There are enterprise authentication tokens required for this SDK to work, please contact us for more information at fix@carpm.in*