## Data
### Information needed
####Citizens
- 	What happened?
-	Location of incident
-	Photos _(optional)_
-	Manual discription _(optional)_
-	Time of reporting the incident

####User
-	UserId
-	Location of vehicle/user
-	Neighbourhood it works in

####Pre-defined
-	Background
	-	Background of the city/neighbourhood, buildings/roads/water/etc.
-	Roads
	-	Possible roads for the clean up team
-	Neighbourhood
	-	Polygon and location
	-	Name of neighbourhood

### Prioritizing the incidents
The citizens that report the incidents have several options when reporting, these options are listed underneath. The numbers in front of the incident are the values of importance that is related to the incident. The higher the number the more important an incident is and the quicker help is needed from the clean up team.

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

### Data Model (UML)

![UML](https://github.com/LucasGeerts/2016_Group10_StormClean/blob/master/UMLfinal.png)

### Flowchart of the data

![Flowchart](https://github.com/LucasGeerts/GEO1005-Group-10-2016/blob/master/Flowchart2.png)

## Analysis
The SDSS has several analysis options:
-	Selection of incidents in chosen neighbourhood
-	Sorting incidents in chosen neighbourhood by importance
-	Selection of information on incident
-	Calculate quickest route to incident
-	Removing incidents from the list