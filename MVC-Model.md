# [Model](https://github.com/philippebeck/pam/tree/master/core/Model)

## [1 / PDOFactory](https://github.com/philippebeck/pam/blob/master/core/Model/PDOFactory.php)

> The **PDOFactory** is the *PDO Maker* of the application.  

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

## [4 / ModelFactory](https://github.com/philippebeck/pam/blob/master/core/Model/ModelFactory.php)

> The **ModelFactory** is the *Model Maker* of the application.  
> The **ModelFactory** call the static method *PDOFactory::getPDO();*

Available methods :
-  public static function **getModel**(string $table);

## [5 / ModelInterface](https://github.com/philippebeck/pam/blob/master/core/Model/ModelInterface.php)

> The **ModelInterface** must be implemented to *all models access files to the application*.  

Require methods :
-  public function **listData**(*string $value = null, string $key = null*);
-  public function **createData**(*array $data*);
-  public function **readData**(*string $value, string $key = null*);
-  public function **updateData**(*string $value, array $data, string $key = null*);
-  public function **deleteData**(*string $value, string $key = null*);

## [6 / Model](https://github.com/philippebeck/pam/blob/master/core/Model/Model.php)

> The **Model** must implements *ModelInterface*.  
> The **Model constructor** *injects DatabaseInterface value into $database* & create the Model

Available properties :

    protected $database; (@var DatabaseInterface)
    protected $table; (@var string)

Available methods :
-  public function **listData**(*string $value = null, string $key = null*);
-  public function **createData**(*array $data*);
-  public function **readData**(*string $value, string $key = null*);
-  public function **updateData**(*string $value, array $data, string $key = null*);
-  public function **deleteData**(*string $value, string $key = null*);
