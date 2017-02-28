Uploading form on Phone

Check if adb sees your phone (in command line type adb devices). This step is not necessary if you are using emulator from Android Studio. Ensure that all of your ODK tools have been Force Closed. Do this via the Settings / Apps screen. Use OI File Manager to delete the /sdcard/opendatakit directory Run command line Go to Designer's repository folder type: grunt adbpush-default-app

If you want to add only your form go to your app-designer folder then app/config/tables and delete all folders from there before converting and saving your own form from application.

From this site you can also download exampleForm.xlsx and find instructions how to create your own form.


Uploading form on emulator

1. Run emulator.

2. Ensure that Services and Survey App are Force Stopped.

3. Delete the /sdcard/opendatakit directory.

4. Run command line.

5. Go to Designer's repository folder and type: 
grunt adbpush-default-app

6. Run Services.

7. Run Survey App.


Setting location on emulator (Android Studio):

If you want to specify your own location on emulator you have to:

1. Run emulator.

2. Go to extended controls.

3. In tab Location you can put coordinates: Logtitude, Latitude and Altitude

4. Press SEND buttom.
