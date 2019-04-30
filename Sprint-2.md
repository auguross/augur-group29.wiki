# Feature BackLog
1.Use Case 1: time parameters to condense or expand data (Brent Thayer)
* created a TimeParameters.vue component to be added
* created event handlers for the buttons to condense the data based on the time, I have not fully implemented them correctly yet
* imported TimeParameters.vue into GrowthMaturityDeclineCard.vue, this was put over the graphs that had data that was over a couple years and having it be condensed could be helpful
* imported TimeParameters.vue into ExperimentalCard.vue, this was also put over the graphs that had data that was over a couple years and having it be condensed could be helpful

Issues that I ran into
* Technical issues with our EC2 instance
-Figured out error on instance on why it wasn’t updating (office hours from 3:30 to 8 on saturday)
* Vue confusion on how components interact
-Received help in office hours on saturday
* Didn’t know how to implement my event handlers

Plans for next week
* Fully implement the event handlers to condense or expand the data based on the button chosen
* Change style of the buttons to make them look more appealing

2.Use Case 2: reformat front end to compare two repos in a graph by graph basis, much easier to use (Travis Agne)
* Figured out error on instance on why it wasn’t updating (office hours from 3:30 to	8 on saturday)
* created a CompareRepos.vue and RepoSearchBar.vue component to implement
* create event handler for CompareRepos.vue to switch navbar to RepoSearchBar component
* Imported these components into GrowthMaturityDeclineCard.vue, ExperimentalCard.vue,etc.


3.Use Case 3: Ability to compare two different time periods side by side (Wesley Park)
* Learned how to manipulate vue and began experimenting around with those sorts of files
* created a Color.vue component to be added
* made a button within the vue file.
* created event handler to create the side by side of the graph but I’ve been having trouble making it show up in the right place.
* Imported the Color.vue file and added the button that it contains
* Attempted to create a request for the information (failed and restarted)

Issues I ran into
*Issues with trying to run Vagrant (eventually I just used vim).
*Did not know how to use event handlers.
*Was having trouble setting up my javascript functions.

# General Design
### Functional Requirements
1.Time Parameters
* Data sent to the Facade Database
* Receive data from Facade Database
* Condensing that data into a table
* Condensing or expanding that data based on time parameters(this will allow the user to dynamically change the table)

2.Comparison of Data Metrics across Repositories
* Data from the Facade Database for analysis, projects, and the cache of the desired timeframes
* Scripting language to populate data in the user interface (js)
* Vue should be used for the creation of the user interface

3.Comparison of Data Metrics within Repository
* Information from the Facade Database
* JavaScript and html will be used to manifest and position the items in the user interface
* Vue will again be used for the use of this user interface

# ERD
![](https://github.com/computationalmystic/augur-group29/blob/master/ERD.jpg)
# Design Doc
Necessities for the whole system to work:

1.Use Case 1:

Function: Navbar showing time parameters needs to be shown, the user need s to click on the time that they want the graph to be condensed into.  When the button is clicked, the event handler needs to send the date to the database so only the data within the date to now is shown.  Then the database sends the data to be formatted into a graph with the given time parameters.

Data Source- Both ghtorrent and facade are used, they are distinguished based on the database that the graph is connected to
	
Interactions/communication between components:The TimeParameters.vue component is connected to the GrowthMaturityDeclineCard.vue and ExperimentalCard.vue.  The event handler on the buttons will be connected to the databases, it will change the current data sent to the graph to fit in the time that the user chose by the button they selected.  Then the database will send the condensed data back to GrowthMaturityDeclineCard.vue and ExperimentalCard.vue.

2.Use Case 2:

Function: Navbar showing time parameters and Select Repo button to be shown,when Select Repo button is clicked, the inner components are switched to a search bar to select a repo, once a repo is selected it will display the side-by-side metrics for both of the repositories 

Data Source: Primarily facade and ghtorrent based on which database the graph refers to 

Interactions/communication between components: CompareRepos.vue is attached to the same div as the TimeParameters.vue. This will be present in both the GrowthMaturityDeclineCard.vue and ExperimentalCard.vue. The event handler on CompareRepos.vue switches the current divs components to a SearchRepoBar.vue component, and Add Repo button will switch this back to the previous.

3.Use Case 3:

Function: The button to compare the time periods needs to be present. When it is clicked it should create a drop down menu that the user can select a time period from. After that time period is selected a second graph will appear to the right of the current graph with allowing to user can easily compare the two periods next to one another.

Datasource: The primary datasource will be the facade and ghtorrent

Interactions/Communications between components: Color.vue is connected to GrowthMaturityDeclineCard.vue. It will only be put in there until we actually get the functionality to work. The eventhandler will, similar to Use Case 2, switch the group 29 div into a new search bar div.

# Mock Up Design
1.Use Case 1:
![](https://github.com/computationalmystic/augur-group29/blob/master/Screenshot%20at%20Apr%2022%2014-20-39.png)
2.Use Case 2:
![](https://github.com/computationalmystic/augur-group29/blob/master/mockup.png)
3.Use Case 3:
![](https://github.com/computationalmystic/augur-group29/blob/master/Screen%20Shot%202019-04-22%20at%207.07.19%20PM.png)
![](https://github.com/computationalmystic/augur-group29/blob/master/Screen%20Shot%202019-04-22%20at%207.08.36%20PM.png)
# Coding
1.Use Case 1: Time Parameters

Files Edited: GrowthMaturityDeclineCard.vue and ExperimentalCard.vue

Database is not being effected with this use case.

TimeParameters.vue (not up to date, have event handlers for buttons)

[TimeParameters.vue](https://github.com/computationalmystic/augur-group29/blob/master/frontend/app/components/TimeParameters.vue)

2.Use Case 2: Compare Different Repos

[CompareRepos.vue](https://github.com/computationalmystic/augur-group29/blob/master/frontend/app/components/CompareRepos.vue)

[RepoSearchBar.vue](https://github.com/computationalmystic/augur-group29/blob/master/frontend/app/components/RepoSearchBar.vue)

3.Use Case 3: Compare Repo Time Periods

[Color.vue](https://github.com/computationalmystic/augur-group29/blob/master/frontend/app/components/Color.vue)

