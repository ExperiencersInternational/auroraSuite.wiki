This page is the place for any support regarding the Plugin Marketplace, such as how to update auroraSuite.

# FAQ

## How to update auroraSuite?

Updating auroraSuite is super simple, here's how to do it.

### Plugin Marketplace instructions

First of all, you want to open a game in Roblox Studio, this'll allow us to get to the plugins tab which we need in order to update auroraSuite. Once you've loaded a game or template, click the Plugins tab at the top. It should look like what's shown below.

![image](https://github.com/ExperiencersInternational/auroraSuite/assets/56035537/7771319d-b8bc-4ec1-8207-eb08bee44c75)

After that, press Tools and you should be greeted with two options, Manage Plugins and Plugin Folder.

![image](https://github.com/ExperiencersInternational/auroraSuite/assets/56035537/abffb6cc-0164-4f89-96b2-1cd80d4b8f6c)

You'll want to click Manage Plugins from those options. After that, you should be greeted a page like this, which will show you all of your plugins, what permissions those plugins have, as well as whether those plugins need an update. If there's a new update for auroraSuite, you should see it in Pending Updates. You can then click the Install button next to auroraSuite.

Since we can't exactly provide an update log on Roblox, there's [one further down on this page for every version](https://github.com/ExperiencersInternational/auroraSuite/wiki/Managing-auroraSuite#update-logs). Also, if you want to find what version you're currently running, [follow the guide below](https://github.com/ExperiencersInternational/auroraSuite/wiki/Managing-auroraSuite#how-do-i-find-what-version-of-aurorasuite-im-running).

![image](https://github.com/ExperiencersInternational/auroraSuite/assets/56035537/e4e59f8b-4d93-4da1-b823-ed424dffedf7)

## How do I find what version of auroraSuite I'm running?

> This guide assumes that the auroraSuite Menu isn't already open and docked. If it is open, all you have to follow is the first and last step.

> This guide works on both Plugin Marketplace and local installations.

I know, it's pretty crucial to know what version and build you're running. Thankfully, it's pretty quick and easy to check it.

First of all, you'll need to open a game or a template in Roblox Studio, since we'll need access to the Plugins tab to do this. Next, we'll need to click on the Plugins tab, you should be greeted with something like this.

![image](https://github.com/ExperiencersInternational/auroraSuite/assets/56035537/7771319d-b8bc-4ec1-8207-eb08bee44c75)

You'll need to find a button that says 'Aurora Menu' in a toolbar named 'auroraSuite (vx.x.x)'. If you only need the version number and not the build number, you've already found it. If you need your build number, click on Aurora Menu and auroraSuite should pop up open in a window.

![image](https://github.com/ExperiencersInternational/auroraSuite/assets/56035537/bfc10b2f-3ffc-4fc1-aa5d-3afe0f7ca1af)

Once the window opens, at the bottom of the window, you should see your auroraSuite build and version, as well as how much time you've spent in Studio whilst auroraSuite has been enabled.

![image](https://github.com/ExperiencersInternational/auroraSuite/assets/56035537/d25dd7ee-5f49-4343-b5a8-e58eb30427fc)

# Update logs

Here is the changelog for every update to auroraSuite.

## 1.7.x updates

### Version 1.7.0 (released 12/04/2024)

* Migrated all text in plugin to new Builder font ahead of Gotham font removal
* Updated contributors list to reflect new username and to add a new contributor
* Slightly adjusted text size for Reserved character in Character Map tool with font changes
* Other minor UI sizing changes to fit new font
* Merged GroupMe into the plugin
* Merged DisableCoreGUIFunctions v2.2.0+aurora into the plugin (changes apply to both plugins, changes marked with ^ only applies to the original plugin)
* * Removed Help and Settings menus from DisableCoreGUIFunctions
* * Removed menu from DisableCoreGUIFunctions
* * Redesigned UI with more space and uses Offset instead of Scale for elements
* * Changed minimum widget size
* * ^ End of life messages display on launch, plugin will throw up an error if aurora is installed or it'll warn you if it's not installed
* Changed copyright date to 2020-24

## 1.6.x updates

### Version 1.6.3 (released 20/02/2024)

* Makes changes suggested in #8

### Version 1.6.2a (released 05/01/2024)

* Changed copyright date to 21-24

### Version 1.6.2 (released 05/01/2024)

* Added new experimental search function
* Added circle and cylinder icons

### Version 1.6.1 (released 08/11/2023)

* Changed directory of what some Xbox icons in Roblox Icon Pack were pointing to
* Added PlayStation button icons to Roblox Icon Packs plus favourite, unfavourite and alternative emotes icons

### Version 1.6.0 (released 27/09/2023)

* To save on storage space, we've optimised the Icon Pack and Roblox Icon Pack tools to take up over 100KB less space than before, plus with the changes we've made, it's easier for me to add icons to the plugin now
* New icons are now available for Icon Pack and Roblox Icon Pack
* When creating using the Day and Night Cycle tool, you can now make it follow UTC time
* You can now backup preferences for auroraSuite, restoring them will come at a later date
* Developer Exchange Calculator was renamed to Roblox Fees Calculator for additional clarity
* Roblox Fees Calculator now supports only calculating DevEx fees instead of calculating both DevEx and Roblox fees
* Fixed an issue when at first launch of the plugin, instead of setting a value for a Debug value which wasn't used, it now correctly refers to the DebugMode value

## 1.5.x updates

### Version 1.5.3 (released 09/08/2023)

* auroraSuite will now add a new auroraSuite-generated tag to certain instances created from running the following tools: Day & Night Cycle, Donation Button, Insert Model from ID, Shift to Sprint, Teleport System and Texture Applier
* New ChangeHistoryService method is now used for the following tools: Day & Night Cycle, Donation Button, Insert Model from ID, Shift to Sprint, Teleport System and Texture Applier
* If Debug Mode is enabled, it'll now open the Day & Night Cycle script once finishing creating it from the Day & Night Cycle tool
* Fixed issue with Shift to Sprint tool ignoring the value in the textbox
* Shift to Sprint tool will now print a completion message if debug mode is enabled

### Version 1.5.2 (released 28/07/2023)

* Viewport resolution display now displays accurate information when running a game
* Viewport resolution display is now more optimised for when you are running a game
* When changing viewport resolution display to the right side, debug text has changed

### Version 1.5.1 (released 24/07/2023)

* Fixed the new debug info print in settings, since my tiny brain couldn't figure out how to reference the version or build strings so I had to use a temporary solution
* Added 2 new icons to icon pack: X Filled and X Outlined (only fitting doing it today since Twitter renamed itself to X)

### Version 1.5.0 (released 08/06/2023)

* New option in settings to print basic debug info
* New tool: Shift to Sprint
* New tool: Day/Night Cycle
* New tool: Teleport System
* Added more icons to icon pack
* Texture applier now has pre-made textures
* Insert model from ID now saves last model inserted

## 1.4.x updates

### Version 1.4.1 (released 02/06/2023)

* Made sizing of Roblox Icon Pack tool larger
* Added new icons to the Roblox Icon Pack tool
* Added new Unicode characters to the Character Map tool

### Version 1.4.0 (released 18/04/2023)

* Fixed typos in certain area
* Fixed scrolling in the widget not working properly due to about section having wrong size values
* New tools: Iterate selected instances and select children of selected instances
* Insert model now accepts links from roblox.com or create.roblox.com to make it work better

## 1.3.x updates

### Version 1.3.1 (released 07/04/2023)

* File size optimisation by removing unused audio player tool
* Better insert model behaviour with decals and sounds

### Version 1.3.0 (released 23/03/2023)

- Added two new tools: Icon Pack and Roblox Icon Pack

## 1.2.x updates

### Version 1.2.1

- Added viewport display on right hand side option, allows for the viewport resolution display TextLabel to appear on the top right instead of the top left (default setting is set to off)

### Version 1.2.0 (released 17/03/2023)

- Added preferences page
- Added debug mode option, uses output more regularly to print items (default setting is set to off)

## 1.1.x updates

### Version 1.1.1

- Updated the donation button creation tool to allow for a price to be inputted

### Version 1.1.0 (released 13/03/2023)

- Added two new tools: Viewport Resolution Display and Select instances of classtype