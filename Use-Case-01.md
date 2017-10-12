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

