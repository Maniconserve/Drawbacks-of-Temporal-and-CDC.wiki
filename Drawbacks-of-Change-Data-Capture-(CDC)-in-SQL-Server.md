1. Creating the Database
  
![image](https://github.com/user-attachments/assets/b53a86de-bea6-466d-8ef9-9d489808a2fd)
________________________________________
2. Creating the Employees Table
 
![image](https://github.com/user-attachments/assets/8bb7a44d-65af-4103-9d3e-322d341ef6b3)

![image](https://github.com/user-attachments/assets/e0e3cd4b-df28-47bb-a0f5-d4a5a5f698b9)
 
This table will be tracked for changes using CDC.
________________________________________
3. Enabling CDC
CDC must be enabled at two levels:
a. At the Database Level
b. At the Table Level

![image](https://github.com/user-attachments/assets/303dc8c9-df64-4e60-b288-3d825e493887)
 
These commands activate CDC on the changedatacapture database and configure the Employees table to be tracked.
________________________________________
4. Inserting Data into Employees Table

![image](https://github.com/user-attachments/assets/3e4009c9-4d3c-4475-8b58-712dfc580148)

Two records are inserted into the Employees table.
________________________________________
5. Verifying the Changes in the CDC History Table

![image](https://github.com/user-attachments/assets/d9bef2b0-bc62-4fce-9a65-30c1648eb8b6)
 
•	This query returns data from the CDC change table.
•	We can observe that the inserted rows appear in the change table.
 
![image](https://github.com/user-attachments/assets/134eccbc-9500-40cb-9b11-3281ab71878c)
________________________________________
6. Updating Records and Observing CDC Behaviour

![image](https://github.com/user-attachments/assets/9be7b2e1-d15f-46b3-9510-89ac391ecc86)
 
After executing the update:
•	The change table (cdc.dbo_Employees_CT) now contains entries for both the old and the updated values.
•	The changes are recorded with metadata such as __$start_lsn, a unique binary value assigned automatically by SQL Server.
 
![image](https://github.com/user-attachments/assets/a635ef75-7065-44e9-a2be-28cd2e94ca0c)
________________________________________
7. Attempting to Modify the CDC Table
Attempting to add additional user-defined columns to the CDC change table is not allowed.
 
![image](https://github.com/user-attachments/assets/15318b5a-c04a-4365-a0c6-668dbb3b5fe4)

![image](https://github.com/user-attachments/assets/40f26d58-e95f-493e-b39a-f32e1bfb8bb9)
 
This operation will fail because CDC tables are system-managed and schema modifications are restricted.
________________________________________
Conclusion:
From above operations we observed that, In CDC
- __start_lsn(a column in CDC history table) is unique but cannot be assigned custom values; auto-assigned as `binary(10)`.
- Update operations insert two rows: old state and updated state.
