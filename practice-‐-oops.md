1.Create a parent class Payment with a method pay().
Create three subclasses: CreditCardPayment, UPIPayment, and WalletPayment.
Override the pay() method in each subclass with a specific implementation.
Create a main method, instantiate each class, and call pay().
 
2.Create a interface Payment with a method pay().
Implement three  diff classes: CreditCardPayment, UPIPayment, and WalletPayment.
Override the pay() method in each subclass with a specific implementation.
Create a main method, instantiate each class, and call pay().
 
3.Observe the difference between 2 scenarios and think about scenarios

i9nterface -> exposing contract? ,what is the benefit by exposing contract? -> without knowing internal implementataion just we can use the feature , just by using abstraction(nothing but interface)? why we need abstraction loosely coupling?
need of abstract class?
need of parent to child inheritance?

 
4.Scenario:
You are building a calculator that can perform addition for different numbers of arguments (two or three numbers).
Task:
Create a Calculator class only.
Overload the add() method to accept:
Two integer parameters.
Three integer parameters.
Two double parameters.
Test the method with different inputs.
 
5.Try to think about scenario where u can use overloading and where u can use overriding? with practical example?
 
6.Are there any rules to be followed when u are overriding a methos that has throws exception
 
1. override follows parent and child relationship
2. static methods cant be override 
3.


7.Are return types must matched for overriding methods or can they have diff return types. if so what are the rules.
 
8.Explain the rules of access modifiers  in case of overrding a method?


19-03-2025 (hm)

Build a Upi system. where you have phonepay and googlepay UPi implementations.
 
Build a Bill payment system  to pay bill payaments  creditcard bill and electricity bill, and this payment system should use UPI system you have designed in previous step
 
Link these 2 systems, User should have the option to choose any upi he wants before payament.
 
Both Systems should be loosely coupled.
 
Goals: Implement the solution and understand the contract and use of abstraction.
 
U can build using java only no need of ui



interfaces and abstract classes



**************


design oatterns 

1. factory design patterns - dont give client to modify by creating objects .

Steps to Follow
Define a Vehicle Interface
This interface should declare a method like void manufacture().
Create Concrete Classes (Car, Bike, Truck)
Each class should implement the Vehicle interface and override manufacture().
Implement a Factory Class (VehicleFactoryImpl)
This class should have a method createVehicle(String type) that returns a new instance of the correct Vehicle type.
Instead of a static method, you will create an instance of VehicleFactoryImpl and call createVehicle() on it.
Write a Main Class (FactoryPatternDemo)
Instantiate VehicleFactoryImpl and use it to create different vehicles.
 


Implement a Factory Pattern to generate different ride objects based on user selection. Each ride type should have a method to calculate the estimated fare.
Requirements:
1️⃣ Define an interface (Ride) that declares a method calculateFare(distance).
2️⃣ Create concrete classes (EconomyRide, LuxuryRide, SharedRide) implementing the Ride interface.
3️⃣ Use a Factory Class (RideFactory) to return the appropriate ride object based on user input.
4️⃣ Demonstrate usage in a main method.
 