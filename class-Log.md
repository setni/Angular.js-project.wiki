# API Documentation

## final static class Log
namespace
<br>
bin\log\
<br><br>
use bin\log\Log


***

###public static string error (_string_ $message, _array_ $context = [])

_@param_ string $message, the unprepare message to log<br>
_@param_ array $context, the parameters for the prepare message<br>
<br>
Log a message in the log file in tmp/logs/error.log <br>
Example : <br>
` Log::error("Controller exception : No controller {class} not found", ['class' => 'myclass']);`<br>
<br>
_@return_ full prepare message<br>
###public static string debug (_string_ $message, _array_ $context = [])

_@param_ string $message, the unprepare message to log<br>
_@param_ array $context, the parameters for the prepare message<br>
<br>
Log a message in the log file in tmp/logs/debug.log <br>
Example : <br>
` Log::debug("I want to log this variable {var1} and this {var2}", ['var1' => $var1, 'var2' => $var2]);`<br>
<br>
_@return_ full prepare message<br>
###public static string warning (_string_ $message, _array_ $context = [])

_@param_ string $message, the unprepare message to log<br>
_@param_ array $context, the parameters for the prepare message<br>
<br>
Log a message in the log file in tmp/logs/warning.log <br>
Example : <br>
` Log::warning("The method {method} not found", ['class' => 'myMethod']);`<br>
<br>
_@return_ full prepare message