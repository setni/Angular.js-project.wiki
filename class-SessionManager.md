# API Documentation

## Class SessionManager static
bin\models\
bin\models\mysql\
_use bin\models\mysql\SessionManager_


***

### public static string getCSRFToken()

Get the CSRF token stock in user session.<br>
<br>
@return the current token.<br>

### public static array getSession()

Get the current session of the user<br>
<br>
@return array contain all the session information<br>

### public static void setCSRFToken(_string_ $token)

@param string $token, the CSRF token<br>
<br>
Set the CSRF token to the users session<br>

### public static void setSession(_string_ $APIToken, _string_ $roles = "", _int_ $id)

@param string $APIToken, API secret key (the user mustn't show the token)<br>
@param string $role, The authorisation of the user (optionnal)<br>
@param int $id, the users ID<br>
<br>
Set the users session<br>

### public static void unsetSession()

unset and destroy session.<br>

