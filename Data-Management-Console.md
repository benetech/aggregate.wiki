“Data Management Console: Basic data management platform to allow for quickly editing received records and exporting collected data in CSV/JSON format for further analysis. Regional Managers should only have access to records form their region. Cohort Managers have access to all data.” - description from the Product Requirement Document.

 
Data Management Console will rely on ODK Aggregate, however it has to be modified to meet the requirements.

The main task would be to adjust the look of the data console as the required one differs from the default visualization of data within the ODK Aggregate. Main changes will be throughout the UI.

Additionally, there would have to be a distinction of the rights for a specific types of users to define which data should be available for them to be displayed as the Regional Manager should only be able to view the records for a region and the Cohort Manager would be able to view all of the data within the system.

Currently, ODK Aggregate enables user to export data to the JSON and CSV files so this functionality should be ready to use out of the box.

The main lack of the abilities of the ODK Aggregate is that user does not have the possibility to edit the uploaded surveys. This definitely would have to be added.

 
User story on the project space: https://bugs.benetech.org/browse/ODK-23

Download link: https://opendatakit.org/downloads/

Source code of the ODK Aggregate: https://github.com/opendatakit/aggregate

Live demo of ODK Aggregate: https://opendatakit.appspot.com/Aggregate.html