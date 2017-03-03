
## Reset the ODK Aggregate Server

1. Stop tomcat
1. Delete and recreate the database
1. Delete cookies in the web browser
1. Start tomcat
1. Enable ODK Tables
1. Create site
1. Create a new site manager user
1. Grant that user access to everything

## Reset the ODK Survey App
1. Uninstall ODK Survey (this is better than stopping them for removing all residualconfig info)
1. Uninstall ODK Services
1. Delete sdcard/opendatakit directory
1. Reinstall ODK Services
1. Reinstall ODK Survey App
1. Reconfigure server connection configuration using new site manager user

Do one of the following 2 "Set up forms"
"via ODK Survey" does not work for me.

## Set up Forms via ODK Aggregate
1. Go to ODK Tables -> Current Tables -> Import Table
1. Upload a zipped form

## Set up Forms via ODK Survey
1. Stop ODK Survey
1. Stop ODK Services
1. Load forms into sdcard/opendatakit
1. Start ODK Services
1. Start ODK Survey