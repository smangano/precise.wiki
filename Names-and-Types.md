# Precise Types and Type Functions
## Native Types
Precise defines the following built-in types. These types are members of the _precise_ namespace (namespaces will be defined shortly)

| Type     | Default Size | Description                                                    |
|----------|--------------|----------------------------------------------------------------|
| char     | 8            | An ASCII character                                             |
| unicode  | 32           | A unicode character                                            |
| string   | variable     | A sequence of char or unicode                                  |
| int      | 32           | A signed integer                                               |
| unsigned | 32           | An unsigned integer                                            |
| bool     | 8            | Logical true or false                                          |
| vector   | variable     | A dynamic sequence of values                                   |
| map      | variable     | A one to one key-value mapping                                 |
| set      | variable     | A sequence of values without duplicates                        |
| multimap | variable     | A one to many mapping                                          |
| multiset | variable     | A sequence of values that counts the number of distinct values |

## Types Functions and Traits

In the above table we specify that types have a default size. This means that when we associate a name with one of the above types it will have the default size

`x : int // x is a 32 bit integer` 

When we write name colon type (x : t) we read this as x is modeled by t. 

But suppose you require a 64bit integer? This is handled in precise by the dual role types play. A type can also act as a type-function which is a generator of new types.

`x1 : int(size(64))`

Here size is a precise trait. There are many built-in traits in precise as we will now explain. 

In a real application we are often confronted with cases where we require an integer but our requirements dictate that this integer only take specific values. Precise provides traits to express these constraints.

`x2 : int(min(-1), max(32)) //x2 is modeled by an integer between -1 and 32`

`x3 : int(elem(1,3,5,7)) //x3 is modeled by a integer with values in the set {1,3,5,7}` 

`q : int(unit("qty")) //q is an integer modeled by an integer with units we call "qty"`

## Built-in traits

| Trait | Description                                        | Used By Types                                       |
|-------|----------------------------------------------------|-----------------------------------------------------|
| size  | The number of bits that constrain the legal values | unicode, int, unsigned, float                       |
| min   | The minimum allowed value.                         | int, unsigned, float                                |
| max   | The maximum allowed value                          | int, unsigned, float                                |
| elem  | The valid set of values                            | char, unicode, string, int, unsigned, set, multiset |
| unit  | Associate a named unit of measure.                 | All types                                           |
| key   | Designate the key type of a key-value type         | map, multimap                                       |
| value | Designate the value type                           | map, multimap, set, multiset, vector                |


## Names and Variables
In the examples above we used variables to demonstrate how use type to create a model of some value which is associated with a symbol. These symbols are called variables. It was not just for sake of expediency that we choose short symbols like x, x1 and so on. Precise specifically restricts variables to single letter symbols rolled by zero or more decimal digits. Hence these are all variables: x, y, z1, x2222 but foo is not a variable (though it may be a name -- more on that later)

Variables in _precise_ play a very specific role. They are used as scratch values when you need to refer to a value in a piece if code so that you can manipulate it in some way (modify, pass to a function, assign the result of a function). As such variables are the familiar constructs you see in all high-level languages. 

As the examples above demonstrated, variables have types which constrain the kinds of values they can have. A variable can not be used unless it is given a type. The are two ways a variable can be associated with a type.

### By Declaration
`a6 : int`

`s3 : string(len(6)) `

### By Definition
`i1 = 6`
 
`s4 = "Hello World!"`

 
