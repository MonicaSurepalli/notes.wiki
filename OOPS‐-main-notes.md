OOPS-MAIN NOTES


1)Encapsulation - bundle the data and methods to operate on that data within a single unit called class. wrapping the content of data into a single unit.
By using access modifiers to control and visibility 
it provides data hiding ,by keeping variables as private and provide public to methods getter and setter 
it provides modularity 

*data hiding  - prevent direct access by keeping variable as private and access those private variables using methods getter and setter, unintended modification of an obj state, ensuring data integrity.
*Modularity - make class self contained , easier to understand and maintain. maintain single responsibility.

Encapsulation in automation , that we bundle the ui element locators and  actions on those elements within classes like pageobjects. This makes our tests more maintaianable.if a ui element changes, we only update in one place , not in every test.



2)Inheritance 

(aggregator - If those two classes  can exist independently - lossly coupled
composition - if those two classes cannot exist independently. - tightly coupled.)
Has-relationship - one class contains a reference of another class. This relationship is achieved through composition and aggregator

1. composition - Two classes can exist dependently - tightly coupled  - In pageobject model ,every page class needs webdriver to a function 
2. aggregator - One class uses another class, but can work independently - loosly coupled -Useful for utilities like logging, waiting, reporting, etc.

In automation , uses  is-a relationship reuse the test setup (basetest) logic and driver management
uses has-a relationship build the page objects , and plugin helpers like logging,reporting.This keeps my framework reusability , modularity, easy to maintain.

****
The one class acquires the behaviour of another class. 
It promotes code resuablity
it improves modularity 

It established is-a relationship through inheritance. by using extends keyword to inherit from a classes. The subclasses can override the super class behvaiour and can add it own .
Allows you to extend the functionality of existing classes without modifying them directly (Open/Closed Principle).
In automation , uses  is-a relationship reuse the test setup (basetest) logic and driver management
GUI frameworks (e.g., Button and TextField inheriting from a Component class).
Animal kingdom classification (e.g., Dog and Cat inheriting from an Animal class).
Exception handling (e.g., specific exception types inheriting from a general Exception class).

Abstraction

What: Focusing on the essential qualities and behaviors of an object while hiding the complex implementation details. It provides a simplified view of an entity. Achieved through abstract classes and interfaces in Java.. 

Abstract class- We can use abstract class for common methods like click , wait etc. still it allow subclasses to define page-specific actions.
interface is based on contract or rule , without knowing the implementation , using the feature. It provides loosly coupling and security. In interface by default have abstract methods. 
in automation - webdriver interface 

Abstract class - 

Make class as abstract then it is abstract class , it contains abstract methods and concrete methods .Abstract class can have abstract method , then it forcefully to implement by child class.
In automation , common methods like wait, click etc in abstract class , those should be implement in page-specific child classes.

we cannot achieve 100% abstraction with abstract class moving to interface

Abstraction                                    	Encapsulation
Focuses on what an object does	Focuses on how data is protected
Hides implementation details	Hides internal data using access modifiers
Achieved via abstract classes and interfaces	Achieved via private fields + getters/setters


“Abstraction helps me hide internal logic and show only the required functions. I use abstract classes when I want to share common functionality (like base page methods) and still allow subclasses to define page-specific actions. I use interfaces to define contracts — for example, ensuring all test classes implement setup and teardown methods. This keeps my automation framework consistent, organized, and easy to maintain.”

polymorphism

Def - The ability of an object to take on many forms. It is achieved through method overloading and method oveririding.
Method overloading - Defining multiple methods in same class with same method name but diff parameters. Compiler will decide which method to be call  based on arguments  passed
Method overriding - A subclass providing a specific implementation for a method that is already defined in its superclass. The JVM determines which method to execute at runtime based on the actual object type (dynamic method dispatch).   

By using extends keyword 
Flexibility and Extensibility
Code Reusability
Loose Coupling: Reduces dependencies between classes by allowing them to interact through a common interface or superclass.
Improved Readability: Using the same method name for similar actions makes the code easier to understand.

Implementing different behaviors in subclasses for a common superclass method (e.g., a draw() method in different Shape subclasses).
Using interfaces to interact with different implementations in a uniform way.


 


// super class
class A
{
public void sum(){
sout("sum");
}
}

class B extends A{
public void sum(){
sout("addition");
}
}


class Main{
A a = new B;
psvm(Strings[] args){
  a.sum();

}

------------------------
interface A{
public void sum();
public static  int addition() {
	
}
}


class B implements A{
public void sum(){
sout("addition");
}
}

class C implements A(){
public void sum(){
sout("subtraction);
}
public static  int addition() {
	
}
}

class Main{
psvm([] args){

A a   = new B;
a.sum();
a.addition();
}

































