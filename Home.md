# Welcome to the SPLogBeagle wiki!

## How it work.
When user send search request web application iterate over locations and find all proper log files (that has in filename timestamp between start and finish date).
If specified search string is proper Guid then application find and return all rows with this Correlation uid.
Else application find all correlation uid's for row contain search string in message column and then find and return all rows with this Correlation uid's.
When all files processed application return result object with 2 properties:
 **LogFiles** 
 **ElapsedMilliseconds**

**LogFiles** - object's list with properties
  Name - log filename
  Count - found rows count
  Data - found rows
 **ElapsedMilliseconds** - milliseconds spent to process search request

If option IsRemoteProcessor set to 'true' then files not coping to local temp folder.
Else for each search request application create temp folder, then copy log file to this folder, process file, delete them, process next file and after processed all log files, then delete temp folder.

Temp folder filenames generated based on parameter 'TempFilesDirNamePattern' from web.config file.
