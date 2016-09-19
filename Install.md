# Prerequisites  
* Ubuntu Server 16.04 LTS or a Windows server capable of running WAMP.
* At least PHP 5.3 but higher is better. (working on porting to PHP7).  
* MySQL version 5.6. 
    * phpMyAdmin (Highly Recommended)
    * MySQL Native Driver for PHP  
* Apache2 (latest)  
* FTP (optional) 

# Download 
 [Download Page](https://github.com/poster983/passr/releases)  
### What version should I use?  
The version number placement (v1.2.3) is important. MAJOR.MINOR.PATCH is what it translates to.  
* MAJOR means that this version is NOT backwards compatible with older versions. A MAJOR update will only come out during the summer and winter breaks.  
* MINOR will include new features that are backwards compatible with older versions and the data.   
* PATCH includes minor bug fixes.

PLEASE use the latest patch 

# Install
1. Create a MySQL database.
2. Go to `/config.php` and change the MySQL login values to the correct ones.  
3. Change `$devDebugEchoToggle = 0;` in `/config.php` in order to disable debug echos. (Error echos will still display) (optional)  
4. Change `$defaultTeacherPassword` to the password of your choice.  
5. Point your browser to `/install/` and follow the instructions. 