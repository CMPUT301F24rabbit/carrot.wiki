# Part 2
## Diego
* Worked on Organizer Views and storyboard
* Did CRC Cards for WaitList<User> (Live data of users), OrganizerHomeView, AdminDb class
* Updated wiki and backlog tasks

## Vedant
* Worked on the Admin view and Login/ Signup screen UI and Story board
* Uploaded user senarios  01.05.02,  02.01.02, 02.04.02, 02.06.02 to the Backlog.
* Completed CRC cards for OrganizerWaitListImpl, EventDetailsView, AdminDb <<interface>> 


## Angela
* Did CRC Cards for LogInView, Image, AdminHomeView
* Drafted rough version of Entrant User Interface with Hooriya
* Entered User Stories into backlog: 03.06.01, 03.03.01, 02.07.02, 02.05.03, 01.05.01, 01.03.03, 01.03.02, 01.03.01, 02.02.03, 01.08.01
* Created Wiki and made pages for: Home Page, Feedback Page, Glossary, Project Timeline, Storyboard Sequence Outline, User Interface Mockup Outline, User Stories, and the Work Distribution page in addition to my work for it.


## Josh
* Did CRC cards for ParticipantWaitListImpl, MapView, OrganizerWaitListConfigurator
* Worked on Organizer Views and linking storyboard with Diego
* Updated backlog with assigned User Stories

## Hooriya
* Did CRC cards for Notification, CreateEventView, ParticipantHomeView 
* Worked on entrant view of storyboard and mockup with Angie 
* Updated Backlog for user stories US 01.04.01, US 01.04.03, US 01.06.02, US 02.01.01, US 02.06.01, US 02.07.03, US 03.03.02


## James
* Did CRC Cards for ParticipantWaitListConfigurator, EditEventView, QrCodeView
* Worked on mockup UI admin views and storyboard with Vedant
* Entered assigned backlog tasks into wiki

***
# Part 3
## Diego
* Worked on and completed the following US
* US 01.05.03 
* US 01.02.03
* US 01.01.01
* US 02.03.01
* US 01.02.01
* US 02.02.03
* US 02.08.01
* Created the models and controllers for User, Event, Notification, and Waitlist
* Created the models and controllers for User, Event, Notification, and Waitlist
* Wrote classes for updating the following tables in firebase: user table, notification table, waitlist table, and event table
* Helped with the UML
* Continuously participated in pull requests and design reviews

## Vedant
* US 02.01.03
* US 02.06.02
* Created new classes for Facilty profiles to be used throughout the project
* Implmented firebase Methods for organizers and Facility Profiles
* Updated Figma with new user stories and storyboard sequences
* Made edits to Storyboard and UI from recommended changes
* Worked on UML
* In progress:
   - US 01.05.02
   - US 03.07.01



## Angela
* Set up and started working on the UML diagram    
* I have helped worked on US:
    - 01.01.01   
    - 01.01.02   
    - 01.02.02   
    - 01.04.03   
    - 02.02.01   
    - 02.02.05   
    - 02.02.03   
    - 02.06.01   
    - 02.06.02   
    - 02.06.03       
* I made homepage view for entrant   
    - UI elements for this (Displaying upcoming events and waitlisted events)   
    - Sending Entrant to their profile    
    - Sending Entrants to their waitlisted events    
* I made homepage view for Organizer (Manage profile button, create event button, recycler view for all events tied to Organizer)    
    - UI elements    
    - Made EventArrayAdapter    
    - Made EventRecyclerAdapter    
    - Display all events organizer has tied to them  
    - Organizer can click on an event in the recycler view and go to the event details page       
* Fleshed out the EventDetailsView java and xml to display the event (Posterholder image, title, location, date, time, details)      
    - User can edit/delete/generate lists       
    - when generating lists the user can choose between canceled/waitliste/accepted   
* EntrantEditUserDetails was not showing up correctly so I made it reflect the Entrants details. I additionally added some toggle buttons for notifications.        
* Continue work on wiki as needed   
* Fixed some bugs with the EntrantHomeView due to waitlist implementation.
* Worked on creating and switching everything over to use generic FirestoreCallback because it was giving me issues when I was trying to implement the lottery system.   

## Josh
* Worked on the UML diagram (all the view classes)
* Worked and helped on assigned user stories from backlog making the necessary classes and .xml files
    - US 01.01.02 
    - US 01.02.02 
    - US 01.08.01
    - US 02.01.03
    - US 02.07.01
    - US 03.04.01 
* Made UI and Unit tests for user stories 
* Implemented firebase methods for entrant leaving waitlists, and admin deleting events
* Also implemented views to pull from firebase for browsing events and see event details

## Hooriya
* Worked on UML - making relationships
* Continuously participated in pull requests and design reviews
* Added all the javadoc comments on every file - Tried very hard to generate it
* Continue work on wiki as needed   
* Create Event page 
* Fixed bugs in View Events, Event Generation, Leaving Waitlist, waitlist views
* Updated the backlog for everyone
* Wrote UI and Unit tests for everything I made for User stories and for all the models
* Helped with the following user stories:
    - US 02.07.01 (Organizer send notifications to all entrants)
    - US 02.07.02 (Organizer send notification to select entrants)
    - US 02.07.03 (Organizer send notification to canceled entrants)
    - US 01.02.01 (User provides information)
    - US 01.02.02 (User update information) 
    - US 02.03.01 (Limit number of entrants) 
* Worked on US - was unable to complete before deadline 
    - US 02.05.02 (Organizer tell system to draw lottery)
    - US 02.05.03 (Organizer tell system to draw replacement lottery)
    - US 01.05.01 (Entrant extra chance to be chosen) 

## James
* Worked on following user stories:
    - US 03.05.01 (Admin browsing all profiles) 
    - US 03.02.01 (Admin can delete profiles)
    - US 02.06.01 (Organizer can view their event's joined waitlist)
    - US 03.01.01 (Admin can delete events and their corresponding waitlists)
* Helped with the following user stories:
    - US 02.07.01 (Organizer send notifications to all entrants)
    - US 02.07.02 (Organizer send notification to select entrants)
    - US 02.07.03 (Organizer send notification to canceled entrants)
* Wrote tests for above user stories (UI and Unit tests).
* addressed feedback related to UI Mockup and Storyboard.
* updated UI mockup for US 01.08.01
***

# Part 4
## Diego
* Worked on fixing UI tests. Fixed almost all of the tests we had for part 3 and added more. 
* Fix waitlist array adapter
* Updated Controllers for Events, Notifications, and Waitlist objects
* Completed the following user stories
>  * US 02.05.01 As an organizer I want to send a notification to chosen entrants to sign up for events.
>  * US 02.05.02 As an organizer I want to set the system to sample a specified number of attendees to register for the event
>  * US 02.05.03 As an organizer I want to be able to draw a replacement applicant from the pooling system when a previously selected 
applicant cancels or rejects the invitation
>  * US 01.05.02 As an entrant I want to be able to accept the invitation to register/sign up when chosen to participate in an event
>  * US 01.05.01 As an entrant I want another chance to be chosen from the waiting list if a selected user declines an invitation to sign up
>  * US 01.05.03 As an entrant I want to be able to decline an invitation when chosen to participate in an event
>  * US 02.03.01 As an organizer I want to OPTIONALLY limit the number of entrants who can join my waiting list

## Vedant
* Worked on the App Geolocation features by integrating API tools.
    - US 01.08.01
    - US 02.02.02
    - US 02.02.03
    - US 02.06.02
    - US 02.01.03
* Updated the UI elements for Facility profiles for a smoother flow
* Added utility to the app that is gets the users current location on sign-up
* Created Map views in the app to either see the facility location or where the entrants are located
* Fixed UI elements and got rid of redundant objects and code
* Updated Backlogs
* Worked on UML Diagram

## Angela
* Set up Firebase Storage folders and permissions       
* Completed the following User Stories: 
    - US 01.03.01       
    - US 01.03.02         
    - US 01.03.03       
* Fixed a bunch of code that needed to pull profile images and poster images         
* Hooriya and I created all of the deterministically generated profile images         
* Created the background images       
* Applied the background randomly to Activities/Views when they are visited       
* Fixed up each xml to make the content easier to read          
* Created application icon and set it up in android studios          
* Updated and streamlined older code to update it with new image interfaces
* Helped update the Wiki with new images and links       
* Helped with the UML Diagram         

## Josh
* Completed User Stories
    - US 01.06.01
    - US 01.06.02
    - US 02.01.01
    - US 02.01.02
    - US 03.03.02
* Set up firebase to be updated relating to QR code
* Updated necessary classes and .xml files related to generating and displaying QR codes
* Tested and made sure QR codes worked as intended
* Updated GitHub Backlog for completed User Stories


## Hooriya
* Set up firebase for posters
* made the deterministically generated profile pictures
* Completed user stories:
    - US 02.04.01
    - US 02.04.02
    - US 03.06.01
    - US 03.03.01
* Updated all the views which require the events poster to be uploaded
* Updated the whole UI 
* Fixed a lot of the bugs
* Worked on UML
* Updated backlog and figma 
* UI test for create event
* Generated javadoc + added the comments

## James
* Completed user stories:
    - US 03.07.01
    - US 02.07.01
    - US 02.07.02
    - US 02.07.03
* Fixed AdminHomeView to display previews of each browsing list
* Helped with displaying facility profile details on event details
* UI tests for OrganizerNotificationTest, OrganizerWaitlistTest, FacilityProfileTest
* fixed general bugs with waitlist size      

