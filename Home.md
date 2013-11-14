This wiki describes how to run the link checker component. 

*** 

## How it works?

The LOM_linkchecker, as part of the [ODS project](http://www.opendiscoveryspace.eu/),  checks the URL exists in the **_technical.location_** element of the [IEEE LOM metadata](http://ltsc.ieee.org/wg12/files/LOM_1484_12_1_v1_Final_Draft.pdf) and stores the results in a mySQL database. The program reads a folder contains LOM metadata in XML format and automatically moves those files which include invalid URLs to another folder (let's say broken folder). The file, in our case, is invalid if the _HTTP RESPONSE_ of the URL is not 200.
If the file contains an invalid IEEE LOM metadata (e.g., does not include _technical.location_ element) is also moved to the broken folder. We name the file as 'ill-formed'.

## Requirement
1- **The program is a JAR file and the java JDK should be installed in your machine.** 
JAVA_HOME has to be set in your system as well.

2- **MySQL (any version) should be also installed in your system** 


***

## Running the linkchecker

Step 1: restore the backup exists [here](https://mega.co.nz/#!LgZWmASD!FLXVWCpj-ofRRyiPF65ZkFPcg4A-l8aG6Utm-2pASsg) (linkchecker.sql) in MySQL. After restoring, you should have: 
 - A database entitled **_linkchecker_**
 - A table entitled **_log_**

This database includes a table with four fields: logID, URL, FileName, TimeStamp

logID: is identifier of the logs
URL: the URL of the metadata ( it returns "Error" when the URL doesn't exist)
FileName: full path the checked file
TimeStamp: Data and time of checking 

Step 2: The jar file of the linkchecker is available at [here](https://mega.co.nz/#!mgYlSJoL!Hp-991OinsZjmIAdv_o9ZCYpnhAvrtyLExATfMrdpRA). Run the link checker with the following parameters in order:

  a- metadata folder (e.g., "C:\lomfiles") <br/>
  b- username ( the user of MySQL DB that has access to the linkchecker DB e.g., _root_) <br/> 
  c- password ( the password of MySQL user) <br/>
  d- broken Folder (the folder that broken files take place e.g., "C:\brokenfiles")<br/>

This is an example of running the jar file:

For windows:
> lom_linkchecker C:\lomfiles root password C:\brokenfiles

For Linux:
> lom_linkchecker /usr/lomfiles root password /usr/lomfiles/brokenfiles


***
Results in the database:

When result is 200: the URL is live <br/>
When result is 403 or 404: the URL is broken<br/>
When result is 500: the URL is unreachable due to the server error<br/>
When result is -2: the URL is not a http request (maybe it is a ftp or https request)<br/>
When result is -3: the timeout error <br/>
When result is -4: the connection was refused by the server <br/>
When result is -5: unrecognized error <br/>

## Log file structure

> DATE---METHOD---KIND---JAVACLASS---REPONAME---RECORDSNUM---DEADLINKS---NOTWELLFORMED 