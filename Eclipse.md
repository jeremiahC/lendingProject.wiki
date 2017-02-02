### This page is an informative page for eclipse installation, errors and etc.

***

### Installation

1. download file at this link https://thewebteamgroup.slack.com/files/jeremiah/F3Z6MPSD6/eclipse.zip
2. extract the file
3. open the eclipse folder and look for eclipse.exe
4. run the file

### Creating Maven-Spring project in Eclipse

Step 1. Create a New Maven Project
Click 'File' -> 'New' -> 'Other' -> 'Maven Project' and then click 'Next'.

Step 2. Select project name and location.  
Use the default Workspace location or specify the location if necessary.

Step 3. Select an archetype
Select the maven-archetype-quickstart archetype from the list. It's a simple Maven web structure that will help get you started.

Step 4. Enter the Group id and Artifact Id
Enter the Group Id and Artifact Id and click 'Finish'

_Note: download maven first before creating a project_

### Creating Maven-Spring Project in Eclipse(Error -  Could not resolve archetype)

1. Open Window > Preferences
2. Open Maven > Archetypes
3. Click 'Add Remote Catalog' and add the following:
    * Catalog File: https://repo1.maven.org/maven2/archetype-catalog.xml
    * Description: maven catalog

