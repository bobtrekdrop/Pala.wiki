### Donderdag 25 juni
- Made the profile part of the tableview
- Commented code
- Structured code to better handle data in appropriate places
- REPORT.md

### Woensdag 24 juni
- Chatstable layout
- App icon
- More clarity in wall view (e.g. why are there no users shown)
- Pull to refresh
- Disable chat push notifications when user is in chat

### Dinsdag 23 juni
- Made Wall layout
- Login view layout
- FB Buttons added
- Switch to enter if you like boys or girls

### Maandag 22 juni
- Event tableview layout changed

### Zondag 21 juni
- SlideMenuController implemented

### Zaterdag 20 juni
- Finished saving chat history
- Implemented method to fetch unseen messages from the PubNub server. Fetches only the messages since the last save to userdefaults
- Push notifications while app is active changed with the LNNotification library, so that it will show up as a ribbon on top of screen in stead of as an alertview
- Added support for multiple events

### Vrijdag 19 juni
- Implemented chat with the PubNub library

### Donderdag 18 juni
- Streamlined querying users. Now only the relevant users are queried instead of: query all users -> check which are relevant
- Person class introduced to represent persons other than the current user. Done for clarity but mostly to not have to query that users time and time again.
- Made the flow/loading/querying more efficient.

### Dinsdag 16 juni
- Got chat functionality working :dancer: 

### Maandag 15 juni
- Implemented PubNub
- Added push notifications
- Added cloud code to match users, so that the match will be added to the other user's account as well

### Zondag 14 juni
- Completed matching users
- Debugged liking/disliking users
- Created FB test user's to test interaction between different users
- Read up on PubNub & Parse Cloud Code, will be used for chat feature

### Vrijdag 12 juni
- Made the collection view with the user's at the same event
- Implemented liking and disliking user's
- liked/disliked user's don't show up on wall anymore

### Woensdag 10 juni

- Streamlined Facebook login/logout flow. Now you can logout from your profile/event page, where you go back to the login screen
- Made query for users at the same event. Now I have to fill the Wall(CollectionViewController) with these users.

### Dinsdag 9 juni

- Made the profile view, where the user's profilepicture, name and age is loaded. The age is calculated from the user's FB birthday, so that it updates when he gets older. For the profilepicture I used SDWebImage, that handles the asynchronous image loading and caching of the image. This will also be used for the Wall.
- In the same view the user selects his event. The user now selects the event from a TableView, but I want to make this a collectionview later. Right now want to work on the core functionality so that later I'll work on UI.

### Maandag 8 juni

- Worked on improving the asynchronous processes of querying Facebook. Had to read up on completion handlers to split the data handling from the viewcontroller.

### Zondag 7 juni

- Made the login and facebook query. An activity indicator will be shown while the facebook login en query is being done. After that the user will continue to the next view.
- Made the structure of the UI, really simple for now. I want to get to work on the core functionality.
