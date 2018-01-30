# Pam's documentation

## I - Installation

Open a terminal, go to _your project folder_, and type:

`composer require pjs/pam`

Copy into _your project folder_ all the contents of the file:

`yourProject/vendor/pjs/pam/Project`

Always in _your project folder_, type in the terminal:

`dump-autoload composer`

## II - MVC

**Pam** is built according to an **MVC** architecture: Model - View - Controller.

## III - Model

### 1 / Available methods

The static **get()** method of the **ModelFactory** class is used to obtain a connection to the database.

And **list(), create(), read(), update(), delete()** methods of the abstract class **Model** are used to perform _CRUD_ operations.

To use them, one must first create a class inheriting the abstract class **Model**.

### 2 / The model of the table

This class must be named & classified in the **ModelFactory** class:

`yourProject / src / Model / tableModel.php`

where _table_ must be replaced by the name of the table in question.

The content of this class can be kept to a minimum:

`class TableModel extends Model {}`

### 3 / The call from a Controller

Just call the necessary method from a controller as follows:

`ModelFactory :: get ('table') -> crud ();`

where _table_ must be replaced by the table in question & _crud_ by the chosen method.

## IV - View

### 1 / Twig

The use of Twig presses a conference of its documentation

### 2 / Pam_Twig_Extension

This is an extension of Twig to define additional functions within the framework.

These functions are 9 in number:
url ()
isLogged ()
user ID ()
Username()
userImage ()
userEmail ()
hasAlert ()
readType ()
read the message ()

### 3 / App_Twig_Extension

This is an _extension_ of **Twig** to define the additional functions in each project.

## V - Controller

### 1 / Available methods

The methods **url(), redirect(), render(), upload()** of the abstract class **Controller** to manage the _transfers of pages and files_.

To use them, you have to start by creating a class inheriting from the abstract class **Controller**.

### 2 / The Controller of the page

This class must be named & placed like specify in the **FrontController** class:

`yourProject/src/Controller/pageController.php`

where _page_ must be replaced by the name of the page in question.

### 3 / The action of the controller

The **Action** of a Controller must be named in the **FrontController** class:

`Public Service IndexAction () {}`

**index** can be replaced by the name of a CRUD operation if necessary.

## VI - Helper

### 1 / The Sessions

The class has many _static methods_:

createSession ()
destroySession ()
isLogged ()
user ID ()
Username()
userImage
USEREMAIL
createAlert ()
hasAlert ()
readType ()
read the message ()

### 2 / The call of Session methods

Just call the necessary method from a **Controller** as follows:

`Session::method();`

where _method_ must be replaced by the method in question.
