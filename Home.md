# Welcome to the SudokuKiller wiki!
### 1. Introduction:
User will be able to get the solution of a sudoku puzzle if image is provided. 
After processing the image, the app searches for the four corners of the grid and crop the grid from the image. This was done by image processing techniques rather than machine learning so it may not be entirely accurate every time.

[Board selection](https://drive.google.com/file/d/1YqEGu2L_J3yeYZszDa253u3912LBTHmq/view?usp=sharing)

Next it estimates the grid and square locations based solely on the shape of Sudoku grids. After getting the board it will divide the whole board according the grid.

[With Grid](https://drive.google.com/file/d/13oI0Jw9sv5eDiYZiJFIPZZ4fcndujx32/view?usp=sharing)

Next it will send the each box in a grid to the trained neural network model to identify digits. The trained model was collected.
Now we have the initial sudoku board and it’s just a straightforward puzzle now.The final solution of a sudoku board looks like this.

[Solution](https://drive.google.com/file/d/17_BR6eOBLe88f1B0Gx8kqONKPHBNjR58/view?usp=sharing)


### 2.Technical Requirement :
* Python 3
* Numpy
* Matplotlib
* Opencv
* Tensorflow

### 3. UML (Unified Modeling Language):
[Activity Diagram](https://drive.google.com/open?id=1mbAAnX8WPIXuq979MkAr1DugENPZIecv)
[Object Diagram](https://drive.google.com/open?id=1IOqJka6hQtrR_TdgzHpy83QYwnbtb7a8)
[ Class Diagram](https://drive.google.com/open?id=1EohPTNQJ-_q-ClYZikDJCJp0P34c9QRg)

### 4. Metrics -
* [SonarCube1](https://drive.google.com/open?id=1d3IN8X5h7nF3eQ3njQYJGTZDFW0z038P)
  [SonarCube2](https://drive.google.com/open?id=1MCg7m3fxnX9sk5z_a8gCvoIio8RMcbcV)  
  [SonarCube3](https://drive.google.com/open?id=1TRUEwrdcvvu24kGZXTCJe19W0hckWEXs)
* [Pylint](https://drive.google.com/open?id=14EMJ8ZEKvFB7aqA7v28lPCj0Tve9tmVl)

### 5. Clean Code Development :
(a) Coding Fundamental : 
A proper naming conventions has to use insetad of bad code like an example :
strUsername1 = “Code”;  thats a bad syntax
Instead Use
string_Username = “Code”; 

[example1](https://drive.google.com/open?id=1TJ6I4wvs5BEt-m39DQahjdm35GGccZft)

* Class Names — Classes and objects should have noun or noun phrase names like Customer, WikiPage, Account, and AddressParser. Avoid words like Manager, Processor, Data, or Info in the name of a class. A class name should not be a verb.

* Method Names —Methods should have verb or verb phrase names like postPayment, deletePage, or save. Accessors, mutators, and predicates should be named for their value and prefixed with get, set. (above picture)

[example2](https://drive.google.com/open?id=1Staka7Y5aQrCKfYp8eGhGTiniWVBXhro)

* Code should explain everything. Modern programming languages are english like through which we can easily explain our point. Correct naming can prevent comments.  However there are also documentation comments and clarification comments. 

[example3](https://drive.google.com/open?id=1I4kPM8qfa9eE5bddIMjzhuBEluhQgFj5)	

Clarification comments are intended for anyone (including your future self) who may need to maintain, refactor, or extend your code. Documentation comments are intended for anyone who is likely to consume your source code, but not likely to read through it.

* Verbs to be used for function names and a function shouldn’t do more than one task.

[example4](https://drive.google.com/open?id=1i2SfrlCP6A6nvr80UVVqmcEtjMYHFoVi)

(b) Folder Structure : Always create folder according to the file name and if we have more than one file create separate folder for like neural_net here.

[folder](https://drive.google.com/open?id=1rf-FKC2q0kGrFzTdPjKlV1A_mhoZLhPq)

### 6. Build Management:
PyBuilder is a software build tool written in 100% pure Python, mainly targeting Python applications. PyBuilder is based on the concept of dependency based programming, but it also comes with a powerful plugin mechanism, allowing the construction of build life cycles similar to those known from other famous (Java) build tools. 

To build a project using this first one have to create a build file.

[Screenshot1](https://drive.google.com/open?id=1o3C6N8o4T2XDutrOrXL7Ak-W79QV3eY_)

Now it’s time to tell PyBuilder to
* execute the tests on each build
* break the build (i.e. produce a failure) when a test fails.

[Screenshot2](https://drive.google.com/open?id=1thjq2-tlyjo-XdS68GgVfD0AkEEEbv3Q)

After a successful build one can easily find the republished code inside the target folder.

[Screenshot3](https://drive.google.com/open?id=1o-_lS-uoziCoYQv4dgVwSHHk-zThF087)

### 7. Continuous Delivery:
Travis CI is a hosted, distributed continuous integration service used to build and test software projects hosted at GitHub. It will build your app and run your tests each time you make a push to the repository.

[screenshot1](https://drive.google.com/open?id=1o3C6N8o4T2XDutrOrXL7Ak-W79QV3eY_)

For that all you need to do is write a ‘.travis.yml’ file on the root path of your project. This file 

[screenshot2](https://drive.google.com/open?id=1jmmnMxHvUxfPfM0cE-mL0dkGu_nxSpIp)

will contain all the configurations Travis needs to build and run the tests written in your project.

[screenshot3](https://drive.google.com/open?id=1PoBbcAAxQvPKYdA9pr2kH8rqSIGkuir7)

### 8. DSL:
Domain Specific Language are language created to support a particular set of tasks, as they are performed in a specific domain. We could be familiar with the typical programming languages. They are tools good enough to create all sort of programming.
As I don’t have anything in my project which contributes to this section so as an example I have created a simple dsl example (i.e. html page) which uses the canvas element to move element inside the canvas.

[DSL](https://drive.google.com/open?id=1NVI7s1fDYqeo7mTpeNFK5O7TFlAF0LPB)

### 9. Functional Programming :
The main logic of my program is written on class solve_sudoku.py . Functional programming mentioned in Operational Methods in below image.

[FP](https://drive.google.com/open?id=1Fd3MkQzwiN3oNMiJx3-NSmaH6489t4nc)

### [Full Doc](https://drive.google.com/open?id=1hvyNk5atHlo0C7DVCq5yuB87hv1y-0DX)

### Video Demonstration of the project:
[https://drive.google.com/open?id=1q_Rhgevu5Utk3jGz57PhteHzDpHZLDjW](https://drive.google.com/open?id=1q_Rhgevu5Utk3jGz57PhteHzDpHZLDjW)
