### Problem:

  facing crash as a result of missing applicationId variable in targeted platform **android-23**

    java.lang.RuntimeException: Unable to get provider com.google.firebase.provider.FirebaseInitProvider:
    java.lang.IllegalStateException: Incorrect provider authority in manifest. 
    Most likely due to a missing applicationId variable in application's build.gradle.

### Solution: 

just add the following snippet in plugin **build.gradle** file to add applicationId dynamically to main gradle  

    import java.util.regex.Pattern

    android {               
    defaultConfig {
        applicationId = doExtractStringFromManifest("package")
    
      }
  
    }



    def doExtractStringFromManifest(name) {
         def manifestFile = file('AndroidManifest.xml')
         def pattern = Pattern.compile(name + "=\"(\\S+)\"")
         def matcher = pattern.matcher(manifestFile.getText())
         matcher.find()
         return matcher.group(1)
    }


you can also add it manually to the main gradle file as 

    applicationId "your_application_id"