# API Documentation

## Class Mysql static
bin\models\
bin\models\mysql\
_use bin\models\mysql\Mysql_


***

### public static void setUser(_Boolean_ $bool)

@param string $bool, True to disable the request security (set to false by default) <br>
Set to true to disable the check of valid user security. Helpfull to add an user management.

### public static array getCurrentUser()

Check the validity of the connected user.<br>
_@return_ success => Boolean, name => name of the current user if true<br>

### public static object getDBDatas (_string_ $sqlQuery, _array_ $params = [])

@param string $sqlQuery, The full sql query <br>
@param array $params, The parameters for the prepare request<br>
To get Data from the dataBase.<br>
Example : <br>
`$sqlQuery = 'SELECT name FROM picture WHERE surname = ?'; $params = ['toto'];`<br>

_@return_ instance of Mysql<br>

### public static array toArray()

Send the result as simple array<br>
_@return_ success => Boolean, result => dataSet if success is true, session => session if success is true<br>

### public static array toArrayAssoc()

Send the result as associative array<br>
_@return_ success => Boolean, result => dataSet if success is true, session => session if success is true<br>

### public static array toObject()

Send the result as Object<br>
@return success => Boolean, result => (stdClass) dataSet if success is true, session => session if success is true<br>

### public static int setDBDatas(_string_ $table, _string_ $conditions, _array_ $params = [])

@param string $table, the table used <br>
@param string $conditions, all specific statement used to perform the request<br>
@param array $params, The parameters for the prepare request<br>
To set Data into dataBase.<br>
Example : <br>
`$table = "picture"; $conditions = '(name, surname) VALUES (?,?)'; $params = ['toto', 'titi'];`<br>

_@return_ insert_ID OR 0 <br>

### public static boolean unsetDBDatas(_string_ $table, _string_ $conditions, _array_ $params = [])

@param string $table, the table used <br>
@param string $conditions, all specific statement used to perform the request<br>
@param array $params, The parameters for the prepare request<br>
To unset Data in Database<br>
Example : <br>
`$table = "picture"; $conditions = 'name = ? AND surname = ?'; $params = ['toto', 'titi'];`<br>
_@return_ true if success OR false else<br>

### public static boolean updateDBDatas(_string_ $table, _string_ $conditions, _array_ $params = [])

@param string $table, the table used <br>
@param string $conditions, all specific statement used to perform the request<br>
@param array $params, The parameters for the prepare request<br>
To update Data in Database<br>
Example : <br>
`$table = "picture"; $conditions = 'name = ? AND surname = ? WHERE id = ?'; $params = ['toto', 'titi', 2];`<br>
_@return_ true if success OR false else<br>