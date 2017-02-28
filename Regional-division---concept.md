This page contains information covering the division and management of the Regions within the ODK Aggregate. Further discussion over this topic may result in changes of the below presented idea.

John's mail:

> In talking with our partner, I’ve been trying to collect the various requirements for office management.

> **Office Creation**

> At the most basic level there need to be the concept of an office. Upon creation, each office should be given:

> · a unique name: “Heifer International Kenya”

> · unique identifier: “HEFKEN”

> · the ability to create (or assign) a single user account as the manager of that office.

>  
> After office creation, there needs to be a way to associate/disassociate forms with that office. Associating a form will make it available to Data Collectors from that office after the next sync. Disassociating a form will make it unavailable for new surveys taken by Data Collectors from that office after the next sync.


> **Forms**

> All form definitions can live in a single place, and the manager will simply choose one or more of these forms to associate with an office. A form can be associated with  0, 1, or many offices.

> **Data Collection App**

> On the Data Collection App, I think the best way to proceed is to have a menu item that says ‘Join Office’. Prior to joining an office, the functions of the app will not do anything (new survey, sync, etc). Choosing ‘Join Office’ will bring up a text entry box where the user will enter the office identifier given to them, e.g. “HEFKEN”.

> At this point the app functions will begin working. The menu option will now read ‘Change Office’ as each data collector should only be associated with a single office at one time. Ideally this variable can be contained in an application string, and then if we need to later we can build out multiple APKs with the office statically defined in each.

> **Sub Offices**

> As it turns out. The partner believes they may need three levels of ‘super’ user.

> 1. A true super user. The headquarters account that can see all data from all offices.

> 2. A cohort manager. A user that can  see data from several offices (but not all offices)

> 3. An office manager. A user than can see data from a single office only.

> I’m open to suggestions on how you think ODK 2.0 might best handle these requirements. My first thought was simply to have a ‘sub office’ concept.

> So there is a single HQ Office that has the super user as the administrator. The HQ office has many sub-offices including (for example): 1. Hope for Kenya and 2. Heifer International.

> 1. Hope for Kenya is a single office org, and has one office manager acct.
> 2. Heifer International Office has a cohort manager, and then it has several sub-offices itself (each with an office manager) such as: 2A: Heifer International China, 2B: Heifer International Spain, etc.

> Each manager can access the data submitted to their office as well as all data submitted to each of the sub-offices associated with their office. In this way the HQ account can access all data everywhere as all offices are children or grandchildren of the HQ office.

> Those are my thoughts right now, please follow up with any additional questions or requests for more documentation.

> Thanks!

> John

 

 

 

 
