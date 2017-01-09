_As the plugin is developed for different users with a similar goal, the exact implementation might slightly vary but in general the following use case should be representory for the use of StormClean._

The user of this plugin will be a member of the storm cleaning team of the municipality of Rotterdam. These people drive in cars equiped with tools to clear away all damage caused by a storm. He uses this plugin to determine where to drive and to communicate with other members of the team. 

The user starts its working day by logging in into the plug-in. Each employee of the clean up team has it's own log-in information with password. By using a log-in, he and his vehicle are located and everything he does, is saved on his account. This gives the employer an opportunity to see where every employee is and what he/she is working on.

[Link to log-in screen](https://github.com/LucasGeerts/2016_Group10_StormClean/blob/master/1Login.PNG)

When the user is logged in, he's started his woking day. On his screen he sees a map of Rotterdam and a list with all the neighbourhoods of the municipality. In this stage he decides in what area he will work today or this part of the day. Today the neighbourhood Feijenoord is assigned to him. He selects the area of Feijenoord and will confirm that he wants to go there.

[Link to selecting neighbourhood](https://github.com/LucasGeerts/2016_Group10_StormClean/blob/master/2Select%20neighbourhood.PNG)

Feijenoord will be selected and the user will get a map of all incidents in that neighbourhood and a map with those incidents. The list is sorted on the importance of each incident and the most important one is on top. The user can evaluate ths list of incidents and will select the most important one from the list and confirms this choice. 

[Link to selecting incident](https://github.com/LucasGeerts/2016_Group10_StormClean/blob/master/3Select%20incident.PNG) 

The incident is selected and information on the incident is shown, such as the location, the name, if possible some photos and/or a manual discription of the reporter. Now the user will decide whether to go to this incident or not. In most cases he will just go there, but if he decides it is not that urgent (or has any other reasons to do so), he gets the option to either delete or postpone the incident. If the user decides go to the incident it will get the quickest route to the incident on the next page.

[Link to information incident](https://github.com/LucasGeerts/2016_Group10_StormClean/blob/master/4Information%20incident.PNG)

The quickest route will be a map with a line which is the quickest route, he will drive this route to the incident. Once he's arrived at the incident the user can click a button to approve this to continue to the next screen. 

[Link to quickest route](https://github.com/LucasGeerts/2016_Group10_StormClean/blob/master/5Navigation.PNG)

When the user has arrived at the location he gets the information about the incident given again and he can inspect the incident on his own. The user will decide if he needs help cleaning up this incident. If he does so he can click the button "I need help with this inciddent" and the incident will be reported "Help needed" in the priority lists and other users will come and help. If the incident has been fixed, the user can state that in the interface by clicking the button "I want to leave the incident", and then the incident will be deleted. There will also be an option that the user did not fix the problem, then he can choose again to either delete or postpone the incident. After this the screen will go back to the page with the map of the neighbourhood and the incidents reported in that neighbourhood.

[Link to incident in progress](https://github.com/LucasGeerts/2016_Group10_StormClean/blob/master/6Working%20on%20incident.PNG)

####Flowchart of the user
![UserFlowchart](https://github.com/LucasGeerts/2016_Group10_StormClean/blob/master/Untitled%20Diagram%20(4).png)

### Information needed
####Citizens
- 	What happened?
-	Location of incident
-	Photos _(optional)_
-	Manual discription _(optional)_

####User
-	UserId
-	Location of vehicle/user
-	Neighbourhood it works in

####Pre-defined DO WE STILL NEED/WANT TO USE THIS? IS IT IMPORTANT??
-	Buildings
	-	Location
	-	Id of the building
	-	Polygon
	-	Function
	-	Year built
	-	In use?
-	Trees
	-	Location
	-	Id of the tree
	-	Type
	-	Diameter treetop
	-	Diameter stem
-	Roads
	-	Location
	-	Id of the road
	-	For what vehicle?
-	Neighbourhood
	-	Location
	-	Id of the neighbourhood
	-	Polygon
	-	Name of neighbourhood
	-	Street names
-	Public transport
	-	Location
	-	Id of the route
	-	Type of public transport



### Concept imagery

![Flowchart](https://github.com/LucasGeerts/GEO1005-Group-10-2016/blob/master/Flowchart2.png)

### Prioritizing the incidents
The citizens that report the incidents have several options when reporting, these options are listed underneath. The numbers in front of the incident are the values of importance that is related to the incident. The higher the number the more important an incident is and the quicker help is needed from the clean up team.
(The amount of times an incident is mentioned has an influence on the importance of it. If more people report an incident more people suffer from the incident, and thus is it more important for the cleanup team to go there. An incident that is reported multiple times it will get 0,5 points extra per report.
Time is also important for the importance of an incident, when the incident is reported a while ago the incident must get priority to an incident that is reported a shorter time ago. For this reason the incident gets another 0,5 points extra after not being cleaned up for each 30 minutes.)

####Blocked road:
-	_5:_ Vehicle
-	_5:_ Tree
-	_2:_ Branches
-	_4:_ Street furniture
-	_4:_ Flooded street
-	_2:_ Other small object (<= 50% blocked road)
-	_4:_ Other Large object (>50% blocked road)

####Water damage:
-	Flooded basement
	-	_3:_ Residential
	-	_3:_ Commercial
	- 	_3:_ Public Transport
-	Flooded ground floor
	-	_5:_ Residential
	-	_5:_ Commercial
	- 	_5:_ Public Transport
-	_1:_ Flooded garden
-	_1:_ Flooded vehicle
-	_1:_ Flooded watervehicle

####Building damage:
-	_2:_ Roof damage
-	_2:_ Facade damage
-	_2:_ Glass damage
-	_3:_ Entrypoint damage
-	_4:_ Fire damage
-	_4:_ Smoke damage

####Power outage:
-	_2:_ Residential
-	_3:_ Industrial
-	_3:_ Commercial
- 	_3:_ Governmental
-	_3:_ Public Transport

####Infrastructure:
- 	_4:_ Train
-	_4:_ Tram
-	_4:_ Metro

####Other damage:
-	_2:_ Overturned watervehicle