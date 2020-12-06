# App05: Product Stock Application (with console based UI)
*Students need to take a copy of this wiki page for their documentation, See [Wiki Documentation](https://github.com/BNU-CO452/BlueJ-Apps/wiki/CO452-Wiki-Documentation) which has a link to a video demonstration*
## Description
This is the first BlueJ application that will offer a user interface so that the application can be run by a user without using the BlueJ Object Bench.  It is based on the Stock Manager which contained a list of products that were being stocked and sold.

This application uses the **StockManager** and **Product** classes from App04 and adds a user interface class **StockApp** and a **Program** class which can be used to run the application without having to create any objects first.

The **InputReader** class is there to assist simple user input in the terminal window sometimes referred to as the console or command window.

![Class Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/appo5-classes.jpg)

## Requirements
### Feature Stage 1 - User Output   
The application should be a standard Java Application with a **Program** class and a main() method which can be used without creating a Program object.
The main() method in the Program class should create a **StockApp** which can print out a simple heading with the name of the application and the author name (you).  It should look something like what is shown below   

![Program Heading](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/ProgramHeading.jpg)   
Most methods accesses by the user should include good, clear messages to the user (System.out.println), and any method should print out messages to the use that cover most of the simple mistakes a user could make.  Marks will be deducted for unclear or incomplete messages to the user.
### Features Stage 2 - User Menu
The first feature that is required by the user is to be offered a menu of choices.  The user will enter their choice as a word, and in the first instance the menu can just offer the following choices:-
1. **Add** a new Product to stock list
2. **Print** all the products in stock
3. **Quit** the application
### Features Stage 3 - Additional Features
Once the basic menu is working then extend the menu to offer the following additional features.  You may want to use the **StockDemo** class to add more products to the stock to make testing easier.
1. **Remove** a product from stock list
2. **Deliver** a quantity of product
3. **Sell** a quantity of product
4. **Print** all the products in stock
5. **Search** and print a list of products based on part of the product name
6. **Low Stock** print a list of products whose stock levels are low
7. **Re-Stock** Re-stock all the low stock items up to a set minimum level
8. **Quit** the application
## Program Design
### UML: Use Case Diagram
![UML: Use Case Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/UCD-App05.jpg)

### UML: Class Diagram (10 marks)
I have investigated the different Java IDEs (Integrated Development Environments) as some of them support UML, and in particular JDeveloper by Oracle can be used to easily create a full class diagram (see below).  JDeveloper also can create use case, sequence and activity diagrams.  It is also free.

[Best Java IDEs for 2020](https://github.com/BNU-CO452/BlueJ-Apps/wiki/Java-IDEs)   

#### BlueJ Extensions
Please watch this short video (10 mins) on how to extend BlueJ so that it can produce a more detailed Class diagram, however it is difficult to product and has no ability to show the relationships between the classes.  The multi-project workspace extension, is in my view worth installing and I use it all the time.  Similarly adding getter/setters automatically is worth using.    
[Installing BlueJ Extensions Video](https://www.youtube.com/watch?v=x3p01Eh-kTY&feature=youtu.be&ab_channel=DerekPeacock)
#### Visual Paradigm
Visual Paradigm is a full CASE (Computer Aided Software Engineering) tool that can generate code from diagrams and diagrams from code.  Only the Standard Edition and above can create a class diagram from java code.  So you can use that by downloading and installing the 1 month free trial edition.   

Please watch this video [How to Create Class and Use Case Diagrams using Visual Paradigm](https://www.youtube.com/watch?v=_eiKjYQ99ZM&feature=youtu.be&ab_channel=DerekPeacock)

*The student must replace this UML diagram with their own class diagram!*
![Class Diagram](https://github.com/wilsondwayne/BlueJApps/blob/master/images/APP05%20Classes.jpg)
images/APP05 Classes.jpg
### Black Box Testing (10 marks)
*The student must complete the following black box tests.  The actual product and id can be changed*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Add Product | id = 111,<br/> Name = "Samsung Galaxy S10" | Product added |it is supposed to add product  |it did add the product |
| 02 | Add Product | id = 112,<br/> Name = "Samsung Galaxy S20" | Product added | it is supposed to add product  |it did add the product  |
| 03 | Add Product | id = 113,<br/> Name = "Apple iPhone 11" | Product added | it is supposed to add product  |it did add the product  |
| 04 | Add Product | id = 114,<br/> Name = "Apple iPhone 12" | Product added | it is supposed to add product  |it did add the product  |
| 05 | Add Product | id = 115,<br/> Name = "Motorola G9 Plus" | Product added | it is supposed to add product  |it did add the product  |
| 06 | Add Product<br/>(duplicate ID) | id = 103,<br/> name = "New Product" | Error Message |i have written code that eliminates the need to check for duplicates  | no duplicates |
| 07 | Add Product<br/>(blank name) | id = 116,<br/> name = "" | Error Message | it is supposed to come up with a error message saying to add a name of the product  |it does not do this and add the product anyways |
| 08 | Remove Product | id = 113| Product removed | it is supposed to remove the selected product|it remove the product that is wanted |
| 09 | Remove Product<br/>(invalid ID) | id = 203| Error Message |it is supposed to display message saying that there is a error as the product is not in the stock |it produces a message saying this product is not in stock  |
| 10 | Print All Products | Print Chosen | 4 products listed |it is supposed to print all products  |it print out all the product |
| 11 | Deliver Product | id = 112,<br/> amount = 8 | quantity = 8 |i do not have a deliver method  |it wont work since I do not have a method for this |
| 12 | Deliver Product<br/>(-ve amount) | id = 112,<br/>amount = -4 | Error Message |  |it wont work since I do bot have a method for this |
| 13 | Sell Product | id = 112,<br/> amount = 2 | quantity = 6 | its supposed to sell 2 of the product 112 |it does sell 2 of the product 112 |   
| 14 | Sell Product<br/>(> stock) | id = 112,<br/> amount = 10 | quantity = 0 | its supposed to sell 10 of the product 112 | it does sell 10 of the product 112|   
| 15 | Sell Product<br/>(-ve quantity) | id = 112,<br/> quantity = -2 | Error Message |it is supposed to come up with an error message because the number is negative  | it displays a error message letting you know that you can add negtive stock |   
| 16 | Search Product | name = "Samsung" | 1 Product Listed |i do not have a search method |it wont work since I do not have a method for this |
| 17 | Low Stock | amount = 2 | 3 Products Listed |i do not have a low stock method  |it wont work since I do not have a method for this |

*The student must provide a link to a text file recording (or recordings) of this testing from a terminal window*   

[Tests 1 to 7.txt]()   
[Tests 8 to 17.txt]()   

## Evaluation (10  Marks)
* No load from file 
* No save to file
* There is no price of the products 
* There is no description 
* There are no image of the products 
* there are also no reviews 
