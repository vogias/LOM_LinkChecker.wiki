This wiki describes how to run the link checker component. 

*** 

## How it works?


The LOM_linkchecker, as part of the [ODS project](http://www.opendiscoveryspace.eu/),  checks the URL exists in the **_technical.location_** element of the [IEEE LOM metadata](http://ltsc.ieee.org/wg12/files/LOM_1484_12_1_v1_Final_Draft.pdf). The program reads a folder contains LOM metadata in XML format and automatically moves those files which include invalid URLs to another folder (let's say broken folder). The file, in our case, is invalid if the _HTTP RESPONSE_ of the URL is not 200.
If the file contains an invalid IEEE LOM metadata (e.g., does not include _technical.location_ element) is also moved to the broken folder. We name the file as 'ill-formed'.

## Requirement
1- **The program is a JAR file and the java JDK should be installed in your machine.** 
JAVA_HOME has to be set in your system as well.

***

## Running the linkchecker

java -jar linkchcker.jar <inputFolder> <badLinksFolder>


***
Results:

When result is 200: the URL is live <br/>
When result is 403 or 404: the URL is broken<br/>
When result is 500: the URL is unreachable due to the server error<br/>
When result is -2: the URL is not a http request (maybe it is a ftp or https request)<br/>
When result is -3: the timeout error <br/>
When result is -4: the connection was refused by the server <br/>
When result is -5: unrecognized error <br/>

## Log file structure

timestamp repo_name metadata_id Livelink|Dead|Not_well_formed 200