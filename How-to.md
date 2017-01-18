## How to install
If you would like to install the plugin StormClean there are some steps one needs to take before one can actually install the plugin itself.

1. Install QGIS from the [website](https://www.qgis.org/en/site/forusers/download.html) of QGIS _(no version later than 2.14)_
2. Install in QGIS the plugin "PDOK services plugin" from the plugin toolbox
3. Download the StormClean release from [this GitHub](https://github.com/LucasGeerts/2016_Group10_StormClean/releases/tag/V1.01)
4. Unzip the release in the folder C: \ Users \ _Username_ \ .qgis2 \ python \ plugins
5. Start QGIS and open the plugin _(shown with a red leaf and named StormClean)_  
        _if the plugin is not automatically displayed, please use the plugin toolbox to find and install it_

**Notice: It's very important to have PDOK installed and to have a working internet connection**

## How to use the plugin

Open the plugin by clicking on the icon with the red leaf. A new window will pop-up, which is the only window that is used when using StormClean. The map appearing in the QGis-window (on the background now) can be ignored. 

When opened, the StormClean window will show the [login page](https://github.com/LucasGeerts/2016_Group10_StormClean/blob/master/1Login.PNG). A username and password can be filled in (not required, as it is not in use yet by the official StormClean team). By clicking login, you proceed to the next page. Cancel will close the app and the questionmark-button will open this wiki in your internet browser. 

After login is pressed, [the second page](https://github.com/LucasGeerts/2016_Group10_StormClean/blob/master/2Neighbourhood.PNG) including a map of the neighbourhoods of Rotterdam will appear. There is a red car icon indicating where you are at the moment. In the menu on the right you can select a neighbourhood you want to look into for accidents. There is also a button to go to the neighbourhood you are in now. Furthermore, in all windows from now on you can return to the login page by clicking Log Out and get to the wiki by pressing the questionmark-button. 

When a neighbourhood is selected, [the third page](https://github.com/LucasGeerts/2016_Group10_StormClean/blob/master/3Incidents.PNG) will show a more detailed map of the neighbourhood, including icons of different incidents that are reported in that area and eventually your car in red. The list on the right will also mention these incidents, sorted on priority (the number in front of the short description). You can select a particular incident from this list. When you do this, the incident will become selected by a yellow square and a pop-up window will appear, asking if you want to select that incident. When no is pressed, you stay at the same page, when yes is pressed, you proceed. Furthermore, you can return to the previous page by clicking the Back button. 

When you have selected an incident and confirmed you want to select it, [the fourth page](https://github.com/LucasGeerts/2016_Group10_StormClean/blob/master/4Incident.PNG) is shown. This gives pages gives an overview of the incident, including a map of the direct neighbourhood of the incident, a description, a photo (when provided) and additional information about the reporting. You can still decide not to go to the incident and return to the previous page by clicking 'Will you go to the incident? 'No'', or go there by clicking 'Yes'. 

When you go there [the fifth page](https://github.com/LucasGeerts/2016_Group10_StormClean/blob/master/5Route.PNG) will show the shortest route from your current location to the selected incident. The StormClean member will drive to the incident location and notify when he arrived by clicking 'Arrived at location'. The location of the car of the StormClean member from now on will be the location of the incident you just arrived at. 

When 'Arrived' is clicked, [the page of the incident](https://github.com/LucasGeerts/2016_Group10_StormClean/blob/master/6Incident%20at%20location.PNG) you are now is displayed. This provides the same information as already seen at page four, but now there are two extra buttons. By clicking 'I need help with this incident', you indicate help is needed and a pop-up window will confirm this. When you press 'I want to leave the incident', a pop-up window asking whether the incident is solved appears. When you press 'No', you have to confirm that you want to leave an unsolved incident, when you press 'Yes', you return to the page of the neighbourhood you were in. There will now be one incident less!

## Some important notifications

In this section some more detailed explanation is provided for cases in which the plugin may not be intuitive. Those are things to note when using the plugin. 

**1. Do not open the plugin multiple times.**  
Explanation: The plugin will reload itself automatically when it is closed. This is necessary as the layers will then be set to the right starting conditions. If this does not happen, modified layers will appear when you start the plugin and things will go wrong. 

**2. Once you have announced you are going to an incident, you cannot return. **  
Explanation: Once the button 'Will you go to the incident: 'Yes'' is pressed, no return is possible. The plugin will register the StormClean car is arrived. If they decide not to go there after pressing the button, the program will still think they are arrived. So that will be the starting point for the next route calculation. 

**3. When you resolve an incident, it is gone.**  
Explanation: Solved incidents cannot be displayed, other than by completely reloading the plugin and making them unsolved again. 