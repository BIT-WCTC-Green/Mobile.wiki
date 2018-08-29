Notes - Mobile

C# 
PascalCasing

Used for all identifiers except parameter names, 
capitalizes the first character of each word 
(including acronyms over two letters in length)

A special case is made for two-letter acronyms 
in which both letters are capitalized, as shown 
in the following identifier: example: 
IOStream

camelCasing
Used only for parameter names


int? means, it is a "boxed" integer value. That means. a 
int? is nullable!

int i1=1; //ok
int i2=null; //not ok
int? i3=1; //ok
int? i4=null; 

Lambda Expressions
An Anonymous function (function literal, lambda 
abstraction, or Lambda Expression) is a function 
definition that is not bound to an identifier. 

Often arguments being passed to higher-order 
functions, or used for constructing the result of a 
higher-order function that needs to return a function

// the first int is the x' type
// the second int is the return type
Func<int,int> foo = x => x*x;
Console.WriteLine(foo(7));



