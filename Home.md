# What Is Crowddriven?
The Crowddriven(CD) platform is a completely new and revolutionary experience, combining an innovative browse and search platform with an addicting crowdsourcing game, in order to generate continuous engagement from the crowd in relation to television series. Crowddriven exists of an annotation game (CD Tag) and an innovative linked data browser (CD Dive). The developed game allows users to watch a video and simultaneously enter tags in order to generate high-quality tags for specific videos. The linked data browser allows users to share, edit and flag certain events in order to improve their own search experience and that of others.

This platform is focussed on the serie Game of Thrones but is scalable to any project what needs to retrieve annotated data by the crowd and a intuitive browser to navigate through all this data. 

## What is Crowddriven Tag?
![Crowddriven Tag Logo](http://ec2-52-28-200-8.eu-central-1.compute.amazonaws.com:8080/static/img/CDT-logo.jpg)

Crowddriven Tag is an addictive annotation game and developed to gather high qualitative annotated videos of tv-shows/series with the use of the crowd. By integrating appealing game elements for any type of player and an appealing GUI we increased sustainable engagement what is one of the success factors for the platform.


## What is Crowddriven Dive?
...

## History of Crowddriven 
Video data on the web is growing cumulatively every day, future prospects indicate that the amount of video data on the web will only continue to increase. Videos on the web are queried by its description and the tags that the uploader is asked to enter. User-generated tags are generally inefficient for search queries since the user either provides tags which are on an expert level or of low descriptive quality, leading to unfindable videos for the greater crowd.

The Project [Waisda?](http://www.waisda.nl) have found a successful solution for this by creating an annotation game but lacked in some of its features and design. With Crowddriven Tag we have tried to improve the missing factors for further study of the project.

Dive did an successful appeal on creating an intuitive and efficient way of browsing and navigating through structured data. DIVE is in essence not much more than an interface through which users can browse through a large structured database. While DIVE remains untested in terms of general user satisfaction, our change to television show inspired content will likely broaden the target audience significantly. The best part about using DIVE is its potential as a full-fledged knowledge community portal. Much like a Wikia, the original interface could be updated to include detailed descriptions with options to make adjustments, social features for member interaction and even gamification features to inspire users to be active. The upgraded interface is called Crowddriven Dive (CDD).

## What is the system architecture of Crowddriven?
The user address the mainpage Crowddriven Tag and can switch between Dive and Tag. Tags entered in the game of Tag will be added to the MySQL database. The tags who are verified will be added from the MySQL DB to the Cliopatria DB what handles structured data and queries from Dive to represent data. There is currently not a mobile native app build for Tag but is addressable by the mobile browser. 
![](http://marcogp25.twentyfive.axc.nl/System architect v1.00.png)

### Incentives
The Crowddriven incentive model shown below, defines the incentives of the Crowddriven platform. CDT and CDD, both have shared and individual incentives, this is also visualised as the interlink and separation between the platforms. As can be seen in the model, CDT addresses two main individual incentives, the first one is the Game Elements such as leaderboards, badges, etc. Secondly, the Player Types are addressed to understand the audience and how to interact with them by using Game Elements. Both incentives should take care of user-engagement while surfing and playing on CrowDDriven. Dive's incentives are about social features and the contribution to the platform. 

Between both sub-platforms the following incentives are shared; content stats, messages, campaigns, content sequencing and switching between CDT and CDD. 
![](http://marcogp25.twentyfive.axc.nl/Incentivemodel%20V2.png)
