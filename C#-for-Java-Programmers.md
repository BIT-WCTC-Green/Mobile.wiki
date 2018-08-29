# C-sharp for Java Programmers
 
## Java
```java
public class Main {
   public static void main(String[] args) {
       Thing it = new Widget();
       it.doIt();
   }
}
```
## C-Sharp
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

  ## java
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
  ```

## Capitalization Rules for Identifiers
### PascalCasing
* Used for all identifiers except parameter names, capitalizes the first character of each word (including acronyms over two letters in length)
* A special case is made for two-letter acronyms in which both letters are capitalized, as shown in the following identifier: example: IOStream
### camelCasing
Used only for parameter names

Names of Methods
Names that are verbs or verb phrases
Names of Properties
 Name properties using a noun, noun phrase, or adjective
 Name collection properties with a plural phrase describing the items in the collection instead of using a singular phrase followed by "List" or "Collection.”
 Name Boolean properties with an affirmative phrase
 CONSIDER giving a property the same name as its type


Naming Parameters
 Use camelCasing in parameter names
 Use descriptive parameter names
 CONSIDER using names based on a parameter’s meaning rather than the parameter’s type

The ?
int? means, it is a "boxed" integer value. That means. a int? is nullable!
int i1=1; //ok
int i2=null; //not ok
int? i3=1; //ok
int? i4=null; 

Lambda  Expressions
An Anonymous function (function literal, lambda abstraction, or Lambda Expression) is a function definition that is not bound to an identifier. 
Often arguments being passed to higher-order functions, or used for constructing the result of a higher-order function that needs to return a function.
 
// the first int is the x' type
// the second int is the return type
Func<int,int> foo = x => x*x;
Console.WriteLine(foo(7));

C# 
PascalCasing

Used for all identifiers except parameter names, 
capitalizes the first character of each word 
(including acronyms over two letters in length)

A special case is made for two-letter acronyms 
in which both letters are capitalized, as shown 
in the following identifier: example: 
IOStream
