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

# 06.12.18
* Fix Samsung script to not miss certain TVs 
* Write basic script to for Sony TVs
* Read up on XPaths

# 07.12.18
* Found bug in Samsung Script where certain TVs (more than 2 sizes available) are skipped. 
    * Fixed by getting Selenium to click on the scroll buttons to get link of each size available
    * Had to rely on XPaths instead of class names as the entire shop-grid changes when the sizes are clicked on

# 11.12.18
* Saved all data from Samsung into CSV files such that fields aren't jumbled when certain fields aren't given for a particular product. Product details are stored in dicts and None values create empty fields in the CSV. 
* Ran into errors of getting incomplete details from Samsung for certain products, fixed by using obj.get_attribute('textContent') instead of obj.text 

# 12.12.18
* Added Model, Price and Link fields to data collected from Samsung. 
* Script takes ~500-800s to run. 

# 13.12.18
* Added config.json which contains column mappings from samsung data to the master data sheet
* Worked on samsung script so it visits pages of all products

# 14.12.18 - 17.12.18 
* Travelling

# 18.12.18
* Looked at Sony item specification page source code and came up with a strategy to scrape data from it 
* Created a private repository for the scraping scripts and added team members to it

# 19.12.18
* Collected data from Sony using earlier defined strategy 
* Set data to be added to a csv once scraping is complete
* Found an error relating to products only available in single sizes (such as https://www.sony.co.in/electronics/televisions/w672f-series/specifications ). Errors arise as the page layout is completely different than for products available in multiple dimensions. 