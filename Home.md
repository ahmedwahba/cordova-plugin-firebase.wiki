
## Phone Authentication
**BASED ON THE CONTRIBUTIONS OF**
[IOS](https://github.com/silverio/cordova-plugin-firebase) & [ANDROID](https://github.com/apptum/cordova-plugin-firebase)
,Also [the last one](https://github.com/jestcastro/cordova-plugin-firebase)

**Important:**

*FOR IOS: SETUP YOUR PUSH NOTIFICATIONS FIRST, AND VERIFY THAT THEY ARE ARRIVING TO YOUR PHYSICAL DEVICE BEFORE YOU TEST THIS METHOD. USE THE APNS AUTH KEY TO GENERATE THE .P8 FILE AND UPLOAD IT TO FIREBASE.
WHEN YOU CALL THIS METHOD, FCM SENDS A SILENT PUSH TO THE DEVICE TO VERIFY IT.*

### getVerificationID

This method sends an SMS to the user with the SMS_code and gets the verification id you need to continue the sign in process

```
window.FirebasePlugin.getVerificationID("+573123456789",function(id) {
                console.log("verificationID: "+id);

            }, function(error) {             
                console.error(error);
            });
```

Using Ionic2?
```
  (<any>window).FirebasePlugin.getVerificationID("+573123456789", id => {
          console.log("verificationID: " + id);
          this.verificationId = id;
        }, error => {
          console.log("error: " + error);
        });
```


### verifyPhoneNumberWithCode

This method to complete phone number authentication process by signing in user to firebase and return success with the credential if there a need to be verified later.

```
window.FirebasePlugin.verifyPhoneNumberWithCode(verifyId, code,function(res) {
                console.log(res);
                // res.success : flag for success sign in to firebase
                // res.credential : firebase authentication credential  

            }, function(error) {             
                console.error(error);
            });
```

### signOut

This method to sign out user from current firebase session

```
window.FirebasePlugin.signOut();
```
