# API Documentation

## static class Mysql
namespace
<br>
bin\models\mysql\
<br><br>
use bin\models\mysql\Mysql


***


### public static array getCurrentUser()

Check the validity of the connected user.<br>
<br>
_@return_ success => Boolean, name => name of the current user if true<br>

### public static object getDBDatas (_string_ $sqlQuery, _array_ $params = [])

_@param_ string $sqlQuery, The full sql query <br>
_@param_ array $params, The parameters for the prepare request<br>
<br>
To get Data from the dataBase.<br>
Example : <br>
`$sqlQuery = 'SELECT name FROM picture WHERE surname = ?'; $params = ['toto'];`<br>
<br>
_@return_ instance of Mysql<br>

### getDBDatas -> public static array toArray()

Send the result as simple array<br>
<br>
_@return_ success => Boolean, result => dataSet if success is true, session => session if success is true<br>

### getDBDatas -> public static array toArrayAssoc()

Send the result as associative array<br>
<br>
_@return_ success => Boolean, result => dataSet if success is true, session => session if success is true<br>

### getDBDatas -> public static array toObject()

Send the result as Object<br>
@return success => Boolean, result => (stdClass) dataSet if success is true, session => session if success is true<br>

### public static int setDBDatas(_string_ $table, _string_ $conditions, _array_ $params = [])

_@param_ string $table, the table used <br>
_@param_ string $conditions, all specific statement used to perform the request<br>
_@param_ array $params, The parameters for the prepare request<br>
<br>
To set Data into dataBase.<br>
Example : <br>
`$table = "picture"; $conditions = '(name, surname) VALUES (?,?)'; $params = ['toto', 'titi'];`<br>
<br>
_@return_ insert_ID OR 0 <br>

### public static void setUser(_Boolean_ $bool)

_@param_ string $bool, True to disable the request security (set to false by default) <br>
<br>
Set to true to disable the check of valid user security. Helpfull to add an user management.<br>
### public static boolean unsetDBDatas(_string_ $table, _string_ $conditions, _array_ $params = [])

_@param_ string $table, the table used <br>
_@param_ string $conditions, all specific statement used to perform the request<br>
_@param_ array $params, The parameters for the prepare request<br>
<br>
To unset Data in Database<br>
Example : <br>
`$table = "picture"; $conditions = 'name = ? AND surname = ?'; $params = ['toto', 'titi'];`<br>
<br>
_@return_ true if success OR false else<br>

### public static boolean updateDBDatas(_string_ $table, _string_ $conditions, _array_ $params = [])

_@param_ string $table, the table used <br>
_@param_ string $conditions, all specific statement used to perform the request<br>
_@param_ array $params, The parameters for the prepare request<br>
<br>
To update Data in Database<br>
Example : <br>
`$table = "picture"; $conditions = 'name = ? AND surname = ? WHERE id = ?'; $params = ['toto', 'titi', 2];`<br>
<br>
_@return_ true if success OR false else<br>