# Feature list 

## The Pass form  
* Flexible pass requesting form  
    * The interface uses [Materialize](http://materializecss.com/)  
* Easy Installer  
* Responsive interface  
* Kiosk Mode  
* Optional feedback form  
* Passr can block sign-ups automatically like on weekends or after normal school hours. 

## The Admin Console  

* Easy to use Admin Console 
    * `www.example.com/admin/`  
* Ability to limit the number of requested passes (per day & per period & per department)  
* Printable sign in sheet  
* Teacher view with Role call functionality.  
*  "Quick Glance" charts on admin home page.  
    * To edit charts or add new ones, please see [Chart.js Docs](http://www.chartjs.org/docs/)  
* Admins can blackout dates and periods when they are not available.  
* Per department message board for announcements  
* The ability to create new teacher entries and then have them automatically show up in the proper period tab.

## The Study Hall Teacher Panel  

* Password protected.  When admins create the teachers, they will be assigned the default password that is defined in `/config.php`.  They can change it later.
* Teachers can easily view a list of students leaving their Study Hall by using the teacher panel.  Search by email.  
    * `www.example.com/teacher/`  
* A modified file of the add teacher page found in the admin console is included. This allows for the teachers to add themselves to the list at the beginning of the semester. 
    * `www.example.com/teacher/signup/`  
