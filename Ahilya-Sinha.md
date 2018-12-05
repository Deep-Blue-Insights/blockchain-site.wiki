# 03.12.18
* Wrote skeleton code to scrape https://www.samsung.com/in/tvs/all-tvs/
* Discussed data storage with Ajay

# 05.12.18
* Researched MongoDB and SQL to figure out which would be best suited to our needs
* Discussed the DBs in more detail with Ajay, gaining a better understanding of the system. b
* Improved code used to scrape Samsung TVs by:
    * Changing it so it scrolls down the page to get *all* products displayed
    * Ignore TV Care packs as they are not TVs
    * Improved the speed of the script by reducing the time it waits for the page to load, relying on more fluent wait times instead of explicit wait times.
* timing: 155.7s with network speeds:
    * download: 41.23 Mbps
    * ping: 8ms