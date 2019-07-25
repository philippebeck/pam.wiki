# Controller

## 1 / Available methods

The methods **url(), redirect() & render()** of the abstract class **Controller** to manage the _transfers of pages and files_.

To use them, you have to start by creating a class inheriting from the abstract class **Controller**.

## 2 / The Controller of the page

This class must be named & placed like specify in the **FrontController** class:

`yourProject/src/Controller/pageController.php`

where _page_ must be replaced by the name of the page in question.

## 3 / The action of the controller

The **Action** of a Controller must be named in the **FrontController** class:

`Public Service IndexAction () {}`

**index** can be replaced by the name of a CRUD operation if necessary.

## 4 / The Superglobal Controllers

5 controllers manage Superglobals :
-  CookieController
-  FilesController
-  GetController
-  PostController
-  SessionController