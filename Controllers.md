# Controllers

## 1 / Controller

> The **Controller** must be inherited from *all controllers in the application*.

Available properties :
-  protected **$twig**; (*@var Environment*)
-  All properties of the GlobalController by inheritance.

Available methods :
-  public function **url**(*string $page, array $params = []*);
-  public function **redirect**(*string $page, array $params = []*);
-  public function **render**(*string $page, array $params = []*);
-  All methods of the GlobalController by inheriting.

## 2 / GlobalController

> The **GlobalController** is inherited from the *Controller*.

Available properties :
-  protected **$cookie**; (*@var CookieController*)
-  protected **$env**; (*@var EnvController*)
-  protected **$files**; (*@var FilesController*)
-  protected **$get**; (*@var GetController*)
-  protected **$post**; (*@var PostController*)
-  protected **$request**; (*@var RequestController*)
-  protected **$server**; (*@var ServerController*)
-  protected **$session**; (*@var SessionController*)

## 3 / FrontContoller



## 4 / The Superglobal Controllers

8 controllers manage Superglobals :
-  *CookieController*
-  *EnvController*
-  *FilesController*
-  *GetController*
-  *PostController*
-  *RequestController*
-  *ServerController*
-  *SessionController*