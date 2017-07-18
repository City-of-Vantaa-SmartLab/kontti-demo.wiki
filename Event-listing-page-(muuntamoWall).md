## muuntamoWall
This feature lists events by the given dates. The gui as of #48 allows only to change the startdate and nogui. Enddate is not designed for end user as of #48.  

It uses the following gets:
* startdate
* enddate
* nogui

### startdate
Format YYYY-MM-DD  
Where the db query starts.  
If the date is invalid, it starts from today's date.  

### enddate
Format YYYY-MM-DD  
Where the db query ends.  
If the date is invalid, it will be the same as startdate

### nogui
Variable that modifies the page. Used values are null,1,2.  
Null (not set) shows the gui.  
1 doesn't print the gui.  
2 shows events as JSON data, leaving out events that do not have a date (establishment free to use, establishment closed).  

## Files
* muuntamoWall.php
* muuntamoWallpink.css
* muuntamoWallConfig.php
* \Pages\mod\functions.php

muuntamoWall.php contains the logic and output.  
muuntamoWallConfig.php contains the texts used in muuntamoWall.php.
