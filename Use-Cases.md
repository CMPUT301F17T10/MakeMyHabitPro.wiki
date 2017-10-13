# Habit

|Use case   |01.01.01     |
|-------------|---------------|
|Name| Add New Habit
|Participating actor|User
|Goal|add a new habit
|Trigger| User choose the add a new habit option 
|Precondition| user knows what to input,  giving it a brief title, reason, and date to start.
|Postcondition| Record and store the habit to personal profile and it can be shown in profile successfully.
|Basic Flow| 1.System open the add new habit page
||2. User input details of habit
||3.System stores the valid habit 
|Exception | 3. length (habit title)>20 and length(habit reason)>30 is not valid habit
|      |3.1 Sys displays error 
|      |3.2 Returns to 1
 References| US 01.06.01

-----------------------------------------------------

|Use case   |01.02.01     |
|-------------|---------------|
|Name| Habit Plan
|Participating actor| User
|Goal| plan the habit can regularly occur what days of the week.
|Trigger| User choose the occur days for the habit.
|Precondition| User already in add new habit page and knows what days of the week the habit regularly occur.
|Postcondition| the plan stored in the added habit.
|Basic Flow|1. System load all information. 
||2.User modifies the information.
||3.System store and update the information.
|Exceptions|3 If sys does not save information
|      |3.1 Sys displays error      
|      |3.2 Returns to 1

-----------------------------------------------------

|Use case   |01.03.01     |
|-------------|---------------|
|Name| View Habit
|Participating actor| User
|Goal| View the habit and details post by users or post by other users that participant follows
|Trigger| User click a habit
|Precondition| User is following someone or posted habit
|Postcondition| show the detail of habit
|Basic Flow|1. user click a habit
||2. sys shows the habit detail
|Exceptions| 2 If sys does not show detail
|      |2.1 Sys displays error      
|      |2.2 Returns to 1

-----------------------------------------------------

|Use case   |01.04.01     |
|-------------|---------------|
|Name| Edit habit
|Participating actor| User
|Goal| Edit the user’s own habit
|Trigger| user select the habit that they want to edit.
|Precondition| user is on the profile page and change the details of a habit.
|Postcondition| update the details of a habit successfully.
|Basic Flow|1. System load all information 
||2.User modify details of habit
||3.System store and update the information
|Exceptions| 3. length (habit title)>20 and length(habit reason)>30 is not valid habit the system will reject the change
|      |3.1 Sys displays error      
|      |3.2 Returns to 1
References |US 01.06.01
 
-----------------------------------------------------

|Use case   |01.05.01     |
|-------------|---------------|
|Name| Delete Habit
|Participating actor|User
|Goal| Delete the user’s own habit
|Trigger| user select the habit and delete 
|Precondition| user is on the profile page
|Postcondition| Habit will be deleted
|Basic Flow| 1.User select habit 
||2. User choose “delete”
||3.System deletes the habit
|Exception |  N/A

-----------------------------------------------------

|Use case   |01.07.01     |
|-------------|---------------|
|Name| Today Habit
|Participating actor| User
|Goal|  See what habit need to do today
|Trigger| user view the habit list choose today habit
|Precondition| user is on the profile page
|Postcondition| search today’s habit
|Basic Flow|1. User choose today’s habit  
||2.The system shows the habit need to do today
|Exceptions| 2.today has no habit
|      |2.1 Sys displays error      
|      |2.2 Returns to 1

-----------------------------------------------------

|Use case   |01.08.01     |
|-------------|---------------|
|Name| Habit Type
|Participating actor| User
|Goal|  check the type of habit
|Trigger| check habit details
|Precondition| Habit exists
|Postcondition| visual and statistical habit status
|Basic Flow|1. user click a habit
||2. sys shows a visual and statistical habit status
|Exceptions|2. Sys does not show information
|      |2.1 Sys displays error      
|      |2.2 Returns to 1
-----------------------------------------------------

# Habit Event

|Use case   |02.01.01, 02.02.01, 02.03.01, 02.07.01|
|-------------|---------------|
|Name| Add Habit Event
|Actor| User
|Goal| Add a habit event to a completed habit
|Trigger| User chooses to add event option
|Precondition| User has a completed habit
|Postcondition| habit event shows on habit history
|Flow  |1 Sys prompts user to enter information
|      |2 User inputs required information
|      |3 User inputs optional comment
|      |4 User inputs optional photograph
|      |5 User inputs optional location
|      |6 User submits 
|      |7 System will save user information to the database 
|Exceptions |3 If user comments more than 20 characters
|      |3.1 Sys displays error      
|      |3.2 Returns to 1
|      |4 If user inputs invalid photograph ( image to be under 65536 bytes)
|      |4.1 Sys displays error 
|      |4.2 Returns to 1
|      |7 If sys does not save the user information 
|      |7.1 Sys displays error of incorrect password or username
|      |7.2 Returns to 1

---------------------------------------------------------------- 
|Use case   |02.04.01|
|-------------|---------------|
|Name| View Habit Event
|Actor| User
|Goal| view a habit event
|Trigger| User chooses a habit event 
|Precondition| User has a completed habit event
|Postcondition| Back to a list of habit event
|Flow |1 Sys shows a list of habit event
|     |2 User clicks a habit event
|     |3 Sys shows all details of the habit event
|Exceptions |3 If sys does not show details
|      |3.1 Sys displays error 
|      |3.2 Returns to 1



---------------------------------------------------------------- 
|Use case   |02.05.01, 02.06.01|
|-------------|---------------|
|Name| Edit Habit Event
|Actor| User
|Goal| Edit a habit event
|Trigger| User chooses to edit or delete option
|Precondition| User has a completed habit event
|Postcondition| Back to a list of habit event
|Flow  |1 Sys shows a list of habit event
|      |2 User clicks a habit event
|      |3 Sys shows all details of the habit event
|      |4 User clicks edit or delete button to modify the habit event
|      |5 User clicks save button to save change
|      |6 System will save the modification
|Exceptions |3 If sys does not show details
|      |3.1 Sys displays error 
|      |3.2 Returns to 1
|      |4 If the habit event does not belong to user
|      |4.1 Sys displays error 
|      |4.2 Returns to 1
|      |6 If sys does not save the modification
|      |6.1 Sys displays error 
|      |6.2 Returns to 1

      


---------------------------------------------------------------- 

# Profile

|Use case   |03.01.01     |
|-------------|---------------|
|Name| Create User Account
|Actor| User
|Goal| Create an account
|Trigger| User chooses to create new account option
|Precondition| User does not have an account
|Postcondition| They are able to access their account 
|Flow  | 1. Sys prompts user to enter a Username, Password, First and Last name 
|      | 2. User submits the information required
|      | 3. System will save user information to the database and redirect the user to their new User Page
|Exceptions| If sys does not save the user information or redirect the user
|          |3.1 Sys displays error of either incompatible password, not a unique username
|          |3.2 Returns to 1

           
---------------------------------------------------------------------------
|Use case   |03.01.01     |
|-------------|---------------|
|Name| Login
|Actor| User
|Goal| Log into user's account
|Trigger| User chooses login account option
|Precondition| User has an account
|Postcondition| They have logged in and are able to complete other tasks
|Flow   |1 Sys prompts user to enter username and password
|       |2 User submits username and password
|       |3 Sys grants accept to User account
|Exceptions| 3 If Sys does not grant access
|          | 3.1 Sys displays error of incorrect password or username
|          | 3.2 Returns to 1


---------------------------------------------------------------- 

# Habit History

|Use case   |04.01.01     |
|-------------|---------------|
|Use Case Name|historyListView
|Participating Actors|user
|Goal|view as a list my habit history most recent coming first
|Trigger|The history button clicked
|Precondition|User logged in and have history file already in local device or internet connection.
|Postcondition|On success, the list of habits history displays in reverse chronological order.
|Basic Flow|1. The button clicked, the system checks the local for history file.
||2. History file exists.Read and load data.Turn to step 4 
||3. History file non-exists. Ask the server to distribute the history file by uid. Turn to step 2
||4. Sort the data list by reverse chronological order.
||5. Display the data.
|Exception |2. Empty file. Display nothing.
||3.1 No-internet permission. Ask for it
||3.2 Can’t connect to the server. Through server busy exception and return to main activity(page).
||3.3 The user not registered. Ask to register, turn to register page.
 

---------------------------------------------------------------- 

|Use case   |04.02.01     |
|-------------|---------------|
|Use Case Name|historyListFilter
|Participating Actors|user
|Goal|filter my habit history list to show only a particular type of habit
|Trigger|The filter button clicked
|Precondition|User in history list already. Input the type
|Postcondition|On success, the list of habits history displays which only contains certain type of habits
||Basic Flow|1. The button clicked, input dialog shows up.
||2. System read the input and make it lower-case.
||3. Make a filter in which return a data list pass the input type.
||4. Sort the data list by reverse chronological order.
||5. Display the data.
|Exception|2.1 Empty input. Display everything.
||2.2 Invalid input. Through invalidInputType exception.
||3. None pass on the filter. Return an empty list


---------------------------------------------------------------- 

|Use case   |04.03.01     |
|-------------|---------------|
|Use Case Name|historyListComFilter
|Participating Actors|user
|Goal|filter my habit history list to show only commented habit
|Trigger|The commented button clicked
|Precondition|User in history list already. 
|Postcondition|On success, the list of habits history displays which only contains commented habits
|Basic Flow|1. The button clicked, create a comment filter.
||2. System read and load history list.
||3. Pass the data to the filter to get data list.
||4. Sort the data list by reverse chronological order.
||5. Display the data.
|Exception|3. None pass on the filter. Return an empty list

--------------------------------------------------------------------
# Habit Following and Sharing

|Use case   |05.01.01     |
|-------------|---------------|
|Name| Follow Other Habit
|Participating actor| Users(Participants)
|Goal| User can follow each other’s habit status and view the most recent event
|Trigger| Choose the Follow option on the participant’s home page
|Precondition|1.The User is successful login 
||2.The follower knows the id/name of the person that he wants to follow
|Postcondition| On success, the person who is been followed will display his habit status and recent event. 
|Basic Flow|1.The User enters username and password to log in his account 
||2.Use the search bar to search the person he/she wants to follow 
||3.Click the “follow” button of the person that he wants to follow
||4.If the person approves, the user could see the habit list and recent event of the person. 
|Exceptions|Internet connection error 


----------------------------------------------------------------

|Use case   |05.02.01     |
|-------------|---------------|
|Name| Grant Permission to the Follow Request 
|Participating actor| Users/ Participants
|Goal| Approve or disapprove the follow request that sent by other users
|Trigger| Choose the button of view to follow request list 
|Precondition|1.The user is successfully Login 
||2.Receive the following request from other users 
|Postcondition|On success, the participant can approve the request, and the user can view all the participant’s habit. 
|Basic Flow|1.The User enters username and password to log in his account 
||2.The button of view follow request list will have “1” display
||3.Click the button 
||4.Click the Accept button to let other users follow 
||5.After accepting the request, the user will able to view all the participant’s habit and recent event. 
|Exceptions|Internet connection Error

----------------------------------------------------------------

|Use case   |05.03.01     |
|-------------|---------------|
|Name| View Following Participant habit’s status 
|Participating actor| User/Participant 
|Goal| Allow the participant to view been followed user’s habit status
|Trigger| Click the friends’ Habit Button 
|Precondition| 1.The user is successfully Login 
||2.The user is following other participants 
|Postcondition|On success, the user could view the followed participant’s habit status  
|Basic Flow|1.The User enters use name and password to log in his account 
||2.Click the friends’ Habit Button 
||3.It will display a list of his friend’s habit status base on the Participant’s ID and habit title 
|Exceptions|Internet Connection Error 

-------------------------------------------------------------
# Geolocation and Maps
|Use Case   |  06.01.01|
|-------------|---------------|
|Name| AttachLocationToEvent
|Participating actor| User
|Goal| User attach the current location to a habit event
|Trigger| User select “Attach Current Location” button when creating a new habit event.
|Precondition| User is creating a new habit event
|Postcondition| A current Location was attached to the selected habit event.
|Basic flow|1. The user chooses to attach a current location to the habit event.
||2. App asks for GPS permission of the phone.
||3. If permission granted, the current GPS information will be attached to the habit event.
|Exception|3.1 Permission denied, back to the habit event menu.
||3.2 No internet connection, loading the information with a ‘cancel’ button.


|Use Case| 06.02.01|
|-------------|---------------|
|Name| MapOfHabitEvent
|Participating actor| User
|Goal| Display a map of the habit events with location from filtered habit history list
|Trigger| User filter the habit history
|Precondition| User in habit history list menu.
|Postcondition| On success, map information displayed.
|Basic flow|1. User choose to filter the habit history
||2.After the habit history list updated with filter, the map of habit events with the location also displayed.
|Exception|2.1 No previous habit event in the updated list is attached with a location, display a null map.
||2.2 Updated list is null, display a null map.

| Use Case | 06.03.01|
|-------------|---------------|
|Name| MapOfEventsForFollowee
|Actor| User
|Goal| Display a map of the recent habit events with location from the user’s followee
|Trigger| User selects the followee he want’s to check for recent habit events
|Precondition| User is following some participant.s
|Postcondition| On success, Map displayed.
|Basic flow|1. User selects the followee
||2.Map displayed with all other followee information
|Exception| 2.1 Followee does not have any habit events with the location, display null map.

| Use Case | 06.04.01 |
|-------------|---------------|
|Name| HighlightHabitEvent
|Actor| User
|Goal| Highlight the habit events of the user or his followee that within 5km of the current location.
|Trigger| Open map menu
|Precondition| User has previous habit event with location or user’s followee has at least one habit event with location
|Postcondition| On success, display map.
|Basic flow|1. Open map menu.
||2.Display the map with current location in the center
||3.Display all the events which happen within the range of 5km from user’s historic events and user’s followee’s history events
|Exception|1.1 GPS not available for locating the current address, try to get the GPS permission from the phone.
||1.3 No events were selected. Display null map.




---------------------------------------------------------------
# Offline Behavior

|Use case   |07.01.01     |
|-------------|---------------|
|Use Case Name|offlineActivity
|Participating Actors|user
|Goal|to add, edit, or delete a habit event while offline, and have any of these changes synchronized once I get connectivity
|Trigger|The internet connected and user add edit or delete a habit
|Precondition|User is registered. 
|Postcondition|On success, the data will be stored locally in update file
|Basic Flow|1. User add, edit, or delete a habit event.
||2. The system creates update file and records the action. And change the local history file.
||3. Save both files.
|Exception|2. Update file already exists. Open the old one
||2.1 return to 1

--------------------------------------------------------------------

|Use case   |07.02.01     |
|-------------|---------------|
|Use Case Name|updateActivity
|Participating Actors|system
|Goal|synchronize update file to server sides
|Trigger|The internet connect and update file exists
|Precondition| User is registered. And in the main page with internet and update file
|Postcondition| On success, the data will be synchronized between client and server
|Basic Flow|1. In the Main page, the system notifies the update file and internet 
||2. System load the update file line by line as queries.
||3. Update server query by query.
||4. Delete update file.
||5. Ask server for new historical data.
|Exception|3. Update file corrupt(Invalid query). Stop updating and delete the update file.
||3.1 returns to 1