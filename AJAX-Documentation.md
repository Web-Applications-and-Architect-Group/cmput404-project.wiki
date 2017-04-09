### General Information:   
AJAX was specifically used in home.html, for pulling Github events and friend requests. 
Therefore, when there are new Github events or new friend requests, AJAX will dynamically update the web page without requiring the viewer to refresh the page.   

The AJAX used in this project was done with idea from [Abram Hindle's Lecture note](http://webdocs.cs.ualberta.ca/~hindle1/2014/CMPUT404-AJAX-Slides/#/)   
Source code: [AJAX for home.html](https://github.com/Web-Applications-and-Architect-Group/cmput404-project/blob/TSK-777/cmput404_project/templates/home.html)

### AJAX for pulling author's friend request:  
AJAX helps to notify new friend requests to users when they are viewing posts, and users could choose to accept or reject friend requests right at the stream page without heading to friend page.  
#### How it works?   
* Upon loading the page, the javascript function inside home.html will check if the user is logged in. 
* As long as the user is logged in, the update() function for AJAX will retrieve friend requests based on user id.
* If there are new friend requests, users will be alert by a small window at the left column, with information of requester and buttons to accept or reject requests.
* After the user responds to requests, AJAX will pass the response to friend request and remove the alert. If the user accepts the friend request, then the user will automatically follow the requester and they have friend-relationship. Else, the friend request will be removed.

### AJAX for pulling Github events:
AJAX helps to update Github events when there are new commits at user's Github. 

#### How it works?
* When the user clicks the button "Pull Github Events", there is an AJAX call which passes the Github name to function pullGithub() and asks to return Github events.
* If the Github name exists, function pullGithubByName() will returns all events in order of published time.
* The Github events will be pulled automatically then.

