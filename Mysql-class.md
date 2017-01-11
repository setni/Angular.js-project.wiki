# API Documentation

## Class Mysql static
_use models\mysql\Mysql_


### public static method setUser(Boolean $bool)

Set to true to disable the check of valid user security. Helpfull to add an user management

### public static method getCurrentUser()

Check the validity of the connected user.
@return (array) success => Boolean, name => name of the current user if true

### public static method getDBDatas (string $sqlQuery, array $params = [])

To get Data from the dataBase.
Example : $sqlQuery = 'SELECT name FROM picture WHERE surname = ?'; $params = ['toto'];

@return instance of Mysql

### public static method toArray()

Send the result as simple array
@return (array) success => Boolean, result => dataSet if success is true, session => session if success is true

### public static method toArrayAssoc()

Send the result as associative array
@return (array) success => Boolean, result => dataSet if success is true, session => session if success is true

### public static method toObject()

Send the result as Object
@return (array) success => Boolean, result => (stdClass) dataSet if success is true, session => session if success is true

### public static method setDBDatas(string $table, string $conditions, array $params = [])

To set Data into dataBase.
Example : $table = "picture"; $conditions = '(name, surname) VALUES (?,?)'; $params = ['toto', 'titi'];

@return (integer) insert_ID OR (Boolean) false 

### public static method unsetDBDatas(string $table, string $conditions, array $params = [])

To unset Data in Database
Example : $table = "picture"; $conditions = 'name = ? AND surname = ?'; $params = ['toto', 'titi'];
@return (Boolean) true OR false

### public static method updateDBDatas(string $table, string $conditions, array $params = [])

To update Data in Database
Example : $table = "picture"; $conditions = 'name = ? AND surname = ? WHERE id = ?'; $params = ['toto', 'titi', 2];
@return (Boolean) true OR false