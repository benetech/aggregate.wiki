ODK Survey

ODK Survey is a data collection application based upon HTML, CSS and Javascript. It is the next generation ODK Collect, part of the ODK 2.0 Android tools suite. Forms in ODK Survey are HTML. The look of the forms can be controlled by using CSS and adding new prompt widgets by writing Javascript.
Once you have finalized a survey, you can upload the filled-in form to ODK Aggregate (or any OpenRosa 1.0 compatible server). This uses the same unidirectional submission mechanism as ODK Collect.
It is required to install ODK Core onto device before attempting to run Survey. ODK Tables and ODK Sync also integrate well with ODK Survey, but are not mandatory.

GitHub link: https://github.com/opendatakit/survey

Differences between Survey and Collect

Survey is the next generation Collect.
Unlike with ODK Collect, with ODK Survey, you can have multiple forms editing and referencing the same data table.
Forms created with XLSXConverter only work with ODK Survey and are not compatible with ODK Collect.
ODK Survey cannot read or display the forms created for ODK Collect.
The 2.0 tools do not impose a strict sequential advancement through a form like ODK Collect; form designers can allow users to traverse a form in any order, yet impose validation of collected data prior to traversing into subsequent steps in a workflow.
The 2.0 tools use HTML, Javascript and CSS to specify the layout of nearly all the screens viewed by the data collectors. 
ODK Survey only works on Android 4.1 and newer devices.
ODK Survey allows you to revise already-submitted data, but, if you attempt to submit it again using the ODK 1.0 mechanisms, the updates will be rejected.
 The ODK 2.0 tools support the collaborative sharing of survey data across devices, and the updating and submission of changes to previously-collected data (i.e., follow-up surveys) via a bi-directional synchronization protocol; this contrasts with the uni-directional device-to-server submission pathway of ODK Collect.

Tasks, which can be done within ODK Survey

User can select from image choices instead of text choices
Intra-survey calculation
​​​​​​Location input via GPS and visual map
Capture of video and audio
Drawing capture
Upload of survey data to hosted ODK Aggregate instance
Multiple form selection from within an application