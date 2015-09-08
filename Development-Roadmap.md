#Server
* Rewrite code, wherever code has a TODO
    * Most notably, there is some redundancy in the queries used by the tower map.
* Create/improve deployment documentation
* Improve quality of the deployment
    * Add a cronjob to perform regular updates on the grid cell map
    * Add a cronjob to restart the server when it is down
    * Add speedtests to the database
* Keep up with updates on the client
    * Add speed to the grid cells map
* Comment/organize code

#Client
* Rewrite code, wherever code has a TODO
    * Improve the way wi-fi is started when it's turned off and user attempts to measure
* Improve code quality
    * Replace the external Snackbar library with Google's
    * Deal with orientation changes more gracefully
    * Make the usage of nulls more consistent (e.g. location is stored as null when Location is turned off; some other values are stored as 0 instead!)
* Add features
    * Upload speed test (develop methodology for normal; just store the info for torrent)
    * Make speedtests saved in the database
    * Send speedtests to the server
    * Allow measurements without user input
* Comment/organize code
* Add a first-time setup
    * Opt-out of contributing with an ID
* Deletion of already measured data
    * After a period of time
    * Manually

#Future/Potential work
##Client
* Replace WeatherUnderground
* Replace the Sugar SQLite ORM with manual SQLite
* Store more information from LTE (all the values instead of just one when doing the Reflection)
* Reading from the Android settings
* Displaying graphics for statistics
* Test torrent-based speedtest in different networks and implement fallback

##Server
* Multiple tile sizes
* Studying database performance
    * Sharding
* Finishing the website
    * About page
* Serving our own tiles
* Additional maps
    * Location of public hotspots
* Changing the way Mozilla data is imported (one time-> iteratively)
    * PostgreSQL's UPSERT (version 9.5)

##Both/Either
* Categorize public/open Wi-Fis
* Study different metrics for grid cell creation
* Use the GADM local administrative regions for something
    * Update the GADM database
* Contribute data to Mozilla
* Improve speedtest metrics
    * What file to use for both torrent and regular download
    * Potentially, multiple file sizes?