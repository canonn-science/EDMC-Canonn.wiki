# Features

The main purpose of the plugin is to quietly record codes entries and other information which will be recorded in the Canonn API, The data is available for you to view and can be accessed through our API. Documentation for the API is available [here](https://github.com/canonn-science/CAPIv2-Strapi#4-api-documentation) 

We will from time to time add features to the user interface to capture data that is not possible to capture through the logs, but you will be able to remove user interface elements that you do not wish to see. 

Even with no visible user interface features you will still be helping Canonn to document the universe.

## Canonn News
By default the user interface cycles through the last 9 news headlines from the canonn website. The news list is updated hourly. If you want to cycle through the news items faster then you can just click on "Canonn:" and it will display the next news item. You can click on the title to launch the website and view the news item.

## Patrol:
The Canonn patrol displays a nearby system of interest. Clicking on the patrol system name will take you to the EDSM page for the system. Clicking on the patrol description will take you to a web page specified by the patrol. This will often be a web form to fill in.

The green arrow to the right of the patrol will allow you to skip the system currently displayed and will show you the next on the list. Patrols that you have skipped will not be shown to you again unless you click on the left arrow.

If the patrol doesnt change when you click on the left button, then that means that it is the closest patrol to your current position.

The plugin will remember which patrols you have skipped between sessions with the exception of BGS Patrols and Ship Locations which are only remembered for the duration of the session.

### Canonn Patrols

Canonn patrols are often used for surveys or to simply direct you to things you may want to look at. If you can an idea for a patrol then please get in touch on our discord in [#dev_and_website_support](https://discord.gg/nXPjVzD)

You will need to set up a spreadheet with the following columns

* System Name
* Galactic X Coordinate
* Galactic Y Coordinate
* Galactic Z Coordinate
* Instructions: What to do when you get there 
* Url: You can use the {CMDR} placeholder and we will fill in the commander name
* Event: This needs to be an event that will trigger the completion of a patrol in json format eg {"event": "FSSAllBodiesFound"}

Canonn Patrols can be turned off.

### BGS Patrols

BGS Patrols show you where the nearest system with Canonn influence is located. If you find yourself nearby please drop in and sell your exploration data or run some missions. If the system has not been updated in a while, please jump in so that we can get up to date BGS data.

BGS can be turned off in the settings page. 

### Ship Locations

This is not a patrol as such, but it can show you where your nearest shipyard is located. It gets the ship location data from the frontier servers so don't blame us if it isn't accurate. Also you normally need to be docked to fetch the data from the frontier server but you can also click the update button at the bottom of EDMC

Ship locations can be turned off in the settings page. 