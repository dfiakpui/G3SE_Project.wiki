## #adb.php class reference.
# courses Class
A class to interface with mysql. It receives and manipulates data from the assistant database.
## Fields
### $str_query
Stores the reference to the dataset after a query is executed successfully by query () method
Methods
## courses()
Constructor method
## add_course ($code,$name,$department,$description,$year,$semester)
This function is to add or insert information into the database. Four fields are required, thus, the code, name, department and description. 


Returns all information in the se_courses database
