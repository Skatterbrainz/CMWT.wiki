# Welcome to the cmwt wiki!

## UPDATE: December 3, 2016...

Massive overhaul.  All new code.  New UI.  New everything.  I even wore new underwear while working on it.
Note: For existing 2016.11.xx.xx users - the scripts folder contains a new SQL script to add a "reports" table to the CMWT database.  This is for the new custom reports feature.  If you are installing CMWT new (or first time, etc.) you don't need to run that script, the code has been merged with the cmwt_db_setup.sql script as well.

## UPDATE: April 7, 2016...

More work has been done since 1603.21 and will be uploaded as soon as it goes through testing.

## UPDATE: March 24, 2016...

I need to make a decision on this project by April 1, 2016, in order to plan ahead for maintaining this or letting it go.  However, my only means for determining this is using community feedback.  If you have comments, questions, suggestions, complaints, whatever, please let me know? If you can't share your thoughts here, email me at ds0934 (at) gmail.com

## UPDATE: March 21, 2016...

Latest build is 1603.21 and that will remain the latest (and only recommended) version for you to try.  Ignore the others.  I just haven't been able to remove them yet.

---------------------------

Roadmap:  Still in flux.  Hopefully, it will expand to provide enough capabilities via the interface to reduce the deployment footprint required for maintaining a site via the admin console.

Some features in testing:  Role-based access control.  Activity logging.  Active Directory management.  Email notifications (alerts).  Custom reports.  Aggregate workflows, such as providing a different "face" on the process of creating and deploying an application.  Who knows.

Basic Setup:

* Extract files to a folder on a ConfigMgr site server
* Create CMWT AD user account (basically a service account)
* Add SQL tables and configure SQL permissions
* Edit _config.txt file (main/global settings)
* Configure IIS web and app pool
* Launch!