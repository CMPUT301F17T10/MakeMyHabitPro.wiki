# Habit

** Use Case 01.01.01**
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

-----------------------------------------------------
**Use case 01.02.01**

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

-----------------------------------------------------
**Use case 01.03.01**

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

-----------------------------------------------------
**Use case 01.04.01**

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
 
-----------------------------------------------------
**Use case 01.05.01**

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

-----------------------------------------------------
**Use case 01.07.01**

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

-----------------------------------------------------
**Use case 01.08.01**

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

-----------------------------------------------------
# Habit Event



**Use Case 1**

Name: Create User Account

Actor: User

Goal: Create an account

Trigger: User chooses create new account option

Precondition: User does not have an account

Postcondition: They are able to access their account 

Flow  

      1) Sys prompts user to enter a Username, Password, First and Last name 

      2) User submits the information required

      3) System will save user information to the database and redirect the user to their new User Page

Exceptions

      3) If sys does not save the user information or redirect the user

      3.1) Sys displays error of either incompatible password, not a unique username

      3.2) Returns to 1

References 

      US 03.01.01 

           
---------------------------------------------------------------------------
**Use Case 2**

Name: Login

Actor: User

Goal: Log into user's account

Trigger: User chooses login account option

Precondition: User has an account

Postcondition: They have logged in and are able to complete other tasks

Flow  

      1) Sys prompts user to enter username and password

      2) User submits username and password

      3) Sys grants accept to User account

Exceptions
      
      3) If Sys does not grant access

      3.1) Sys displays error of incorrect password or username

      3.2) Returns to 1

References

      US 03.01.01 

---------------------------------------------------------------- 
**Use Case 3**

Name: Add Habit Evevt

Actor: User

Goal: Add a habit event to a completed habit

Trigger: User chooses add event option

Precondition: User has a completed habit

Postcondition: habit event shows on habit history

Flow  

      1) Sys prompts user to enter information

      2) User inputs required information

      3) User inputs optional comment

      4) User inputs optional photograph

      5) User submits 

      6) System will save user information to the database 

Exceptions
      3) If user comments more than 20 characters

      3.1) Sys displays error 
      
      3.2) Returns to 1

      4) If user inputs invalid photograph ( image to be under 65536 bytes)

      4.1) Sys displays error 
      
      4.2) Returns to 1

      6) If sys does not save the user information 

      6.1) Sys displays error of incorrect password or username

      6.2) Returns to 1

References

      US 02.01.01, US 02.02.01, US 02.03.01, US 02.07.01 

---------------------------------------------------------------- 
**Use Case 4**

Name: View Habit Evevt

Actor: User

Goal: view a habit event

Trigger: User chooses a habit event 

Precondition: User has a completed habit event

Postcondition: Back to a list of habit event

Flow  

      1) Sys shows a list of habit event

      2) User clicks a habit event

      3) Sys shows all details of the habit event

Exceptions
      3) If sys does not shows details

      3.1) Sys displays error 
      
      3.2) Returns to 1

      
References

      US 02.04.01

---------------------------------------------------------------- 
**Use Case 5**

Name: Edit Habit Evevt

Actor: User

Goal: Edit a habit event

Trigger: User chooses edit or delete option

Precondition: User has a completed habit event

Postcondition: Back to a list of habit event

Flow  

      1) Sys shows a list of habit event

      2) User clicks a habit event

      3) Sys shows all details of the habit event

      4) User clicks edit or delete button to modify the habit event

      5) User clicks save button to save change
      
      6) System will save the modification

Exceptions
      3) If sys does not shows details

      3.1) Sys displays error 
      
      3.2) Returns to 1

      4) If the habit event dose not belong to user

      4.1) Sys displays error 
      
      4.2) Returns to 1

      6) If sys does not save the modification

      6.1) Sys displays error 

      6.2) Returns to 1

      
References

      US 02.05.01, US 02.06.01

---------------------------------------------------------------- 