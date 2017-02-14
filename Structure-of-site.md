#Structure of openCouncilScraper

##Login Script
###log.php
Accepts the password (dalek)
###verify.php
Checks it's correct and forwards to...

##Main Scripts
###processing.php
Lists councils and offers links to scrape page (with options: manual, auto or election day (electionDay is pending)
###scrape.php
Main scrape function and holds lots of include files:
* databaseConnection.php
* normalScrape.php
* loopScrape.php
* crawlScrape.php
* newryScrape.php
* antrimScrape.php
* manualScrape.php
These hold xpath queries and grab the raw data (manual not working at the mo but should at some stage allow manual updates to database)
* scrapeDisplay.php
* niScrapeDisplay
* scrapeDisplayElectionDay
* niScrapeDisplayElectionDay
Draw the table you need to check the data is right (electionday stuff doesn't work yet - need to match scraped wards to existing wards), allows you to edit it and POST it off to...

###insert.php (or niInsert.php)
Inserts the data into the database (NI files being for Northern Ireland with different parties)

##Non-essential Bits
###defection.php
Triggered by a button from processing.php and sets the deleted flag for the councillor and creates a new councillor with a different party
###nowVacant.php
Triggered by a button from processing.php and sets the deleted flag for the councillor and creates a new councillor as a vacant seat
###majorityUpdater.php
Checks the database for council compositions where one party has more than 50% of the seats