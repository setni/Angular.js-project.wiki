# API Documentation

## static class SessionManager
bin\models\
<br>
bin\models\mysql\
<br><br>
_use bin\models\mysql\SessionManager_


***

### public static string getCSRFToken()

Get the CSRF token stock in user session.<br>
<br>
_@return_ the current token.<br>

### public static array getSession()

Get the current session of the user<br>
<br>
_@return_ array contain all the session information<br>

### public static void setCSRFToken(_string_ $token)

_@param_ string $token, the CSRF token<br>
<br>
Set the CSRF token to the users session<br>

### public static void setSession(_string_ $APIToken, _string_ $roles = "", _int_ $id)

_@param_ string $APIToken, API secret key (the user mustn't show the token)<br>
_@param_ string $role, The authorisation of the user (optionnal)<br>
_@param_ int $id, the users ID<br>
<br>
Set the users session<br>

### public static void unsetSession()

unset and destroy session.<br>

