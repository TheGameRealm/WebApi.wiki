I will update this document shortly but we do have a lot of ideas and we've already completed several proof of concept applications including integration with the Amazon Echo. We hope to migrated our current proof of concept code into a new clean Web API project along with enabling the Amazon Echo Project for public consumption. Currently the Echo Project is in test mode and only accessible by our test team.

The project will be SQL Database driven. The database will be made up of maps which link to a table of cells. The cells contain the respective position and directions of movement that are allowed. Each cell will have properties, events, and allowed actions.

Properties will include descriptions of the area, is the area hostile such as animals that will attack, level of creatures found on the map or difficult of performing actions. Please take notes that these concepts are still just concepts and haven't been decided or implemented.

As soon as the API has enough functionality to perform basic game play we will develop and publish a front-end to interaction with the API. Are currently plans are to integrate an Amazon Echo for voice adventure, A Web Site for basic navigation. The website will likely go through several stages of development including an HTML 5 Canvas addition and finally one or more supported Mobile Platforms, possibly developed using Xamarin.


