# PHP-EasySQL-Library
## Database Connection
Before executing any SQL commands to the database, you need to establish a connection between the Web server to the SQL database server.
```
$db = DB::create(
        array(
            'type' => 'pdo', // Optional [Defaults: PDO]
            'sql_ip' => '127.0.0.1', // Required
            'sql_port' => 3306, // Required
            'sql_user' => 'root', // Required
            'sql_pass' => '', // Required
            'sql_db' => 'easySQLLib' // Optional
        ),
        true
    );
```
>>  Parameters: 
> * array SQL_DATA - This array informs the library, how to connect to the database.
> * bool SQL_AUTO_CREATE - If this is enabled, the schema of what ever you called the database will be created, otherwise, if it is disabled then this will not happen. [Defaults: False]
>>  Returns => DB Class

## Executing SQL
### Query
When executing a Query command, this uses `?` for values. This helps security against SQL Injection.
It's recommended that you don't use this for many of the commands to the database.
```
if ($result = $db->query("SELECT ? + ?", array(5, 5)))
    {
        if ($result->hasErrors())
        {
            foreach($result->getErrors() as $err)
                echo $err['message'] . '<br/>';
        }
        else
        {
            echo 'Mathmatical sql statement successful:<br/>';
            foreach($result->getResults() as $res)
                var_dump($res);
        }  
    }
```
>>  Parameters: 
> * string SQL_QUERY_COMMAND - This is the command to be executed by the code.
> * array SQL_FIELDS - This is the array of values that would be replacing the ```?```
>>  Returns => DB Class

### Insert
Insert allows the developer to execute a insert SQL command to the database to insert data into a table.
```
    if ($result = $db->insert("users", array(
        "username" => "John Doe",
        "password" => "password123",
    )))
    {
        if ($result->hasErrors())
        {
            foreach($result->getErrors() as $err)
                echo $err['message'] . '<br/>';
        }
        else
        {
            echo 'Created the user\' with in the table:<br/>';
        }
    }
```
>>  Parameters: 
> * string SQL_TABLE_TARGET - This is the name of the table that we want to insert to.
> * array SQL_FIELDS - This is where we can put values into columns for our new row of data. [Key is the column name, Value is the value that we want to enter]
>>  Returns => DB Class


### Delete
Delete allows the developer to execute a delete SQL command to the database to remove one or more rows within a table.
```
    if ($result = $db->delete("users", array("username", "=", "John Doe")))
    {
        if ($result->hasErrors())
        {
            foreach($result->getErrors() as $err)
                echo $err['message'] . '<br/>';
        }
        else
        {
            echo 'Deleted User:<br/>';
        }
    }
```
>>  Parameters: 
> * string SQL_TABLE_TARGET - This is the name of the table that we want to insert to.
> * array SQL_WHERE_CLAUSE - This array can either take 3 or 4 pairs of variables. (field, operator, value [, conditional) The conditional is an optional variable to help doing (AND, OR)s.
>>  Returns => DB Class

### CreateTable
This method allows the developer to quickly assemble a table.
```
if ($result = $db->createTable("users", array(
        "id" => "INT(11) NOT NULL AUTO_INCREMENT",
        "username" => "VARCHAR(255) NOT NULL",
        "password" => "VARCHAR(255) NOT NULL",
        "" => "PRIMARY KEY(`id`)"
    )))
    {
        if ($result->hasErrors())
        {
            foreach($result->getErrors() as $err)
                echo $err['message'] . '<br/>';
        }
        else
        {
            echo 'Created the user\' table:<br/>';
        }
    }
```
>>  Parameters: 
> * string SQL_TABLE_NAME - This is the table's name.
> * array SQL_FIELDS - This array has a key for the column name, and value as it's SQL Instruction for that column.
>>  Returns => DB Class

### Get
This method allows the developer to quickly grab information for a list of rows within a table.
```
if ($result = $db->get("users", array('username', '=', 'John Doe')))
    {
        if ($result->hasErrors())
        {
            foreach($result->getErrors() as $err)
                echo $err['message'] . '<br/>';
        }
        else
        {
            echo 'User\' Data:<br/>';
            var_dump($result->getFirst());
        }
    }
```
>>  Parameters: 
> * string SQL_TABLE_TARGET - This is the table that it will be targeting.
> * array SQL_FIELDS - This array can either take 3 or 4 pairs of variables. (field, operator, value [, conditional) The conditional is an optional variable to help doing (AND, OR)s.
>>  Returns => DB Class

## Retrieving Data from our Executions 
### getResults
Since all executions return the class where it was called from. You can grab the information from the inline code from the last query.
>>  Returns => 2D arrays

### getFirst
Since `getResults` gives a bunch of arrays, we only need the first one that comes into view from the last query. [Bottom To Top]
>>  Returns => array

### getErrors
This method gives the developer all the Library and SQL errors from the last query.
>>  Returns => 2D arrays

### hasErrors
This checks, if **ANY** errors occured on the last query.
>>  Returns => array
### getExecutedSQL
Gives the last SQL that was executed.
>>  Returns => string

### getCount
Gives the affected rows from the last SQL execution.
>>  Returns => uint
