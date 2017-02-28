The following steps provide you to update the data on the Android emulator/device after making some changes in the Designer App, for example the look of a certain view. There is no need to turn off the emulator/device or create another one while executing these steps*.

1. Run the `zipFile.sh` from the main directory of the Designer App. This script creates two .zip files: config.zip - where definitions of forms are stored and a system.zip with the look of the views. The easiest way is to generate them directly to the folder where these .zip files are located within the Survey App - `/SoldeveloODK-App/survey_app/src/main/res/raw`. Go to the main folder of the Designer App where you would find the zipFile.sh script and run something similar to this: `./zipFile.sh -s ~/SoldeveloODK-App/survey_app/src/main/res/raw`

2. Rebuild Survey App.

3. Run emulator.

4. Delete the `opendatakit` directory from your Android emulator/device from shell or by clicking on the emulator/device.

5. Run Services App.

6. Run Survey App.

7. Sync with the server from the Services App or upload forms from designer. This would create necessary directories. You would probably have to adjust the ServerUrl from where the data is fetched if you want to sync.

*The steps probably could be improved but these work and it is a fairly quick solution. On the other hand, these steps are equivalent to the hard reset of the apps.