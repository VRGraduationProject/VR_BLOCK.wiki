## Environment setting
 ### 1. Installation
 - Gear VR apps in the form of APK files that are not registered in the store must be included in the build to include a signature file that can be obtained from the Oculus Developer Center.
 - In your Google Play Store, write down your device's Device ID with an app that can verify your Device ID, such as https://play.google.com/store/apps/details?id=com.redphx.deviceid
 - Log in at https://developer.oculus.com/osig/ on the Oculus website and write down your Device ID.
 - The received signature file can be used every time you perform gear VR test on this mobile phone.
 - Download the Oculus utilities from the Oculus website at https://developer.oculus.com/downloads/game-engines/1.3.2/Oculus_Utilities_for_Unity_5/ and import them into an empty project.
 - Like at #4 into the Assets \ Plugins \ Android \ assets folder. (If not, create it)
 - Check virtual reality enabled in the other setting of the player setting.
 - The mobile platform is the target platform, and the texture is set to ETC2.
 - After build, move to mobile and install / run APK.
 - If you get a security error, the OSIG file is wrong.
 ### 2. Start projcet
 - 