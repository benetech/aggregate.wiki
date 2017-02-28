There are three ways in which ODK Survey can connect to ODK Aggregate:

 
1. Using the ODK Aggregate 1.x pipeline - the same that ODK Collect uses.

 

2. Using the ODK Sync, which is Alpha software that allows you to sync data collected by the ODK 2.0 tools with an ODK Aggregate instance.

Beginning with the rev 2xx series of ODK 2.0 tools, we have replaced this with the ODK Services APK (which provides the sync, database, and internal web server functionality to all of the other tools). There is a straight note saying that ODK Sync is now obsolete here.

 
3. Using the ODK Services, which is a program that handles database access, file access, and data synchronization services between all the ODK 2.0 applications. It also allows you to sync data collected by the ODK 2.0 tools with an ODK Aggregate instance. To synchronize data between devices ODK Services rev 206 requires ODK Aggregate v1.4.12. It will not work with earlier versions of ODK Aggregate.

The Services application can be used to reset the Aggregate instance with the data that is on a tablet or to sync the data on the tablet with the what is currently on the Aggregate instance.

Unlike ODK Collect, where individual forms can be added and removed at will, ODK Services and the ODK 2.0 tools are organized around coherent, complete, "user applications" consisting of a set of interrelated data tables and forms.


Links: 

ODK Services overview: https://opendatakit.org/use/2_0_tools/previous-distribution/services-rev-206/
ODK Sync APK: https://opendatakit.org/downloads/download-info/odk-sync-apk/
Topic related with issue on ODK Community Group: https://groups.google.com/forum/#!searchin/opendatakit-developers/survey$20aggregate%7Csort:relevance/opendatakit-developers/8TPJp7rf8zc/Ryl0qZ_PymEJ