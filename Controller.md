# [Controller](https://github.com/philippebeck/pam/tree/master/core/Controller)

## [1 / FrontContoller](https://github.com/philippebeck/pam/blob/master/core/Controller/FrontController.php)

> The **FrontController** is the *Router* of the application.

Available methods :
-  public function **setTemplate**();
-  public function **parseUrl**();
-  public function **setController**();
-  public function **setAction**();
-  public function **run**();

## [2 / Controller](https://github.com/philippebeck/pam/blob/master/core/Controller/Controller.php)

> The **Controller** must be inherited from *all controllers in the application*.
>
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
>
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

> The **Superglobals** are managed to *get all datas* & *set what it's necessary*.

8 controllers manage Superglobals :
-  *CookieController*
-  *EnvController*
-  *FilesController*
-  *GetController*
-  *PostController*
-  *RequestController*
-  *ServerController*
-  *SessionController*