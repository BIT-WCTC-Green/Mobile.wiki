
# Introduction
## Similarities:
- All Objects are References.
- Garbage Collection
- Both C# and Java are Type-Safe Languages (unless casting is misused)
- Both C# and Java are Strongly Typed Languages
- Both C# and Java are _Pure_ Object-Oriented Languages
- Single Inheritance

## Differences
- Java will run on _Any_ operating system
- C# and Java's ability to exchange information
- C# is a more complex language than Java
- C# supports operator and conversion overloading
- Java lacks support for properties
- C# interfaces cannot declare fields

## Keyword Comparison
Most C# and Java keywords with different names are so similar in functionality and meaning that they may be called _equivalent_. This is a very long list of keywords. This next section will provide some notes and examples between Java and C# code samples. 
### Functionality:
Create scope to avoid name collisions, group classes, and so on.
### Java Keyword
package
```Java
//package must be first keyword in class file
package MySpace;
public class MyClass;
{
}
```
### C# Keyword
Namespace
```C#
namespace MySpace
{
}

```
### Functionality:
Operator that references the closest base class when used inside a method or accesser. Used to call a super's constructor or other method.
### Java Keyword
super
```Java
Public MyClass(String s)
{
super(s);
}
public MyClass()
{
super();
}
```
### C# Keyword
Base
```c#
public MyClass(string s) : base(s)
{
}
public MyClass() : base()
{
}
```
### Functionality:
Boolean binary operator that accepts a 1-value of an expression and an r-value of the fully qualified name of a type. Returns true if 1-value is castable to r-value.
### Java Keyword
instanceof
```java
MyClass myClass = new MyClass();
if (myClass instanceof MyClass)
{
//executed
}
```
C# equivalent
```C#
MyClass myClass= new MyClass();
if (myClass.GetType() == typeof(MyClass) )
{
//executed
}
```
### C# Keyword
is
```C#
MyClass myClass = new MyClass();
if (myClass is MyClass)
{
//executed
}
```
### Functionality:
Identifier modifier allowing only read access on an identifier variable after creation and initialization. An attempt to modify a variable afterwards will generate a compile time error. 
### Java Keyword
const
```java
//legal initialization
const int conistInt = 5;
//illegal attempt to 
//side-effect variable
constInt = 6;
```
C# equivalent
```C#
//legal initialization
public const int conistInt = 5;
//also viable
private const int privateConistInt = 5;
//illegal attempt to 
//side-effect variable
constInt = 6;
```
### C# Keyword
readonly
```C#
//with readonly the assignment to the field can happen both on declaration 
//(first piece of code) and only once within any constructor 
//in the same class level as readonly

//first part of example

//legal initalization
readonly int constInt = 5;
//illegal attempt to 
//side-effect variable
constInt = 6;

//second part of example

class Age
{
    readonly int year;
    Age(int year)
    {
        this.year = year;
    }
    void ChangeYear()
    {
        //year = 1967; // Compile error if uncommented.
    }
}
//code used from: https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/readonly#readonly-field-example 
```
### Functionality:
Used as a class modifier, meaning that the class cannot be subclassed. In Java, a method can also be declared final, which means that a subclass cannot override the behavior.
### Java Keyword
final
```Java
//legal definition
public final class A
{
}
//illegal attempt to 
//subclass -A is
//sealed
public class B extends A
```
### C# Keyword
sealed
```C#
//legal definition
public sealed class A
{
}
//illegal attempt to 
//subclass - A is
//sealed
public class B: A
{
}
```
## Reserved Words
This is the list of reserved C# words. Keywords are unique to the compiler and cannot be used as identifiers. 

* abstract, as
* base, bool, break, byte
* case, catch, char, checked, class, const, continue
* decimal, default, delegate, do, double
* else, enum, event, explicit, extern
* false, finally, fixed, float, for, foreach
* goto
* if, implicit, in, int, interface, internal, is
* lock, long
* namespace, new, null
* object, operator, out, override
* params, private, protected, public
* readonly, ref, return
* sbyte, sealed, short, sizeof, stackalloc, static, string, struct, switch
* this, throw, true, try, typeof
* uint, ulong, unchecked, unsafe, ushort, using, using static
* virtual, void, volatile
* while

# Access Modifiers
Access modifiers are keywords in object-oriented languages that set the accessibility of classes, methods, and other members. Both C# and  Java share the same keywords, except for internal, which is by default in Java when the access modifier is omitted.
* Public - There are no restrictions on accessing public members.
* Private - Access is limited to within the class definition. This is the default access modifier type if none is formally specified.
* Protected - Access is limited to within the class definition and any class that inherits from the class
* Internal - Access is limited exclusively to classes defined within the current project assembly. 
* Private-protected - Access is limited to the containing class or types derived from the containing class within the current assembly.

# Main Method
 
## Java
```java
public class Main {
   public static void main(String[] args) {
       Thing it = new Widget();
       it.doIt();
   }
}
```
## C#
```C#
class MainClass    
{ 
	public static void Main(string[] args)   
	{        
		Thing it = new Widget();        
		it.DoIt();   
	}
}
```
# Data Types and Values
**Booleans** are true or false
 
**Characters** are single 16 bit unicode characters

**Short** can hold a number in the range of -32,768 to 32,767 

**Integers** can hold a number in the range of -2,147,483,648 to 2,147,483,647
 
A **Long** can hold a number in the range of -9,223,372,036,854,775,807 to 9,223,372,036,854,775,807
 
A **Decimal** has a maximum value of 79,228,162,514,264,337,593,543,950,335
* If you need something bigger look up **BigInteger**
 
A **float** is a 32 bit number with a maximum value of 3.402823E+38 with 7 decimals of precision

A **double** is a 32 bit number with a maximum value of 1.797693134E+308 with 15 decimals of precision

## **String**

 - A **string** is a collection of char objects
 - String is NOT a primitive data type
 - Strings are immutable
	 - Modifying a string will result in a new String object
 - C# allows for string comparison with the == operator
	
### **C#** 
```c#
string str1 = "apple";
string str2 = "app";
str2 += "le";

Console.WriteLine(String.ReferenceEquals(str1, str2));
Console.WriteLine(str1 == str2);
Console.WriteLine(str1.Equals(str2));
```
Output
```
false
true
true
```
### **Java**
```Java
String str1 = "apple";  
String str2 = "app";  
str2 += "le";  
  
System.out.println(str1 == str2);  
System.out.println(str1.equals(str2));
```
Output
```
false
true
```
## string interpolation vs concatenation
### concatenation (with variable)
```
string dog = "Ralph";
string str = "The dog is named " + dog;
Console.WriteLine(str);
```
output
```
The dog is named Ralph
```

### interpolation (with variable)
```
 string dog = "Herman";
 string str = $"The dog is named {dog}";
 Console.WriteLine(str);
```
output
```
The dog is named Herman
```
concatenation and interpolation will produce the same output, but interpolation is a more efficient way.

### Useful String Methods
String.Substring() retrieves a substring from the instance of String.
An integer can be passed as a parameter to indicated the zero-based starting position of the new string.
```
 string dog = "Herman";
 Console.WriteLine(dog.Substring(3));
```
String.Split() returns a string array that contains the substrings in this instance that are delimited by elements of a specified string or Unicode character array.
```
 string dog = "Herman is cool";
 Console.WriteLine(dog.Split(' '));
```




### **string vs. System.String
In C#, the string keyword is an alias for String. Therefore, String and string are equivalent, and you can use whichever naming convention you prefer. The String class provides many methods for safely creating, manipulating, and comparing strings. In addition, the C# language overloads some operators to simplify common string operations.

# Object Creation

## Java
```java
Thing it = new Thing(1);
it.setValue(2);
System.out.println(it.getValue());
```

## C#
```C#
Thing it = new Thing(1);
it.Value = 2;
Console.WriteLine(it.Value);

//This prints the same value as the above example
Thing it2 = new Thing{ Value = 2 };
Console.WriteLine(it2.Value);
```

# Getters and Setters
## Java
```java
public class Thing{
    private String thingName;
}
public String GetThingName(){
    return this.thingName;
}
public String SetThingName(String thingName){
    this.thingName = thingName;
}
```

## C#
```C#
//Auto-Property
public class Thing{
    public string thingName { get; set; }
}
//Computed Property With Backing Field
public class Thing2{
    private string _storedName;
    public string thingName{
        get => _storedName;                   //Retrieve stored value
        set => _storedName = value.ToUpper(); //Perform operation before storing value
    }
}
```

# Capitalization Rules for Identifiers
## PascalCasing
* Used for all identifiers except parameter names, capitalizes the first character of each word (including acronyms over two letters in length)
* A special case is made for two-letter acronyms in which both letters are capitalized, as shown in the following identifier: example: IOStream
## camelCasing
Used only for parameter names

# Names of Methods
Names that are verbs or verb phrases
## Names of Properties
* Name properties using a noun, noun phrase, or adjective
* Name collection properties with a plural phrase describing the items in the collection instead of using a singular phrase followed by "List" or "Collection.”
* Name Boolean properties with an affirmative phrase
* CONSIDER giving a property the same name as its type

## Naming Parameters
* Use camelCasing in parameter names
* Use descriptive parameter names
* CONSIDER using names based on a parameter’s meaning rather than the parameter’s type

## The ?
int? means, it is a "boxed" integer value. That means. a int? is nullable! This is similar to the Integer wrapper class in Java
# C#:

```C#
int i1=1; //ok
int i2=null; //not ok
int? i3=1; //ok
int? i4=null; 
```

# Java:

```Java
Integer i5 = 1;
Integer i6 = null;
```

# Lists

C# recommemds generic Lists, as oppose to an ArrayList in Java. In C#, Lists come with different functions, notably to get the size of the list.Lists and ArrayLists are an important part of Object Orientated Programming, they are used to store Objects.

## Java:

```Java
import java.util.List;
import java.util.ArrayList;
if (i>=0 && i<movies.size()) {}
```

## C#:

###List<T> Class
```C#
Namespace: System.Collections.Generic

Type Parameters: T 
   This is the type of elements in the list.

Constructors:
   List<T>() - Initializes a new instance of List<T> that is empty with a default capacity
   List<T>(IEnumerable<T>) - Initializes a new instance of List<T> that contains copied elements from IEnumerable<T>
  List<T>(Int32) - Initializes a new instance of List<T> that is empty with a capacity of Int32

Instantiating Example:
   List<Dinosaur> dinosaurs = new List<Dinosaur>();

Properties:
   Capacity - Gets or sets the total number of elements that the List<T> can hold
   Count - Gets the number of elements in the List<T>
   Item[Int32] - Gets or sets the element at the index of Int32

Methods: (Some of the most commonly used methods for List<T> not a comprehensive list)
   Add(T) - Adds an object(T) to the END of the List<T>
   Clear() - Removes all elements from the List<T>
   Contains(T) - Determines whether an element(T) is in the List<T>
                    Returns a Boolean - true if item is found, otherwise false
   IndexOf(T) - Searches for the first instance of Object T
                   Returns an Int - the index of the first instance of Object T
   Insert(Int32, T) - Inserts an element(T) into the List<T> at the specified index(Int32)
   Remove(T) - Removes the first instance of a Object T from the List<T>
   RemoveAt(Int32) - Removes the element at the specified index(Int32) from the List<T>
```
# Lambda  Expressions
* An Anonymous function (function literal, lambda abstraction, or Lambda Expression) is a function definition that is not bound to an identifier. 
* Often arguments being passed to higher-order functions, or used for constructing the result of a higher-order function that needs to return a function.
* Can be used to run queries inside of your code, either with or without using a database. To do so you will need to import System.Linq.
* Using these queries can replace lines of code that would otherwise be an if/if else/else block.

```C# 
// T1 is the type of x
// T2 is the return type of the function, or y
Func<T1, T2> foo = y => x * x;
//When [ x = 3 ]
Func<int, ?> foo = y => 3 * 3;
//Evaluate to the right of [ => ] to calculate the value of y
Func<int, ?> foo = 9;
//The expression results in 9, which call be called an int
Func<int, int> foo = 9 => 3 * 3;

// The above example can be used with other types as well
Func<T1, T2> too = y => x.ToShortDateString();
//When [ x = DateTime.Now ]
Func<DateTime, ?> too = y => (DateTime.Now).ToShortDateString();
//Evaluate to the right of [ => ] to calculate the value of y
Func<DateTime, ?> too = "1/27/2020";
//The ToShortDateString method on a DateTime object returns a readable string
Func<DateTime, string> too = "1/27/2020" => (DateTime.Now).ToShortDateString();

//lambda query for finding an element using a Color enum
// Statement Bodied version
private List<Object> objects;
public IEnumerable<Object> GetAllObjectsByColor(Color c)
        {
            return objects.Where(o => o.Color == c);
        }

// Expression Bodied version
private List<Object> objects;
public IEnumerable<Object> GetAllObjectsByColor(Color c) => objects.Where(o => o.Color == c);

```

# Importing Libraries
## Java:
```Java
import java.util.*
```
## C#:
```C#
using System
```
# Gathering User Input
## Java:
```Java
import java.util.Scanner;

Scanner in = new Scanner (System.in);

s = in.nextLine(); //used to read Strings
```
To read numeric data types use in.next___() and fill in blank with numerical data type. 
## C#:
```C#
Console.ReadLine(); //returns a string containing the next line of characters. May be converted to numeric data types using Convert class or TryParse
```

All the code will be written in static void main.  All the different data types were provided in the review.  The video included all of the following in the tutorial;
User input,Data Types, Math, Casting, If, Switch, Ternary Operator, While, Do While, For Loops, Foreach, Strings, Formatting Strings, StringBuilder, Arrays, Lists, Exception Handling, Converting to Data Types, Classes, Objects, Getters, Setters, Constructors, Static, Overloading Methods, Object Initializer, Inheritance, Calling Superclass Methods, Overriding Class Methods, Abstract Classes, Interfaces, Generics, Enums, Structs, Anonymous Methods, Lambda Expressions, and File I/O.
It is an excellent resource to refer to when I can’t remember the programming.  

# Overriding :
## Java
```Java
 class Burger
{
  public string[] toppings;
  public string bunType;
}

 class Whopper extends Burger
{
...
}
```
## C#
```C#
 class Burger
{
  public string[] toppings;
  public string bunType;
}

 class Whopper : Burger
{
...
}
```
# Looping :
## Java
*Note: 'while' loops function as they do in Java as demonstrated in C# as in the C# example
```Java
//For each in java over a string
String randStr = "A random String";
for(char c : randStr.toCharArray()) {
    System.out.print(c);
}
```
### Output:
A random String

## C#
```C#
 int i = 0;
 
            while (i < 10)
            {
                // If i = 7 then skip the rest of the code and start with i = 8
                if (i == 7)
                {
                    i++;
                    continue; 
                }
 
                // Jump completely out of the loop if i = 9
                if (i == 9)
                {
                    break;
                }
 
                // You can't convert an int into a bool : Print out only odds
                if ((i % 2) > 0)
                {
                    Console.WriteLine(i);
                }
                i++;
            }
 
            // The do while loop will go through the loop at least once
            string guess;
            do
            {
                Console.WriteLine("Guess a Number ");
                guess = Console.ReadLine();
            } while (! guess.Equals("15")); // How to check String equality
 
            // Puts all changes to the iterator in one place
            for(int j = 0; j < 10; j++)
            {
                if ((j % 2) > 0)
                {
                    Console.WriteLine(j);
                }
            }
 
            // foreach cycles through every item in an array or collection
            string randStr = "Here are some random characters";
 
            foreach( char c in randStr)
            {
                Console.WriteLine(c);
            }
```


The C# video was very informative and a good refresher. I feel like I learned more in an hour and half then I did in all of Intro to Programming.// Change the values of these variables to test the results.

# if statement
```
bool Condition1 = true;
bool Condition2 = true;
bool Condition3 = true;
bool Condition4 = true;

if (Condition1)
{
    // Condition1 is true.
}
else if (Condition2)
{
    // Condition1 is false and Condition2 is true.
}
else if (Condition3)
{
    if (Condition4)
    {
        // Condition1 and Condition2 are false. Condition3 and Condition4 are true.
    }
    else
    {
        // Condition1, Condition2, and Condition4 are false. Condition3 is true.
    }
}
else
{
    // Condition1, Condition2, and Condition3 are false.
}
```

# Signed and Unsigned Primitive Types
* Signed data types can hold both positive and negative values.
* Unsigned data types can hold large positive values but cannot hold negative values.

# Overloaded Operators
> You can redefine or overload most of the built-in operators available in C#. Thus a programmer can use operators with user-defined types as well. Overloaded operators are functions with special names the keyword operator followed by the symbol for the operator being defined. similar to any other function, an overloaded operator has a return type and a parameter list. -- https://www.tutorialspoint.com/csharp/csharp_operator_overloading.htm


# ODBC
## Java
Java database connectivity relies on Open database connectivity.  The JDBC-ODBC has been removed in Java 8. 

## C#
```C#
using System.Data.Odbc;
OdbcDataReader DbReader = DbCommand.ExecuteReader();
do 
{
       //proess result
}
while (DbReader.NextResult());
```


# How to get a Library
## JAVA
```Java
import java.util.*
import java.io.*
```
## C#
```C#
using System;
using System.IO;
using System.Reflection;
```

# What is a Friend?
Friend is valid class in C++, the equivalent for c# would be an internal class. The friend class couples your new friend class to another class. The internal access specifier hides its member variables and methods from other classes and objects, that is resides in other namespace. 

# What are different allowable values in the Main Method?
In C# you do not need arguments, vs in Java you are required to have arguments or the program will not compile.

In Java the main function must be included within a class, and then called manually by the runtime.

## C#
```C
static void Main();
static void Main(string[] args);
static int Main();
static int Main(string[] args);
```

## Java
```Java
public static void main(String[] args)
public static void main(String... args)
public static void main(String args[])
```

```Java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, world!");
    }
}
```
## C#
* GOTO is a valid keyword in C#
* C# does not use the implements or extends keywords but instead a colon follows the class name followed by an optional inherited class (limit 1) and implemented interfaces (no limit).
* Interfaces will start with a Cap 'I' to avoid confusion with an inherited parent class.

## Input/output
Example illustrating how to copy text one line at a time from one file to another, using both languages.

## Java

```Java
import java.nio.file.*;

class FileIOTest {
    public static void main(String[] args) throws Exception {
        
        var in = Paths.get("input.txt");
        var out = Paths.get("output.txt");
        
        var lines = Files.readAllLines(in);
        Files.write(out, lines);

    }
}
```

## C#
```C#
using System.IO;

class FileIOTest
{
    public static void Main(string[] args)
    {
        var lines = File.ReadLines("input.txt");
        File.WriteAllLines("output.txt", lines);
    }
}
```

## Keyword - Throws

# Java
You either need to handle an exception or mark the method, using the throws keyword, as one that may throw it.

If you wanted to handle it and then re-throw you can do the following:

```Java
try
{
  // throws an exception
}
catch(NullPointerException e)
{
  // handles the exception
  throw;
}
```

# C#
It does not have the throws keyword or an equivalent one, as in Java. If you don't handle the exception, it would keep getting passed off, until it is either caught or if it's not caught it will terminate the program.

# Integration of library-defined types
C# allows library-defined types to be integrated with existing types and operators by using custom implicit/explicit conversions and operator overloading as illustrated by the following example:

## Java
```Java
var bigNumber =
    new BigInteger("123456789012345678901234567890");

var answer = bigNumber.multiply(new BigInteger("42"));
var square = bigNumber.multiply(bigNumber);
var sum = bigNumber.add(bigNumber);
```

## C#
```C#
var bigNumber =
    BigInteger.Parse("123456789012345678901234567890");

var answer = bigNumber*42;
var square = bigNumber*bigNumber;
var sum = bigNumber + bigNumber;
```

# Interoperability with dynamic languages
This example illustrates how Java and C# can be used to create and invoke an instance of class that is implemented in another programming language. The "Deepthought" class is implemented using the Ruby programming language and represents a simple calculator that will multiply two input values (a and b) when the Calculate method is invoked.

## Java
```Java
// initialize the engine

var factory = new ScriptEngineManager();
var invocable = (Invocable) factory.getEngineByName("jruby");

var fr = new FileReader("Deepthought.rb");
engine.eval(fr);

// create a new instance of "Deepthought" calculator
var calcClass = engine.eval("Deepthought");
var calc = invocable.invokeMethod(calcClass, "new");

// set calculator input values
invocable.invokeMethod(calc, "a=", 6);
invocable.invokeMethod(calc, "b=", 7);

// calculate the result
var answer = invocable.invokeMethod(calc, "Calculate");
```

## C#
```C#
// initialize the engine

var runtime = ScriptRuntime.CreateFromConfiguration();
dynamic globals = runtime.Globals;

runtime.ExecuteFile("Deepthought.rb");

// create a new instance of "Deepthought" calculator
var calc = globals.Deepthought.@new();

// set calculator input values
calc.a = 6;
calc.b = 7;

// calculate the result
var answer = calc.Calculate();
```

# Overriding Equals and Hash Code
When creating classes, it might be beneficial to define how an object would equal another object, since the default behavior for equals might not give the desired result. When overriding any method, the signature should be the same as the original method. Java has a utility class called Objects that contains null-safe methods for operating on objects.

When overriding the equals method, it is required to override the hash code method as well, so that the objects can be compared appropriately at runtime. Other aspects of Java and C#, such as List, use the hash code to compare for equality.

## Java
```Java

// import the Objects class

import java.util.Objects;

public class Movie {
    private String name;
    private Rating rating;
    private Genre genre;

    ...

	// Note that the signature matches the equals method of the super  class Object.
    @Override
    public boolean equals(Object o) {
		// does this equal itself?
        if (this == o) return true;
		// is this an instance of this Class?
        if (!(o instanceof Movie)) return false;
		// cast the Object o to a Movie object.
        Movie movie = (Movie) o;
		// using the Objects.equals method, compare the fields for each object for equality.
        return Objects.equals(getName(), movie.getName()) &&
               Objects.equals(getRating(), movie.getRating()) &&
               Objects.equals(getGenre(), movie.getGenre());
    }

	// Note that the signature matches the hashCode method of the super class Object.
    @Override
    public int hashCode() {
		// using the Objects.hash method, pass in the fields that are commpared in the equals method to get a hash for all of those fields.
        return Objects.hash(getName(), getRating(), getGenre());
    }
}
```

## C#
```C#
using System;
namespace Movie
{
    public class Movie
    {
        public String Name { get; set; }
        public Rating Rating { get; set; }
        public Genre Genre { get; set; }

	// using the override modifier, not annotations. Otherwise, the signature is the same as the Base class' Equals method
    public override bool Equals(Object obj)
        {
			// does this equal itself?
            if (this == obj) return true;
			// is this an instance of this Class?
            if (!(obj is Movie)) return false;
			// cast the Object obj to a Movie object.
            Movie movie = (Movie)obj;
			// compare each field for equality
            return Name == movie.Name &&
                   Rating == movie.Rating &&
                   Genre == movie.Genre;
        }

	// using the override modifier, not annotations. Otherwise, the signature is the same as the Base class' GetHashCode method
	// Without a utility class, calculate the hash using a prime number, such as 397, while get the hash code for each field.
    public override int GetHashCode()
        {
            int result = (Name != null ? Name.GetHashCode() : 0);
            result = (result * 397) ^ Rating.GetHashCode();
            result = (result * 397) ^ Genre.GetHashCode();
            return result;
        }
}

# Switch Case
The switch case syntax for both Java and C# is the same:
switch (caseSwitch)
      {
          case 1:
              (statement)
              break;
          case 2:
              (statement)
              break;
          default:
              (statement)
              break;
      }
```
# Ternary Operator
Conditional Operator that acts as a shorthand If-Else statement. This is done using the question mark after the condition, and the colon key as the else operator.
The syntax for both C# and Java is the same.
```C#
//condition       if true       if false
ifConditionTrue ? doThisThing : doThatThing
```

# LINQ (Language Integrated Queries)
Linq Statements, like lambda expressions, fundamentally change the way code is written in C# and make it much easier to access collection information.
## C#
```C#
class IntroToLINQ
{        
    static void Main()
    {
        // The Three Parts of a LINQ Query:
        // 1. Data source.
        int[] numbers = new int[7] { 0, 1, 2, 3, 4, 5, 6 };

        // 2. Query creation.
        // numQuery is an IEnumerable<int>
        var numQuery =
            from num in numbers
            where (num % 2) == 0
            select num;

        //The same query can be written using lambda expressions
        numQuery = numbers.Where(n => n % 2 == 0);

        // 3. Query execution.
        foreach (int num in numQuery)
        {
            Console.Write("{0,1} ", num);
        }
    }
}
```
# Using Enums
Using Enumeration types in both C# and Java are pretty similar, the difference between them simply lies in the syntax. The example below will show the differences.
## Java
```Java
public class MyClass { 
  enum Day{
    SUNDAY,
    MONDAY,
    TUESDAY,
    WEDNESDAY
    // etcetera
  }

  public static void main(String[] args) { 
    Day today = Day.WEDNESDAY; 
    System.out.println(today); 
  } 
}
```

## C#
```C#
public class MyClass
{
    enum Day { Sunday, Monday, Tuesday, Wednesday, Thursday, Friday, Saturday };
    public static void Main(string[] args)
    {
        Day today = Day.Wednesday;
        Console.WriteLine(today);
    }
}
```
In java you cannot cast an int value to an enum. This means it is harder to accept user input when giving an enum value to a object. In C#, you can cast an int value to an enum. this allows for the usage of enums to populate data fields that can be used in conjunction with user input.
```
public class myClassEnum
{
 enum Day { Sunday = 1, Monday = 2, Tuesday = 3, Wednesday = 4, Thursday = 5, Friday = 6, Saturday = 7 };
        public static void Main(string[] args)
        {
            int dayPick;
            Console.WriteLine("pick a day to give a happy day on!\n" + "1)Sunday 2)Monday 3)Tuesday 4)Wednesday");
                    dayPick = Convert.ToInt32(Console.ReadLine());
            Console.WriteLine("Have a Great " + ((Day)Enum.ToObject(typeof(Day), dayPick)));
        }
}
```

# Arrays
You can store multiple variables of the same type in an array data structure. You declare an array by specifying the type of its elements.
## Java
The following example creates single-dimensional and multidimensional arrays:
```Java
// Single Dimensional
String[] cars = {"Volvo", "BMW", "Ford", "Mazda"};

// Multidimensional
int[][] myNumbers = { {1, 2, 3, 4}, {5, 6, 7} };
```
## C#
The following example creates single-dimensional, multidimensional, and jagged arrays:
```C#
class TestArraysClass
{
    static void Main()
    {
        // Declare a single-dimensional array. 
        int[] array1 = new int[5];

        // Declare and set array element values.
        int[] array2 = new int[] { 1, 3, 5, 7, 9 };

        // Alternative syntax.
        int[] array3 = { 1, 2, 3, 4, 5, 6 };

        // Declare a two dimensional array.
        int[,] multiDimensionalArray1 = new int[2, 3];

        // Declare and set array element values.
        int[,] multiDimensionalArray2 = { { 1, 2, 3 }, { 4, 5, 6 } };

        // Declare a jagged array.
        int[][] jaggedArray = new int[6][];

        // Set the values of the first array in the jagged array structure.
        jaggedArray[0] = new int[4] { 1, 2, 3, 4 };
    }
}
```

# Indexers
***

* Indexers enable objects to be indexed in a similar manner to arrays.
* A `get` accessor returns a value. A `set` accessor assigns a value.
* The `this` keyword is used to define the indexer.
* The `value` keyword is used to define the value being assigned by the `set` indexer.
* Indexers do not have to be indexed by an integer value; it is up to you how to define the specific look-up mechanism.
* Indexers can be overloaded.
* Indexers can have more than one formal parameter, for example, when accessing a two-dimensional array.

## C#
```C#
using System;

class SampleCollection<T>
{
   // Declare an array to store the data elements.
   private T[] arr = new T[100];

   // Define the indexer to allow client code to use [] notation.
   public T this[int i]
   {
      get { return arr[i]; }
      set { arr[i] = value; }
   }
}

class Program
{
   static void Main()
   {
      var stringCollection = new SampleCollection<string>();
      stringCollection[0] = "Hello, World";
      Console.WriteLine(stringCollection[0]);
   }
}
// The example displays the following output:
//       Hello, World.
```
#Using Foreach With Arrays

* Foreach statement provides a simple, clean way to iterate through the elements of an array.
* For single-dimensional arrays, the foreach statement processes elements in increasing index order, starting with index 0 and ending with index Length - 1:

C#
int[] numbers = { 4, 5, 6, 1, 2, 3, -2, -1, 0 };
foreach (int i in numbers)
{
    System.Console.Write("{0} ", i);
}
// Output: 4 5 6 1 2 3 -2 -1 0

* For Mutli-Dimensional array
* Elements are traversed such that the indices of the rightmost dimension are increased first, then the next left dimension, and so on to the left:

C#
int[,] numbers2D = new int[3, 2] { { 9, 99 }, { 3, 33 }, { 5, 55 } };
// Or use the short form:
// int[,] numbers2D = { { 9, 99 }, { 3, 33 }, { 5, 55 } };

foreach (int i in numbers2D)
{
    System.Console.Write("{0} ", i);
}
// Output: 9 99 3 33 5 55

Under C# for Java Programmers
# Text File I/O

In both cases, a library must be added for IO. A file is opened, either for reading or writing (either overwrite or append). Processing occurs, then the file must be closed.

## Java
```Java

// Import
import java.io.*

// Read the input file
File myFile = new File (filename);
Scanner inputFile = new Scanner(myfile);
while (inputFile.hasNext()) {
	// Process
}
inputFile.close();

// If using PrintWriter, add throws IOException to the method header

// Overwrite the output file
PrintWriter outputFile = new PrintWriter(filename);
// Processing goes here
outputFile.close();

// Append to the output file
FileWriter fw = new FileWriter(filename, true);
PrintWriter outputFile = new PrintWriter(fw);
// Processing goes here
outputFile.close();

// Note: The above can be compressed to
PrintWriter outFile = new PrintWriter(new FileWriter(filename, true));

```

## C#

```C#
// Equivalent of import
using System.IO;
// Reading a file

if (File.Exists(filename))
{
	StreamReader sr = new StreamReader(filename);
	while (!sr.EndOfStream)
	{
		string line = sr.ReadLine();
		// Processing
	}
}
sr.close();

// Overwrite the output file
StreamWriter sw = new StreamWriter(filename);
// Processing example sw.WriteLine("Hello, world!");
sw.Close();
  
// Append to the output file
StreamWriter sw = new StreamWriter(filename, true);
// Processing
sw.Close();

```

### :: Operator
Use the namespace alias qualifier :: to access a member of an aliased namespace. You can use the :: qualifier only between two identifiers.

```
namespace MyCompany.MyProduct.System
{
    class Program
    {
        static void Main() => global::System.Console.WriteLine("Using global alias");
    }

    class Console
    {
        string Suggestion => "Consider renaming this class";
    }
}
```

