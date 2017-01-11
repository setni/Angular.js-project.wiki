# API Documentation

## Class Mysql static
_use models\mysql\Mysql_


***

### public static method setUser(_Boolean_ $bool)

Set to true to disable the check of valid user security. Helpfull to add an user management

### public static method getCurrentUser()

Check the validity of the connected user.<br>
_@return_ (array) success => Boolean, name => name of the current user if true<br>

### public static method getDBDatas (_string_ $sqlQuery, _array_ $params = [])

To get Data from the dataBase.<br>
Example : <br>
`$sqlQuery = 'SELECT name FROM picture WHERE surname = ?'; $params = ['toto'];`<br>

_@return_ instance of Mysql<br>

### public static method toArray()

Send the result as simple array<br>
_@return_ (array) success => Boolean, result => dataSet if success is true, session => session if success is true<br>

### public static method toArrayAssoc()

Send the result as associative array<br>
_@return_ (array) success => Boolean, result => dataSet if success is true, session => session if success is true<br>

### public static method toObject()

Send the result as Object<br>
@return (array) success => Boolean, result => (stdClass) dataSet if success is true, session => session if success is true<br>

### public static method setDBDatas(_string_ $table, _string_ $conditions, _array_ $params = [])

To set Data into dataBase.<br>
Example : <br>
`$table = "picture"; $conditions = '(name, surname) VALUES (?,?)'; $params = ['toto', 'titi'];`<br>

_@return_ (integer) insert_ID OR (Boolean) false <br>

### public static method unsetDBDatas(_string_ $table, _string_ $conditions, _array_ $params = [])

To unset Data in Database<br>
Example : <br>
`$table = "picture"; $conditions = 'name = ? AND surname = ?'; $params = ['toto', 'titi'];`<br>
_@return_ (Boolean) true OR false<br>

### public static method updateDBDatas(_string_ $table, _string_ $conditions, _array_ $params = [])

To update Data in Database<br>
Example : <br>
`$table = "picture"; $conditions = 'name = ? AND surname = ? WHERE id = ?'; $params = ['toto', 'titi', 2];`<br>
_@return_ (Boolean) true OR false<br>