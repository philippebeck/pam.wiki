# Documentation

## I - Installation

Open a terminal, go to _your project folder_, and type:

`$ composer require pjs/pam`

Copy into _your project folder_ all the contents of the folder:

`yourProject/vendor/pjs/pam/Project`

Always in _your project folder_, type in the terminal:

`$ composer dump-autoload`

## II - MVC

**Pam** is built according to an **MVC** architecture: Model - View - Controller.

## III - Model

### 1 / Available methods

The static **getModel()** method of the **ModelFactory** class is used to obtain the model of a specific table.

And **listData(), createData(), readData(), updateData() & deleteData()** methods of the abstract class **Model** are used to perform _CRUD_ operations.

To use them, one must first create a class inheriting the abstract class **Model**.

### 2 / The model of the table

This class must be named & classified in the **ModelFactory** class:

`yourProject/src/Model/*table*Model.php`

where *table* must be replaced by the name of the table in question.

The content of this class can be kept to a minimum:

`class TableModel extends Model {}`

### 3 / The call from a Controller

Just call the necessary method from a controller as follows:

`ModelFactory::getModel('*table*')->*crud*Data();`

where *table* must be replaced by the table in question & *crud* by the chosen method.

## IV - View

### 1 / Twig

The use of Twig presses a conference of its documentation


### 2 / Twig_Extension

Extensions of Twig define additional functions within the view.

These extensions are 3 :
* ControllerTwigExtension
* CookieTwigExtension
* SessionTwigExtension

### 3 / ControllerTwigExtension

The only method available for the moment is :
* url()

### 4 / CookieTwigExtension

The avalaible methodes are :
* getCookieArray()
* getCookieVar($var)
* hasAlert()
* readAlert()

### 4 / SessionTwigExtension

The avalaible methodes are :
* isLogged()
* getSessionArray()
* getUserArray()
* getUserVar($var)

This is an _extension_ of **Twig** to define the additional functions in each project.

## V - Controller

### 1 / Available methods

The methods **url(), redirect() & render()** of the abstract class **Controller** to manage the _transfers of pages and files_.

To use them, you have to start by creating a class inheriting from the abstract class **Controller**.

### 2 / The Controller of the page

This class must be named & placed like specify in the **FrontController** class:

`yourProject/src/Controller/pageController.php`

where _page_ must be replaced by the name of the page in question.

### 3 / The action of the controller

The **Action** of a Controller must be named in the **FrontController** class:

`Public Service IndexAction () {}`

**index** can be replaced by the name of a CRUD operation if necessary.

### 4 / The Superglobal Controllers

5 controllers manage Superglobals :
* CookieController
* FilesController
* GetController
* PostController
* SessionController