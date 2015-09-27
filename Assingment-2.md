   What is Modifier?

**  Modifiers**

Modifiers are keywords that are added to change meaning of a definition. In Java, modifiers are catagorized into two types,

  1.Access control modifier
  2.Non Access Modifier

Java language has four access modifier to control access levels for classes, variable methods and constructor.

Default : Default has scope only inside the same package.

Public :  Public scope is visible everywhere.

Protected:Protected has scope within the package and all sub classes.

Private : Private has scope only within the classes.


 **Non-access Modifier**

Non-access modifiers do not change the accessibility of variables and methods, but they do provide them special properties. Non-access modifiers are of 5 types,

 1.Final
 2.Static
 3.Transient
 4.Synchronized
 5.Volatile

**Final**

 Final modifier is used to declare a field as final i.e.
 it prevents its content from being modified. Final field must be initialized when it is declared.

**Static Modifier**

Static Modifiers are used to create class variable and class methods which can be accessed without instance of a class. Lets study how it works with variables and member functions.

**Transient modifier**

When an instance variable is declared as transient, then its value doesn't persist when an object is serialized

**Synchronized modifier**

When a method is synchronized it can be accessed by only one thread at a time. We will discuss it in detail in Thread.

**Volatile modifier**

Volatile modifier tells the compiler that the volatile variable can be changed unexpectedly by other parts of your program. Volatile variables are used in case of multithreading program.


**What is Constructor?

Constructor in java is a special type of method that is used to initialize the object.

Java constructor is invoked at the time of object creation. It constructs the values i.e. 
provides data for the object that is why it is known as constructor.

**Rules for creating java constructor**

There are basically two rules defined for the constructor.

Constructor name must be same as its class name
Constructor must have no explicit return type
Types of java constructors

**There are two types of constructors:**

 1.Default constructor (no-arg constructor)

 2.Parameterized constructor





