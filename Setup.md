You will need to create the [Cast application](https://cast.google.com/publish/) and obtain an ID in order to use the Cast functionality.
You should provide the necessary information for the application in order for cast to work (package name for Android, and iTunes ID and bundle ID for iOS). You do not have to provide the information for the platform you do not plan to use your application on.

While the application is not yet published in the cast console, you will have to manually add the Serial Numbers for the Cast devices you plan to test on. Therefore, you should publish the Cast application (in the Cast console) as soon as possible for the Unity application to be able to detect and interact with all Cast devices.

***Note!*** It can take up to several days after the App ID creation in the Cast console before the applications using it will be able to detect the Cast devices. It will also take several days after the Cast application publishing before the Unity application will be able to detect all of the nearby Cast devices, not only the ones that are manually added in the Cast console.

After the initial setup is complete, you can move on to the Cast functionality integration into your Unity application.
Make sure you provide the same package name in the Unity project that is registered in the Cast console.

[CastManager](https://github.com/NinevaStudios/unitycastdocs/wiki/CastManager.cs) class is the main entry point for the Cast integration into your Unity project.

***Note!*** You should add the Access Wifi Information capability in XCode project after building with Unity in order for the Cast functionality to work correctly!

For Android you will need to enter the correct package name in the Cast/Android/AndroidManifest.xml file.