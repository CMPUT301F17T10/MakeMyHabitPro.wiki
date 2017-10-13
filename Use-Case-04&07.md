
# Use Case 04.01.01
Use Case Name：historyListView
Participating Actors：user
Goal: view as a list my habit history most recent coming first
Trigger: The history button clicked
Precondition: User logged in and have history file already in local device or internet connected.
Postcondition: On success, the list of habits history displays in  reverse chronological order.
Basic Flow:
1. The button clicked, system check the local for history file.
2. History file exists.Read and load data.Turn to step 4 
3. History file non-exists. Ask server to distribute the history file by uid. Turn to step 2
4. Sort the data list by reverse chronological order.
5. Display the data.
Exception:
2. Empty file. Display nothing.
3.1 No-internet permission. Ask for it
3.2 Can’t connect to server. Through server busy exception and return to main activity(page).
3.3 The user not registered. Ask to register, turn to register page.
 

# Use Case 04.02.01
Use Case Name：historyListFilter
Participating Actors：user
Goal:  filter my habit history list to show only a particular type of habit
Trigger: The filter button clicked
Precondition: User in history list already. Input the type
Postcondition: On success, the list of habits history displays which only contains certain type of habits
Basic Flow:
1. The button clicked, input dialog shows up.
2. System read the input and make it lower-case.
3. Make a filter in which return a data list pass the input type.
4. Sort the data list by reverse chronological order.
5. Display the data.
Exception:
2.1 Empty input. Display everything.
2.2 Invalid input. Through invalidInputType exception.
3. None pass on filter. Return an empty list

# Use Case 04.02.01
Use Case Name：historyListFilter
Participating Actors：user
Goal:  filter my habit history list to show only a particular type of habit
Trigger: The filter button clicked
Precondition: User in history list already. Input the type
Postcondition: On success, the list of habits history displays which only contains certain type of habits
Basic Flow:
1. The button clicked, input dialog shows up.
2. System read the input and make it lower-case.
3. Make a filter in which return a data list pass the input type.
4. Sort the data list by reverse chronological order.
5. Display the data.
Exception:
2.1 Empty input. Display everything.
2.2 Invalid input. Through invalidInputType exception.
3. None pass on filter. Return an empty list

# Use Case 04.02.01
Use Case Name：historyListFilter
Participating Actors：user
Goal:  filter my habit history list to show only a particular type of habit
Trigger: The filter button clicked
Precondition: User in history list already. Input the type
Postcondition: On success, the list of habits history displays which only contains certain type of habits
Basic Flow:
1. The button clicked, input dialog shows up.
2. System read the input and make it lower-case.
3. Make a filter in which return a data list pass the input type.
4. Sort the data list by reverse chronological order.
5. Display the data.
Exception:
2.1 Empty input. Display everything.
2.2 Invalid input. Through invalidInputType exception.
3. None pass on filter. Return an empty list


# Use Case 04.03.01
Use Case Name：historyListComFilter
Participating Actors：user
Goal:  filter my habit history list to show only commented habit
Trigger: The commented button clicked
Precondition: User in history list already. 
Postcondition: On success, the list of habits history displays which only contains commented habits
Basic Flow:
1. The button clicked, create a comment filter.
2. System read and load history list.
3. Pass the data to the filter to get data list.
4. Sort the data list by reverse chronological order.
5. Display the data.
Exception:
3. None pass on filter. Return an empty list


# Use Case 07.01.01
Use Case Name：offlineActivity
Participating Actors：user
Goal:   to add, edit, or delete a habit event while offline, and have any of these changes synchronized once I get connectivity
Trigger: The internet unconnect and user add edit or delete a habit
Precondition: User is registered. 
Postcondition: On success, the data will be stored locally in update file
Basic Flow:
1. User add, edit, or delete a habit event.
2. System create update file and record the action. And change the local history file.
3. Save both file.
Exception:
2. Update file already exists. Open the old one

# Use Case 07.01.02
Use Case Name：updateActivity
Participating Actors：system
Goal:  synchronize update file to server sides
Trigger: The internet connect and update file exists
Precondition: User is registered. And in main page with internet and update file
Postcondition: On success, the data will be synchronized between client and server
Basic Flow:
1. In Main page the system notifies the update file and internet 
2. System load the update file line by line as queries.
3. Update server query by query.
4. Delete update file.
5. Ask server for new history data.
Exception:
3. Update file corrupt(Invalid query). Stop updating and delete the update file.

