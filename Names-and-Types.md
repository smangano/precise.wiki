# Precise Types and Type Functions
## Native Types
_Precise_ defines the following built-in types. These types are members of the _precise_ namespace (namespaces will be defined shortly)
| Type     | Default Size | Description                                                    |
|----------|--------------|----------------------------------------------------------------|
| char     | 8            | An ASCII character                                             |
| unicode  | 32           | A unicode character                                            |
| string   | variable     | A sequence of char or unicode                                  |
| int      | 32           | A signed integer                                               |
| unsigned | 32           | An unsigned integer                                            |
| float    | 64           | A floating point value                                         |
| decimal  | 64           | A fixed point decimal value                                    |
| bool     | 8            | Logical true or false                                          |
| vector   | variable     | A dynamic sequence of values                                   |
| map      | variable     | A one to one key-value mapping                                 |
| set      | variable     | A sequence of values without duplicates                        |
| multimap | variable     | A one to many mapping                                          |
| multiset | variable     | A sequence of values that counts the number of distinct values |
| struct   | variable     | An collection of named fields - an object                      |

## Types Functions and Traits

In the above table we specify that types have a default size. This means that when we associate a name with one of the above types it will have the default size

`x : int // x is a 32 bit integer` 

When we write name colon type (x : t) we read this as x is modeled by t. 

But suppose you require a 64bit integer? This is handled in precise by the dual role types play. A type can also act as a type-function which is a generator of new types.

`x1 : int(size(64))`

Here size is a _Precise_ trait. There are many built-in traits in precise as we will now explain. 

In a real application we are often confronted with cases where we require an integer but our requirements dictate that this integer only take specific values. _Precise_ provides traits to express these constraints.


    x2 : int(min(-1), max(32)) //x2 is modeled by an integer between -1 and 32  
    x3 : int(elem(1,3,5,7)) //x3 is modeled by a integer with values in the set {1,3,5,7} 
    q : int(unit("qty")) //q is an integer modeled by an integer with units we call "qty"  


## Built-in traits

| Trait | Description                                        | Used By Types                                       |
|-------|----------------------------------------------------|-----------------------------------------------------|
| size  | The number of bits that constrain the legal values | unicode, int, unsigned, float                       |
| min   | The minimum allowed value.                         | int, unsigned, float                                |
| max   | The maximum allowed value                          | int, unsigned, float                                |
| elem  | The valid set of values                            | char, unicode, string, int, unsigned, set, multiset |
| unit  | Associate a named unit of measure.                 | All types                                           |
| key   | Designate the key type of a key-value type         | map, multimap                                       |
| value | Designate the value type                           | map, multimap, set, multiset, vector               |              
|length | The max number of values                           | string, vector, set, multiset, map, multimap|


## Variables
In the examples above we used variables to demonstrate how use type to create a model of some value which is associated with a symbol. These symbols are called variables. It was not just for sake of expediency that we choose short symbols like x, x1 and so on. Precise specifically restricts variables to single lower case letter symbols rolled by zero or more decimal digits. Hence these are all variables: x, y, z1, x2222 but foo is not a variable (though it may be a name -- more on that later)

Variables in _Precise_ play a very specific role. They are used as scratch values when you need to refer to a value in a piece if code so that you can manipulate it in some way (modify, pass to a function, assign the result of a function). As such variables are the familiar constructs you see in all high-level languages. 

As the examples above demonstrated, variables have types which constrain the kinds of values they can have. A variable can not be used unless it is given a type. The are two ways a variable can be associated with a type.

### By Declaration
    a6 : int 

    s3 : string(len(6))


### By Definition
    i1 = 6 
     
    s4 = "Hello World!"
    
    h : string(len(12)) = "Hello World!" 


### Variables exist within a scope
A variable is unique with in a scope. A scope is a body of a function, a loop or a block. There is no such thing as a global variable in _Precise_ but don't worry you won't need them -- See _Registry_.

## Names and Namespaces
The reason variables have such a constrained form in Precise is that longer identifiers are reserved for Names. The distinction between names and variables is very important. All of the expressiveness, precision and automation _Precise_ provides comes from the use of names.

Names are symbols that contain 1 or more letters (unicode is allowed) and blanks #. Digits and underscores are not allowed in names. Names cannot end in a blank #. Note that a single character name must be an upper case letter otherwise it would be a variable. 

Here are some examples of names:

qty
Big#Brown#Fox
The#box

Names are case insensitive. These are all the same name: 
Order, order, oRdEr.

Names are unique to a namespace including all nested scopes with a namespace. Names are brought into existence by declaring them within a namespace. Once a name is declared it can not be redeclared anywhere in the same namespace. Its precise type and associated type traits is fixed at the point of first declaration.

    namespace Alphaville
    {
       OrderId : string(maxlen(64)) 
       Qty : unsigned(size(32), unit("share"), max(999,999,999)) 
       Price : decimal(precision(10,4), unit("currency/share"))
      Order : struct {OrderId, Qty, Price} 
    }        

Names can be build out of other names in several ways. One way is by a struct, which collects up several names into a new type. Another is by acting as models themselves.

    namespace Alphaville
    {
        OrderQty : Qty
        CancelQty : Qty
        ExecQty : Qty
        Order : struct {OrderId, Qty, CancelQty, ExecQty, Price }

        cost(Qty, Price) : Currency 
        {
          return Qty * Price ;
        }

        o1 = {OrderQty(100), Price(10.00), OrderId("1")}  
        print cost(o1 for OrderQty) 
    }



