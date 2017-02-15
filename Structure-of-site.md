#Structure of openCouncilScraper

##Login Script
###log.php
Accepts the password (dalek)
###verify.php
Checks it's correct and forwards to...

##Main Scripts
###processing.php (or niprocessing.php for Northern Ireland)
Lists councils and offers links to scrape page (3 scrape links: manual, auto or election day (electionDay is pending)

###scrape.php
Main scrape function. Holds the following include files:
* databaseConnection.php

* normalScrape.php
* loopScrape.php
* crawlScrape.php
* newryScrape.php
* antrimScrape.php
* manualScrape.php
These 6 files hold xpath queries and grab the raw data (manual not working at the mo but should at some stage allow manual updates to database)

* scrapeDisplay.php
* scrapeDisplayElectionDay
These 2 draw the table you need to check the data is right (electionday doesn't work yet - need to match scraped wards to existing wards). Allows you to edit data and POST it off to...

###insert.php
Inserts the data into the database

##Non-essential Bits
###defection.php
Triggered by a button from processing.php and sets the deleted flag for the councillor and creates a new councillor with a different party
###nowVacant.php
Triggered by a button from processing.php and sets the deleted flag for the councillor and creates a new councillor as a vacant seat
###majorityUpdater.php
Checks the database for council compositions where one party has more than 50% of the seats