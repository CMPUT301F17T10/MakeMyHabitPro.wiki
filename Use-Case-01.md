# Use Case 01.01.01
|Use case   |01.01.01     |
|-------------|---------------|
|Name| Add New Habit
|Participating actor|User
|Goal|add a new habit
|Trigger| User choose the add a new habit option 
|Precondition| user knows what to input,  giving it a brief title, reason, and date to start.
|Postcondition| Record and store the habit to personal profile and it can shown in profile successfully.
|Basic Flow| 1.System open the add new habit page
||2. User input details of habit
||3.System stores the valid habit 
|Exception | 1. length (habit title)>20 and length(habit reason)>30 is not valid habit
||2. habit title is empty is not valid habit
 References| US 01.06.01

#Use case 01.02.01

|Use case   |01.02.01     |
|-------------|---------------|
|Name| Habit Plan
|Participating actor| User
|Goal| plan the habit can regularly occur what days of the week.
|Trigger| User choose the occur days for habit.
|Precondition| User already in add new habit page and knows what days of the week the habit regularly  occur.
|Postcondition| the plan stored in the add habit.
|Basic Flow|1. System load all information. 
||2.User modify the information.
||3.System store and update the information.
|Exceptions| N/A

#Use case 01.03.01

|Use case   |01.03.01     |
|-------------|---------------|
|Name| View Habit
|Participating actor| User
|Goal| View the habit and details post by users or post by other users that participant follows
|Trigger| User choose the main screen
|Precondition| User is following someone or posted habit
|Postcondition| show the detail of habit
|Basic Flow|1. user scroll the list of the habit 
|Exceptions| N/A

#Use case 01.04.01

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
|Exceptions| 1. length (habit title)>20 and length(habit reason)>30 is not valid habit the system will reject the change
References |US 01.06.01
 

#Use case 01.05.01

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
||3.System delete the habit
|Exception |  N/A


#Use case 01.07.01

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
|Exceptions| 1.today has no habit

#Use case 01.08.01

|Use case   |01.08.01     |
|-------------|---------------|
|Name| Habit Type
|Participating actor| User
|Goal|  check the type of habit
|Trigger| check habit details
|Precondition| Habit exists
|Postcondition| visual and statistical habit status
|Basic Flow|1. show detail of habit 
||2. and statistical habit status
|Exceptions| N/A

#Use case US 05.01.01

|Use case   |05.01.01     |
|-------------|---------------|
|Name| Follow Other Habit
|Participating actor| Users(Participants)
|Goal| User can follow each other’s habit status and view the most recent event
|Trigger| Choose the Follow option on the participant’s home page
|Precondition|1.The User is successful login 
||2.The follower knows the id/name of the person that he wants to follow
|Postcondition| On success, the person who is been followed will display his habit status and recent event. 
|Basic Flow|1.The User enters usename and password to log in his account 
||2.Use the search bar to search the person he/she wants to follow 
||3.Click the “follow” button of the person that he wants to follow
||4.If the person approves, the user could see the habit list and recent event of the person. 
|Exceptions|Internet connection error 

#Use case US 05.02.01

|Use case   |05.02.01     |
|-------------|---------------|
|Name| Grant Permission to the Follow Request 
|Participating actor| Users/ Participants
|Goal| Approve or disapprove the follow request that sent by other users
|Trigger| Choose the button of view follow request list 
|Precondition|1.The user is successfully Login 
||2.Receive the following request from other users 
|Postcondition|On success, the participant can approve the request, and the user can view all the participant’s habit. 
|Basic Flow|1.The User enters usename and password to log in his account 
||2.The button of view follow request list will have “1” display
||3.Click the button 
||4.Click the Accept button to let other users follow 
||5.After accepting the request, the user will able to view all the participant’s habit and recent event. 
|Exceptions|Internet connection Error