# Weather & indoor climate using SyncSign's custom renderer
I've been looking for a long time for a solution to display weather and indoor climate data on an eInk screen. The idea was to use a low power eInk display which wakes up in a defined schedule, checks whether there are new data and updates the screen if it's necessary.  
After a few attempts with micro controllers and different eInk displays I came aross SyncSign's website and read through their product descriptions and documentation. 
And there was what I was looking for - a display which is able to connect to a customer rederer to display contents based on structued JSON with diferent fonts, icons and so on - Great!

So I started to build my own backend to provide weather and indoor climate data for my own custom renderer. After a few months it's working and displays all the information I need.
![Image01](img/IMG_5061.png)

The screen is splitted into different sections to display current weather, a 5-day forecast and indoor climate data. In addition I've added AWS costs based on their billing reports and a timestamp of last update.
![Image02](img/IMG_0084.png)

In the end, it turned out to be a little more complex in the background than I initially planned. I've setup a generic approach which includes a datasource and a renderer for each data which should be displayed on the screen. A small server, runninng on a Raspberry PI, wires all this different templates and data together and provides required JSON structure for SyncSign's 7.5" display.
![Image03](img/GeneralArchitecture_v3_3.png)

Thanks to SyncSign for offereing such a developer friendly solution! It frees me from manual assembling hardware and lets me focus on developing solutions.

Cheers!  
Thomas

## Links
- [SyncSign](https://sync-sign.com)
- [HomeDashboard Docs](https://github.com/tommzn/hdb-docs/wiki)