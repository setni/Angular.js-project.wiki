# API Documentation

## Class Mysql static
_use models\mysql\Mysql_


### public static method setUser(_Boolean_ $bool)

Set to true to disable the check of valid user security. Helpfull to add an user management

### public static method getCurrentUser()

Check the validity of the connected user.
_@return_ (array) success => Boolean, name => name of the current user if true

### public static method getDBDatas (_string_ $sqlQuery, _array_ $params = [])

To get Data from the dataBase.
Example : 
`$sqlQuery = 'SELECT name FROM picture WHERE surname = ?'; $params = ['toto'];`

_@return_ instance of Mysql

### public static method toArray()

Send the result as simple array
_@return_ (array) success => Boolean, result => dataSet if success is true, session => session if success is true

### public static method toArrayAssoc()

Send the result as associative array
_@return_ (array) success => Boolean, result => dataSet if success is true, session => session if success is true

### public static method toObject()

Send the result as Object
@return (array) success => Boolean, result => (stdClass) dataSet if success is true, session => session if success is true

### public static method setDBDatas(_string_ $table, _string_ $conditions, _array_ $params = [])

To set Data into dataBase.
Example : 
`$table = "picture"; $conditions = '(name, surname) VALUES (?,?)'; $params = ['toto', 'titi'];`

_@return_ (integer) insert_ID OR (Boolean) false 

### public static method unsetDBDatas(_string_ $table, _string_ $conditions, _array_ $params = [])

To unset Data in Database
Example : 
`$table = "picture"; $conditions = 'name = ? AND surname = ?'; $params = ['toto', 'titi'];`
_@return_ (Boolean) true OR false

### public static method updateDBDatas(_string_ $table, _string_ $conditions, _array_ $params = [])

To update Data in Database
Example : 
`$table = "picture"; $conditions = 'name = ? AND surname = ? WHERE id = ?'; $params = ['toto', 'titi', 2];`
_@return_ (Boolean) true OR false