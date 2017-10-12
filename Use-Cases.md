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