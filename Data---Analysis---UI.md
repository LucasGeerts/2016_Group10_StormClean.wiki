## Data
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

### Flowchart of the data

![Flowchart](https://github.com/LucasGeerts/GEO1005-Group-10-2016/blob/master/Flowchart2.png)

## Analysis
The SDSS has several analysis options:
-	Selection of incidents in chosen neighbourhood
-	Sorting incidents in chosen neighbourhood by importance
-	Selection of information on incident
-	Calculate quickest route to incident

??-	Changing importance after time has passed
-	Removing incidents from the list

## UI
