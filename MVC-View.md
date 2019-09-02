# [View](https://github.com/philippebeck/pam/tree/master/core/View)

## [1 / PamTwigExtension](https://github.com/philippebeck/pam/blob/master/core/View/PamTwigExtension.php)

> The **PamTwigExtension** is the *Twig Extension* of the application.  
> The **PamTwigExtension constructor** injects the *Superglobals for cookie & session with filters*.

Available methods :
-  public function **url**(*string $page, array $params = []*);
-  public function **getCookieArray**();
-  public function **hasAlert**();
-  public function **readAlert**();
-  public function **getSessionArray**();
-  public function **isLogged**();
-  public function **getUserVar**(string $var);