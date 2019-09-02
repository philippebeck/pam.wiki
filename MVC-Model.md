# [Model](https://github.com/philippebeck/pam/tree/master/core/Model)

## [1 / PDOFactory](https://github.com/philippebeck/pam/blob/master/core/Model/PDOFactory.php)

> The **PDOFactory** is the *PDO Connection* of the application.  

Available methods :
-  public static function **getPDO**();

## [2 / DatabaseInterface](https://github.com/philippebeck/pam/blob/master/core/Model/DatabaseInterface.php)

> The **DatabaseInterface** must be implemented to *all databases access files to the application*.  

Require methods :
-  public function **getData**(*string $query, array $params = []*);
-  public function **getAllData**(*string $query, array $params = []*);
-  public function **setData**(*string $query, array $params = []*);

## [3 / PDODatabase](https://github.com/philippebeck/pam/blob/master/core/Model/PDODatabase.php)

> The **PDODatabase** must implements *DatabaseInterface*.  
> The **PDODatabase constructor** *injects PDO*.

Available methods :
-  public function **getData**(*string $query, array $params = []*);
-  public function **getAllData**(*string $query, array $params = []*);
-  public function **setData**(*string $query, array $params = []*);
