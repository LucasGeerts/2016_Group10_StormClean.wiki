For the most ultimate user experience the UI is designed with carefull thought. 

Some aspects that were taken into account:
- 	Not to show too much information on one screen _(only show essential layers)_  
- 	As often as possible, use the same scale for the maps
- 	Show incidents with representative icons
- 	Use colour and shade differences to highlight things

###Some examples 
![Selecting neighbourhood](https://github.com/LucasGeerts/2016_Group10_StormClean/blob/master/2Neighbourhood.PNG)
As this is the screen where the neighbourhood has to be selected, here the neighbourhoods are visible, but the incidents are not. If the incidents would also be visible, the whole map would be overloaded with incident-icons. 
We added a button to go to the current neighbourhood, as this is the most logical option for the StormClean member to go. 

![Selecting incident](https://github.com/LucasGeerts/2016_Group10_StormClean/blob/master/3Incidents.PNG) 
The incidents are shown with different icons that correspond with the type of the accident. The location of the StormClean member is visualised by a red car, as he will be by car and we wanted this location to stand out. 
On the right side of the screen, the list of the incident in the region are displayed. Also incidents in close neighbourhoods are displayed, as the neighbourhood border are no barriers and an incident in a adjacent neighbourhood may be closer than one on the other side of the neighbourhood the StormClean member is currently in. The incidents are sorted on priority, with highest priority on top of the list. 

![Route to incident](https://github.com/LucasGeerts/2016_Group10_StormClean/blob/master/Route.PNG)
The route is clearly visible by the blue line, which is a different kind of blue than the water. The zoom extent is set to the route layer, plus a margin. 

![Incident at location](https://github.com/LucasGeerts/2016_Group10_StormClean/blob/master/8Incident%20at%20location.PNG)
The selected incident has a subtle yellow square to indicate that is the selected one. Furthermore, the zoom extent of this map is lower than on the previous map, so the user can have a more careful look on the surrounding area of the incident. A photo, when provided, is displayed relative big, as this gives a lot of relevant information. 

![Pop up](https://github.com/LucasGeerts/2016_Group10_StormClean/blob/master/7Pop-up%20message.PNG)
Different pop-up messages are used to ask for confirmation. This is especially done when the user has to make an 'important' decision, e.g. leaving the incident when it's not yet solved!