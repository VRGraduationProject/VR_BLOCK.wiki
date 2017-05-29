# Introduction  

## Project Outline
### 1. Environment          
 - Visual Studio, Unity 3D, Samsung Gear VR, Android Studio, joystick pad
### 2. Team                
 - 왕규봉, 최지영, 김광선
### 3. Development peoriod
 - 2016.04.01 ~ 2016.12.06
### 4. Description        
 - This is an Educational VR game for elementry school students. 
 - Player can look virtual world with VR and control with joystick pad. 
 - Our app is expected to improve the space perception ability and creativity by stacking the blocks.
 - Kids are concentraited easily because it is a game. 
### 5. Game objective
 - User should stack cube looking some slices of block.
 - If user builds cube correctly, stage is cleared.
 - Stages are composed with three levels.
 - If all level are cleared, game is done.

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