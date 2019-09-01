# Controllers

## 1 / Controller

> This Controller must be inherited from all controllers in the application.

Available property :
-  protected **$twig**;
-  All properties of the GlobalController by inheritance.

Available methods :
-  public function **url**(string $page, array $params = []);
-  public function **redirect**(string $page, array $params = []);
-  public function **render**(string $page, array $params = []);
-  All methods of the GlobalController by inheriting.

## 2 / GlobalController


## 3 / FrontContoller



## 4 / The Superglobal Controllers

8 controllers manage Superglobals :
-  CookieController
-  EnvController
-  FilesController
-  GetController
-  PostController
-  RequestController
-  ServerController
-  SessionController