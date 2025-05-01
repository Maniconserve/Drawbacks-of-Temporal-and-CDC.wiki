1. Creating the Temporal Database
 
This command creates a new SQL Server database named TemporalDB where we will demonstrate the functionality of temporal (system-versioned) tables.
 
![image](https://github.com/user-attachments/assets/c39e4b94-b369-4bee-bc8e-35eb19c6c04c)

________________________________________
2. Creating the Temporal Table Employees

![image](https://github.com/user-attachments/assets/a95ed9b5-79af-4fda-96ba-439751ea497f)

![image](https://github.com/user-attachments/assets/fb37321c-3133-4d89-8f78-c1a655c5d25a)
 
________________________________________
3. Inserting Data into the Employees Table

![image](https://github.com/user-attachments/assets/349e7aa9-4f42-472a-be68-93675e0f65e2)

Two employee records are inserted into the Employees table. At this point, the EmployeesHistory table remains empty because no changes have been made yet.
________________________________________
4. Viewing Current and Historical Data

![image](https://github.com/user-attachments/assets/d8155311-d2f6-40d3-a222-eead49345ab8)
 
•	The first query retrieves the current data from the Employees table.
•	The second query shows the history, which will be empty until a change occurs.

![image](https://github.com/user-attachments/assets/65b1f954-265a-464b-8415-1c06ea8c7d4e) 
________________________________________
5. Updating a Record to Generate History

![image](https://github.com/user-attachments/assets/b6b0a148-1aee-4ed3-9bd5-7b52e50654cd)
 
Once this update is executed, SQL Server automatically archives the previous version of Alice's record to the EmployeesHistory table.
 
![image](https://github.com/user-attachments/assets/ee0b419d-790b-4126-9bd7-284e7eb4ee1b)
________________________________________
6. Attempting to Add Extra Columns to the History Table

![image](https://github.com/user-attachments/assets/f9617405-f23e-4596-a4d3-9f7804dee795)
 
While this command may appear valid, SQL Server does not allow manual schema modifications (like adding new columns) to the history table of a system-versioned temporal table. Attempting this will result in an error.
Important: History tables are meant to be managed automatically by SQL Server to ensure the integrity of system-versioned data. User modifications are restricted.

![image](https://github.com/user-attachments/assets/bc70704d-7807-45db-a817-599c378abafd)
________________________________________
Conclusion:
From above operations we observed that, In Temporal tables
-  Insert operations do not create entries in the history table; only updates and deletes do.
-  Custom columns (such as unique identifiers) cannot be added to the history table manually.
