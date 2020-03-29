# General Questions
### What are some of the features of BRASS?
Given a set of addresses and a number of buses, BRASS creates stops that efficiently groups students and then creates routes that enable drivers to pick up and drop off the highest number of students in the least amount of time. Also, BRASS also allows students, drivers, and transportation directors to view information for these routes.
### What device do I need to access the application? 
BRASS is a web application so any device that has access to the internet (smartphone’s, tablets, PCs, etc) can access the application. Larger screens are recommended. 
### Who has access to this application?
Students, Parents, drivers, and transportation directors have assess to the application. Students and parents can only see information for the route that contains the stop that their children are assigned to, drivers can view route information for all routes, and directors can view all information in the application. 

# School/Transportation Directors
### Our manual bus route planning system works fine. Why should we consider switching to an online system?
Manual systems do not have built in checks and balances, so inefficiencies and mistakes are still possible. Also, BRASS can make quick adjustments in times of emergency such as a bus being unavailable which could save a significant amount of time. Finally, BRASS increases transparency of the bussing system by giving parents and student real time information on the route. 
### What level of computer literacy is required for transportation directors and drivers to use this application?
BRASS has a minimalistic design that is simple to use. Detailed instruction is available and anyone who is familiar with smartphones, tablets, laptops, or desktop PCs should be able to use the application without issue. 
### What infrastructure is required to host this application?
The school system will need a server to host the application and database on. Refer to the Installation Guide for more information.
### What input is required to calculate and assign routes?
Student addresses, school address, bus start/end address, bus capacity, number of buses, and school start time are required to use the application. 
### Does this application have ongoing fees?
Possibly. This application leverages ArcGIS to optimize routes which has a credits based system. A certain number of credits are free per month but using more than the allotted free credits will purchasing more credits. Contact BRASS Support for more information.

# Parents/students:
### How do I gain access to the application?
The school should provide you a link to the application as well as login information. 
### Do I need to enter any information into the application?
No. This application is purely for tracking for students and parents. Student addresses are managed by transportation directors. 
### How much information can I see for each bus on the application?
Students and parents can see the students assigned stop, the route that’s contains the assigned stop, the location of the bus assigned to the route, and the ETA for the bus.

# Routing:
### If a bus is unavailable for a day, what happens to their route?
In the event that a bus is unavailable, the stops associated with that route will be redistributed to other routes. The application will recalculate these routes in a way that impacts bus arrival times for as few students as possible. 