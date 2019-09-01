# [Controller](https://github.com/philippebeck/pam/tree/master/core/Controller)

## [1 / FrontContoller](https://github.com/philippebeck/pam/blob/master/core/Controller/FrontController.php)

> The **FrontController** is the *Router* of the application.  
> The **FrontContoller constructor** launch the *4 first methods*, then you need to call the run method...

Available methods :
-  public function **setTemplate**();
-  public function **parseUrl**();
-  public function **setController**();
-  public function **setAction**();
-  public function **run**();

## [2 / Controller](https://github.com/philippebeck/pam/blob/master/core/Controller/Controller.php)

> The **Controller** must be inherited from *all controllers in the application*.  
> The **Controller** inherits from the *GlobalController*.

Available properties :
-  protected **$twig**; (*@var Environment*)
-  All properties of the GlobalController by inheritance.

Available methods :
-  public function **url**(*string $page, array $params = []*);
-  public function **redirect**(*string $page, array $params = []*);
-  public function **render**(*string $page, array $params = []*);
-  All methods of the GlobalController by inheriting.

## [3 / GlobalController](https://github.com/philippebeck/pam/blob/master/core/Controller/GlobalController.php)

> The **GlobalController** is inherited from the *Controller*.  
> The **GlobalController constructor** injects *all Superglobals Controllers into the properties*.

Available properties :
-  protected **$cookie**; (*@var CookieController*)
-  protected **$env**; (*@var EnvController*)
-  protected **$files**; (*@var FilesController*)
-  protected **$get**; (*@var GetController*)
-  protected **$post**; (*@var PostController*)
-  protected **$request**; (*@var RequestController*)
-  protected **$server**; (*@var ServerController*)
-  protected **$session**; (*@var SessionController*)

## 4 / The Superglobals Controllers

> The **Superglobals** are managed to *get all datas* & *set what's necessary*.

8 controllers manage Superglobals :
-  *CookieController*
-  *EnvController*
-  *FilesController*
-  *GetController*
-  *PostController*
-  *RequestController*
-  *ServerController*
-  *SessionController*

### 4.1 / CookieController

> The CookieController is inherited from the GlobalController through the Controller.

Available methods :
-  public function **createCookie**(*string $name, string $value = '', int $expire = 0*);
-  public function **destroyCookie**(*string $name*);
-  public function **getCookieArray**();
-  public function **getCookieVar**(*string $var*);
-  public function **createAlert**(*string $message*);
-  public function **hasAlert**();
-  public function **readAlert**();

### 4.2 / EnvController

> The EnvController is inherited from the GlobalController through the Controller.

Available methods :
-  public function **getEnvArray**();
-  public function **getEnvVar**(string $var);

### 4.3 / FilesController

> The FilesController is inherited from the GlobalController through the Controller.

Available methods :
-  public function **getFilesArray**();
-  public function **getFileArray**();
-  public function **getFileVar**(string $var);
-  public function **uploadFile**(string $fileDir);

### 4.4 / GetController

> The GetController is inherited from the GlobalController through the Controller.

Available methods :
-  public function **getGetArray**();
-  public function **getGetVar**(string $var);

### 4.5 / PostController

> The PostController is inherited from the GlobalController through the Controller.

Available methods :
-  public function **getPostArray**();
-  public function **getPostVar**(string $var);

### 4.6 / RequestController

> The RequestController is inherited from the GlobalController through the Controller.

Available methods :
-  public function **getRequestArray**();
-  public function **getRequestVar**(string $var);

### 4.7 / ServerController

> The ServerController is inherited from the GlobalController through the Controller.

Available methods :
-  public function **getServerArray**();
-  public function **getServerVar**(string $var);

### 4.8 / SessionController

> The SessionController is inherited from the GlobalController through the Controller.

Available methods :
-  public function **createSession**(*int $id, string $name, string $image, string $email*);
-  public function **destroyDestroy**();
-  public function **isLogged**();
-  public function **getSessionArray**();
-  public function **getUserArray**();
-  public function **getUserVar**(string $var);
