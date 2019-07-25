# View

## 1 / Twig

The use of Twig presses a conference of its documentation

## 2 / Twig_Extension

Extensions of Twig define additional functions within the view.

These extensions are 3 :
-  ControllerTwigExtension
-  CookieTwigExtension
-  SessionTwigExtension

## 3 / ControllerTwigExtension

The only method available for the moment is :
-  url()

## 4 / CookieTwigExtension

The avalaible methodes are :
-  getCookieArray()
-  getCookieVar($var)
-  hasAlert()
-  readAlert()

## 4 / SessionTwigExtension

The avalaible methodes are :
-  isLogged()
-  getSessionArray()
-  getUserArray()
-  getUserVar($var)

This is an _extension_ of **Twig** to define the additional functions in each project.