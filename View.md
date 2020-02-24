# [View](https://github.com/philippebeck/pam/tree/master/core/View)

## [1 / PamExtension](https://github.com/philippebeck/pam/blob/master/core/View/PamExtension.php)

> The **PamExtension** is the *Twig Extension* of the application.  
> The **PamExtension constructor** injects the *Superglobals for cookie & session with filters*.

Available methods :
-  public function **url**(*string $page, array $params = []*);
-  public function **getCookieArray**();
-  public function **hasAlert**();
-  public function **readAlert**();
-  public function **getSessionArray**();
-  public function **isLogged**();
-  public function **getUserVar**(string $var);