Data Structures
This topic lists the SKILL functions for operations related to data structures.

arrayp
declare
defstructp
makeVector
type, typep
arrayref
defprop
defvar
setarray
vector
assoc, assq, assv
defstruct
makeTable
tablep
vectorp

arrayp

arrayp(
g_value
)
=> t / nil

Description
Checks if an object is an array.
The suffix p is usually added to the name of a function to indicate that it is a predicate function.

Arguments
g_value
Any data object.

Value Returned
t
nil
If g_value is an array object.
When it is not an array object.

Examples

declare(x[10])
arrayp(x)
=> t

arrayp('x)
=> nil

arrayref

arrayref(
g_collection
g_index
)
=> g_element

Description
Returns the element in a collection that is in an array or a table of the given index.
This function is usually called implicitly using the [ ] syntax.

The syntax a[i] = b, referred to as the setarray function.

Arguments

g_collection

An array or a table.

g_index

An integer for indexing an array. An arbitrary object for indexing a
table.

Value Returned

g_element

The element selected by the given index in the given collection.

Examples

a[3]
=> 100

;if the fourth element of the array is 100

(arrayref a 3 )
=> 100

;same as a[3]

assoc, assq, assv

assv(

g_key
l_alist
)
=> l_association / nil

Description

The assoc, assq, and assv functions find the first list in l_alist whose car field is g_key
and return that list. assq uses eq to compare g_key with the car fields of the lists in alist.
assoc uses equal. assv uses eqv.

The association list, l_alist, must be a list of lists. An association list is a standard data
structure that has the form ((key1 value1) (key2 value2) (key3 value3) ...).
These functions find the first list in l_alist whose car field is g_key and return that list.
assq uses eq to compare g_key with the car fields of the lists in l_alist. assv uses eqv.
assoc uses equal.

Arguments

g_key

l_alist

Value Returned

An arbitrary object as the search key.

Association list. Must be a list of lists.

l_association

The returned list is always an element of l_alist.

nil

If no list in l_alist has g_key, as its car.

Examples

e = '((a 1) (b 2) (c 3))
(assq 'a e)
=> (a 1)

(assq 'b e)
=> (b 2)

(assq 'd e)
=> nil

(assq (list 'a) '(((a)) ((b)) ((c))))
=> nil

(assoc (list 'a) '(((a)) ((b)) ((c))))
=> ((a))

(assv 5 '((2 3) (5 7) (11 13)))
=> (5 7)

declare

declare(

s_arrayName
[ x_sizeOfArray ]
)
=> a_newArray

Description

Creates an array with a specified number of elements. This is a syntax form. All elements of the array are initialized to unbound.

Arguments

s_arrayName

Name of the array. There must be no white space between the
name of an array and the opening bracket containing the size.

x_sizeOfArray

Size of the array as an integer.

Value Returned

a_newArray

Returns the new array.

Examples

When the name of an array appears on the right side of an assignment statement, only a
pointer to the array is used in the assignment; the values stored in the array are not copied.
It is therefore possible for an array to be accessible by different names. Indexes are used to
specify elements of an array and always start with 0; that is, the first element of an array is
element 0. SKILL checks for an out of bounds array index with each array access.

declare(a[10])
a[0] = 1
a[1] = 2.0
a[2] = a[0] + a[1]

Creates an array of 10 elements. a is the name of the array, with indexes ranging from 0 to 9.
Assigns the integer 1 to element 0, the float 2.0 to element 1, and the float 3.0 to element 2.

b = a

b now also refers to the same array as a.

declare(c[10])

Declares another array of 10 elements.

declare(d[2])

Declares d as array of 2 elements.

d[0] = b

d[0] now refers to the array pointed to by b and a.

d[1] = c

d[1] is the array referred to by c.

d[0][2]

Accesses element 2 of the array referred to by d[0]. This is the same element as a[2].

Brackets ([]) are used in this instance to represent array references and are part of the
statement syntax.

defprop

defprop(

s_id
g_value
s_name
)
=> g_value

Description

Adds properties to symbols but none of its arguments are evaluated. This is a syntax form.
The same as putprop except that none of its arguments are evaluated.

Arguments

s_id

g_value

s_name

Value Returned

Symbol to add property to.

Value of the named property.

Named property.

g_value

Value of the named property.

Examples

Sets property x on symbol s to 3.

defprop(s 3 x)
=> 3

Sets property x on symbol s to the unevaluated expression 1+2.

defprop(s 1+2 x)
=> (1+2)

defstruct

defstruct(

s_name
s_slot1 [ s_slot2...]
)
=> t

Description

Creates a defstruct, a named structure that is a collection of one or more variables.

Defstructs can have slots of different types that are grouped together under a single name
for handling purposes. They are the equivalent of structs in C. The defstruct form also
creates an instantiation function, named make_<name> where name is the structure name
supplied to defstruct. This constructor function takes keyword arguments: one for each
slot in the structure. Once created, structures behave just like disembodied property lists.

Note: Just like disembodied property lists, structures can have new slots added at any time.
However these dynamic slots are less efficient than the statically declared slots, both in access time and space utilization.

Structures can contain instances of other structures; therefore one needs to be careful about
structure sharing. If sharing is not desired, a special copy function can be used to generate a
copy of the structure being inserted. The defstruct form also creates a function for the
given defstruct called copy_<name>. This function takes one argument, an instance of
the defstruct. It creates and returns a copy of the given instance. An example appears
after the description of the other defstruct functions.

Arguments

s_name

s_slot1

s_slot2

Value Returned

A structure name.

Name of the first slot in structure s_name.

Name of the second slot in structure s_name.

t

Always returns t.

Examples

Returns the value associated with a slot of an instance.

defstruct(myStruct slot1 slot2 slot3)
struct = make_myStruct(?slot1 "one" ?slot2 "two" ?slot3 "three")
=>t

struct->slot1
=> "one"

Modifies the value associated with a slot of an instance.

struct->slot1 = "new"
=> "new"

Returns a list of the slot names associated with an instance.

struct->?
=> (slot3 slot2 slot1)

Returns a property list (not a disembodied property list) containing the slot names and values
associated with an instance.

struct->??
=> (slot3 "three" slot2 "two" slot1 "new")

defstructp

defstructp(

g_object
[ S_name ]
)
=> t / nil

Description

Checks if an object is an instance of a particular defstruct.

If the optional second argument is given, it is used as the defstruct name to check against.
The suffix p is usually added to the name of a function to indicate that it is a predicate function.

Arguments

g_object

S_name

Value Returned

t

nil

Examples

A data object.

Name of the structure to be tested for.

If g_object is an instance of defstruct S_name.

The object is not an instance of the defstruct.

defstruct(myStruct slot1 slot2 slot3)
=> t
struct = _myStruct(?slot1 "one" ?slot2 "two" ?slot3 "three")
=> array[5]:3555552

defstructp( "myDefstruct")
=> nil
defstructp(struct 'myStruct)
=> t

defvar

defvar(

s_varName
[ g_value ]
)
=> g_value / nil

Description

Defines a variable and assign it a value.The variable defined follows the scoping rule.

Arguments

s_varName

g_value

Value Returned

g_value

nil

Examples

Name of the variable to be defined.

Value to assign to the variable. If g_value is not given, nil is
assigned to the variable.

The value of the defined variable.

The variable is not defined.

The following example assigns x a value of 3.

defvar(x 3)
=> 3

makeTable

makeTable(

S_name
[ g_default_value ]
)
=> o_table

Description

Creates an empty association table.

Arguments

S_name

g_default_value

Print name (either a string or symbol) of the new table.

Default value to be returned when references are made to keys
that are not in the table. If no default value is given, the system
returns unbound if the key is not defined in the table.

Value Returned

o_table

The new association table.

Examples

If you specify a default value when you create the table, the default value is returned if a
nonexistent key is accessed.

myTable = makeTable("atable1" 0)
=> table:atable1

myTable[1]
=> 0

If you do not specify a default value when you create the table, the symbol unbound is
returned if an undefined key is accessed.

myTable2 = makeTable("atable2")
=> table:atable2

myTable2[1]
=> unbound

You can refer to and set the contents of an association table with the standard syntax for
accessing array elements

myTable[1] = "blue"
=> blue

myTable["two"] = '(r e d)
=> (r e d)

myTable['three] = 'green
=> green

myTable['three]
=> green

makeVector

makeVector(
x_size
[ g_init_val ]
)
=> a_vectorArray

Description

Creates an array (vector) with the specified number of elements, and optionally initializes
each entry.

Allocates a vector of x_size number of entries. Vector initializes each entry in the vector
with g_init_val. The default value of g_init_val is the symbol unbound.

Arguments

x_size

Size of the vector to be allocated.

g_init_val

Initial value of each entry of the vector to be allocated.

Value Returned

a_vectorArray

Array of the given size.

Examples

V = makeVector( 3 0 )
=> array[3]:1955240

V[0]
=> 0

V[1]
=> 0

V[2]
=> 0

setarray

setarray(

a_array
x_index
g_value
)
=> g_value

setarray(
o_table
g_key
g_value
)
=> g_value

Description

Assigns the given value to the specified element of an array or to the specified key of a table.
Normally this function is invoked implicitly using the array-subscription syntax, such as, x[i]
= v.

Assigns g_value to the x_index element of a_array, or adds the association of
g_value with g_key to o_table, and returns g_value. Normally this function is invoked
implicitly using the array-subscription syntax, such as, x[i] = v.

Arguments
a_array
x_index
g_key
g_value
An array object.
Index of the array element to assign a value to. Must be between 0 and one less than the size of the array.
Any SKILL value.
Value to be assigned to the specified array element or table entry.

Value Returned
g_value
Value assigned to the specified array element or table entry.

Examples

declare(myar[8])
=> array[8]:3895304

myar[0]
=> unbound
setarray(myar 0 5)
=> 5
myar[0]
=> 5
setarray(myar 8 'hi)
Signals an array bounds error.
setarray(myar
(plus 1 2)
(plus 3 5))
=> 8  ; assigns element 3 the value 8.
mytab = makeTable('myTable)
=> table:myTable
setarray(mytab 8 4)
=> 4
mytab[8]
=> 4
mytab[9] = 3
=> 3  ; same as setarray(mytab 9 3)
mytab[9]
=> 3

tablep
tablep(

g_object
)
=> t / nil

Description

Checks if an object is an association table.
The suffix p is usually added to the name of a function to indicate that it is a predicate function.

Arguments
g_object
A SKILL object.

Value Returned
t
nil
If g_object is an association table.
If g_object is not an association table.

Examples

myTable = makeTable("atable1" 0)
=> table:atable1
tablep(myTable)
=> t
tablep(9)
=> nil
type, typep

type(
s_object
)
=> s_type

typep(
s_object
)
=> s_type

Description

Returns a symbol that indicates the type of a SKILL object.
The functions type and typep are identical.
The suffix p is usually added to the name of a function to indicate that it is a predicate function.

Arguments
s_object
A SKILL object.

Value Returned
s_type
Symbol indicating the type of s_object.

Examples

type( 'foo )
=> symbol
typep( "foo" )
=> string
type( 12 )
=> fixnum
typep ("12" )
=> string

vector

vector(
g_value ...
)
=> a_vectorArray

Description

Returns a vector or array, filled with the arguments in the given order.
The vector function is analogous to the list function.
A vector is implemented as a SKILL array.

Arguments
g_value
Ordered list of values to be placed in an array.

Value Returned
a_vectorArray
Array filled with the arguments in the given order.

Examples

V = vector( 1 2 3 4 )
=> array[4]:33394440

V[0]
=> 1
V[3]
=> 4

vectorp

vectorp(
g_value
)
=> t / nil

Description

Checks whether the specified object is a vector. The behavior of this SKILL function is the same as arrayp.

The suffix p is usually added to the name of a function to indicate that it is a predicate function.

Arguments
g_value
Any data object.

Value Returned
t
nil
If g_value is a vector object.
If g_value is not a vector object.

Examples

declare(x[10])
arrayp(x)
=> t
arrayp('x)
=> nil