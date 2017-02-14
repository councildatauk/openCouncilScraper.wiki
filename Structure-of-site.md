#Structure of openCouncilScraper

##Login Script
log.php accepts the password (dalek)
verify.php checks it's correct and forwards to...

##Main Scripts
###processing.php
Lists councils and offers links to scrape page (with option manual, auto or election day (latter pending))
###scrape.php
Main scrape function and holds lots of include files:
 databaseConnection.php connects us up
 normalScrape.php
 loopScrape.php
 crawlScrape.php
 newryScrape.php
 antrimScrape.php
 manualScrape.php hold xpath queries and grab the raw data (manual not working at the mo but should allow manual updates to database)
 
###scrapeDisplay.php (and niScrapeDisplay, scrapeDisplayElectionDay and niScrapeDisplayElectionDay)
Draw the table you need to check the data is right, allows you to edit it and POST it off to...
###insert.php (or niInsert.php) inserts the data into the database

##Non-essential Bits
###defection.php
Triggered by a button from processing.php and sets the deleted flag for the councillor and creates a new councillor with a different party
###nowVacant.php
Triggered by a button from processing.php and sets the deleted flag for the councillor and creates a new councillor as a vacant seat
###majorityUpdater.php
Checks the database for council compositions where one party has more than 50% of the seats