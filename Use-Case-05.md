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

#Use case US 05.03.01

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
