What are the gaps in ODK 2.0?

Errors when syncing to Aggregate

Switching language in app designer (Survey) is not working

ODK Aggregate some video files are not working Google Chrome and Safari

Select option is not working when keyboard is open on Survey

ODK Aggregate loses data if submission batches are not sequential

 

As we can see most gaps and bugs are in ODK Aggregate and ODK Survey.

You can find more issues with ODK 2.0 there: https://github.com/opendatakit/opendatakit/issues/1254

 

What are the main risks in using ODK 2.0?

ODK 2.0 Surveys are definitely more complex and require more effort to design. There "Application Designer" that can be installed locally, and ithelps with the process, but there's a different set of rules and it takes some work to gain that competence.

There is no possibility to convert forms from ODK Collect format to ODK 2.0 format.

Forms created with XLSXConverter only work with ODK Survey and are not compatible with ODK Collect.

Works only on Android version 4.1 and higher.

ODK Survey require ODK Services for sync with ODK Aggregate - there can be problem to prepare one application “SecureApp”.

Odk is in beta, a lot of issues, not stable (with release candidates, odk team will commit to providing manual or automated migration paths to future releases).

 

 

Is there any support for web (non-mobile) collection?

ODK does not support non-mobile collection. To be able to collect data via PC we would have to use Android Emulator i.e. Leapdroid.

 

 

How much, potential use cases, can benefit from ODK 2.0?

Real use case for ODK 2.0 tools: “I have a workflow for field data collection where users will fill-in the partial form and then at later stage they will finalize the form. Field monitoring officers should be able to see the form which they have filled in partially. My problem is when they send the form on the server, it is deleted locally form their mobile and they can no more edit the form.” Bi-directional sync with the server can resolve this problem and give possibility to reload the survey data in mobile from the ODK server for the review or re-editing.

It is hard for people to write forms at the lower level detail of an XML file, which is why the XLSX file standard developed to define the survey. limitations of document-based XML was too restrictive for the user-directed-navigation, data-revision and data-reporting use cases odk team is aiming to address with the ODK 2.0 tools.

ODK Scan is an Android application that uses the device’s camera and specialized code to automatically digitize written data from paper forms.

ODK Table allows convenient pre-populating data

Shared database allows scan forms with ODK Scan, then edit it in ODK Survey and visualize it with ODK Tables

no repeat groups, but use linked tables to represent nested (or peer) relationships.

collect sensitive data: peoples opinions on government, on their safety, human rights abuses - ability to encrypt stored data on mobile and on server and secure data transmission with odk 2.0

The cold chain is a complex sequence of refrigeration equipment used to ensure that vaccines retain the correct temperature during transport and storage. Collecting and disseminating accurate and timely data regarding a country’s cold chain improves resource-allocation and planning, but cold chain inventories are currently mostly paper-based systems that contain large amounts of inaccurate or out-of-date information. Replacing the paper-based system with ODK 2.0 could improve the speed and reliability of the inventory update process. For example, remote field workers could use Tables to automatically download the most up-to-date subset of cold chain data for a site from Aggregate, and use Survey to enter any new refrigerator information. Sensors could be used to continuously monitor the temperatures of refrigerators at the site, and the worker could use Tables to visualize this data and check for anomalies. Finally, the worker could use Scan to digitize paper-based records that track the number of vaccines administered at this site to improve stock monitoring and resupply. All of these tasks could be performed quickly on-site and the data made immediately available to decision-makers and stakeholders

Retaining a cloud service (Aggregate) as both a datastore and a store-and-forward communications nexus enables robust peer-to-peer operations in intermittent and lowconnectivity environments

 

What are the best use cases for ODK 2.0?

Potential use cases wil benefit from extended functionality of ODK 2.0 i.e.:

query a database in the middle of a survey to populate a list of choices

modify the layout and look of the question screen

collect longitudinal data, linking data collected last year with data you collect this year

bi-directional data sync

reference one survey to another

Use case examples:

Using Sensors to monitor breast milk pasteurization that deactivates contaminants

Using Scan to digitize paper based vaccine information in Mozambique

 

Which use cases are not compatible with ODK 2.0?

Real use case: “display real time stream of data on website online via any odk api, such that when ever one fills in a form it is real time and someone can see it remotely”. There is no monitoring or observation of actions on the device with odk 2.0

Controlling the form list on ODK Survey when using linked forms since the user should only see the main form.