A guide for how the user can use the BRASS web application and any back-end database/web-hosting support


## Navigation
<!--This navigation will be useful for when the page gets longer-->
<details><!--This can be changed to a div if the drop down effect is not wanted -->
  <summary><a href="#Web-Application-Page-Navigation">Web Application Page Navigation</a></summary>
  <ul>
    <li><a href="#Home-Page">Home Page</a></li>
    <li><a href="#Student-Page">Student Page</a></li>
    <li><a href="#Routes-Page">Routes Page</a></li>
    <li><a href="#Drivers-Page">Drivers Page</a></li>
    <li><a href="#School-Page">School Page</a></li>
    <li><a href="#Misc-Routes-Page">Misc. Routes Page</a></li>
  </ul>
</details>

[Database Use](#Database-Use)  
[Web Hosting Use](#Web-hosting-use)  

## Home Page
![](https://github.com/manninwt/BRASS/blob/Assignment/BRASS/HomePage.png)

The Home Page is the main landing page of the B.R.A.S.S application. From here users can navigate to the subsequent pages of the application, as well as log out of the system.

### Map
The map displays the route for the bus selected in the drop down menu. Each bus can be individually selected, or the "All Buses" option can be selected to show a large map with all routes displayed.

### Bus Selection
The Bus Selection dropdown allows users to specify which bus' information the page should focus on. The map will display the route of the bus, as mentioned above, and the bus' general information will be displayed in the text box beneath the drop down. This includes information such as: the bus' status, the bus's capacity, whether or not the bus is handicap accessible, the bus's driver, and its assigned route.

### Header Navigation
Each screen has a similar header navigation, located at the top of the page. The B.R.A.S.S logo at the top left of the header section will take the user back to the home page of the application, while the middle tabs will take the user to the subsequent tab pages. Finally, the log out button on the upper right of the header section will log the user out of the web application

## Students Page
![](https://github.com/manninwt/BRASS/blob/Assignment/BRASS/StudentsPage.png)
The Students Page gives the users access to the student data stored in the database. From this page users can add update and delete students in the database, and view different properties of specific students stored in the database.
### Table
The page table contains the different information stored inside the database relating to the students. At the end of each entry there is an option to edit, view details, and delete an entry in the table.
### Add Student
The Add Student button allows users to add a new student to the database. Upon selection, this button will take the user to a page where they will be able to enter in student information and submit the information to be added to the database.

## Buses Page
![](https://github.com/manninwt/BRASS/blob/Assignment/BRASS/BusesPage.png)
The Buses Page gives the users access to the bus data stored in the database. From this page users can add update and delete buses in the database, and view different properties of specific buses stored in the database.
### Table
The page table contains the different information stored inside the database relating to the buses. At the end of each entry there is an option to edit, view details, and delete an entry in the table.
### Add Bus
The Add Bus button allows users to add a new bus to the database. Upon selection, this button will take the user to a page where they will be able to enter in bus information and submit the information to be added to the database.

## Drivers Page
![](https://github.com/manninwt/BRASS/blob/Assignment/BRASS/DriversPage.png)
The Drivers Page gives the users access to the driver data stored in the database. From this page users can add update and delete drivers in the database, and view different properties of specific students stored in the database.
### Table
The page table contains the different information stored inside the database relating to the drivers. At the end of each entry there is an option to edit, view details, and delete an entry in the table.

### Add Driver
The Add Driver button allows users to add a new driver to the database. Upon selection, this button will take the user to a page where they will be able to enter in driver information and submit the information to be added to the database.
## Routes Page
![](https://github.com/manninwt/BRASS/blob/Assignment/BRASS/RoutesPage.png)
The Routes Page gives the users access to the Route data stored in the database. From this page users can view different information relating to the currently calculated routes in the database. On this page users can view the number of students that are not assigned a route as well as the number of bus drivers who are unassigned. The calculate routes button on this page will allow users to calculate the routes for the system and assign all unassigned students to a bus.
### Table
The page table contains the different information stored inside the database relating to the students and their assigned buses.
### Calculate Route(s)
The Calculate Route(s) button allows users to calculate the new set of routes and will include the unassigned students in the table and update their database objects to reflect the route changes.

## School Page
![](https://github.com/manninwt/BRASS/blob/Assignment/BRASS/SchoolPage.png)
The School Page gives the users access to the school data stored in the database. From this page users can add update and delete schools in the database, and view different properties of specific schools stored in the database.
### Table
The page table contains the different information stored inside the database relating to the schools. At the end of each entry there is an option to edit, view details, and delete an entry in the table.

### Create New
The Create New button allows users to add a new school to the database. Upon selection, this button will take the user to a page where they will be able to enter in school information and submit the information to be added to the database.

