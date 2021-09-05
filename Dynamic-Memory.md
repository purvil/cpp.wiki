*  Global objects are allocated at program start-up and destroyed when the program ends. Local, automatic objects are created and destroyed when the block in which they are defined is entered and exited.
* Dynamically allocated objects have a lifetime that is independent of where they are created; they exist until they are explicitly freed. Freeing this object is error prone (Memory leakage). Smart pointers ensure that the objects to which they point are automatically freed when it is appropriate to do so.
### Static Object
* Stored in static memory
* Free
### Non-static object
*  Stack memory is used for nonstatic objects defined inside functions.
* static objects are allocated before they are used, and they are destroyed when the program ends.
----------------
* Objects allocated in static or stack memory are automatically created and destroyed by the compiler.

### Heap
* Programs use the heap for objects that they dynamically allocate—that is, for objects that the program allocates at run time. 

### new delete
* Dynamic memory is allocated and deleted using `new` and `delete`.


# Smart Pointer
* A smart pointer acts like a regular pointer with the important exception that it automatically deletes the object to which it points. 

## `shared_ptr`
* allows multiple pointers to refer to the same object,
* Like vectors, smart pointers are templates. Therefore, when we create a smart pointer, we must supply additional information—in this case, the type to which the pointer can point

```
shared_ptr<string> p1;    // shared_ptr that can point at a string
shared_ptr<list<int>> p2; // shared_ptr that can point at a list of ints
```
* A default initialized smart pointer holds a null pointer 
* Dereferencing a smart pointer returns the object to which the pointer points. When we use a smart pointer in a condition, the effect is to test whether the pointer is null

```
// if p1 is not null, check whether it's the empty string
if (p1 && p1->empty())
    *p1 = "hi";  // if so, dereference p1 to assign a new value to that string
```
![Image of method](https://drive.google.com/file/d/1BZ2wQ7_iIJ2Oiqb5Apk9ntDMbwmtRjgP/view?usp=sharing)

## `make_shared `
* This function allocates and initializes an object in dynamic memory and returns a shared_ptr that points to that object.
```
// shared_ptr that points to an int with value 42
shared_ptr<int> p3 = make_shared<int>(42);
// p4 points to a string with value 9999999999
shared_ptr<string> p4 = make_shared<string>(10, '9');
// p5 points to an int that is value initialized to 0
shared_ptr<int> p5 = make_shared<int>();

// p6 points to a dynamically allocated, empty vector<string>
auto p6 = make_shared<vector<string>>();
```











## `unique_ptr`
*  “owns” the object to which it points.