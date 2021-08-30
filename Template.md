* When we write a generic program, we write the code in a way that is independent of any particular type
* library provides a single, generic definition of each container, such as vector. We can use that generic definition to define many different types of vectors
* Templates are the foundation of generic programming.  A template is a blueprint or formula for creating classes or functions. When we use a generic type, such as vector, or a generic function, such as find, we supply the information needed to transform that blueprint into a specific class or function. That transformation happens during compilation.

## Defining Template
* We want to write function which compared 2 values. First option is having overloaded funcitons. But imagine we need to do that for all different type. What about user defined type which we are not aware of.
* A function template is a formula from which we can generate type-specific versions of that function. 
```
template<typeName T>  // template parameter list, It can not be empty
int compare(const T &v1, const T &v2) {
    if (v1 < v2) {
        return -1;
    } else if (v1 > v2){
        return 1;
    } else {
        return 0;
    }
}

```
* The template parameter list acts much like a function parameter list. A function parameter list defines local variable(s) of a specified type but does not say how to initialize them. At run time, arguments are supplied that initialize the parameters.
* Our compare function declares one type parameter named T. Inside compare, we use the name T to refer to a type. Which actual type T represents is determined at compile time based on how compare is used.
* When we call a function template, the compiler (ordinarily) uses the arguments of the call to deduce the template argument(s) for us. That is, when we call compare, the compiler uses the type of the arguments to determine what type to bind to the template parameter T
```
cout << compare(1, 0) << endl;       // T is int
```
* The compiler uses the deduced template parameter(s) to instantiate a specific version of the function for us. When the compiler instantiates a template, it creates a new “instance” of the template using the actual template argument(s) in place of the corresponding template parameter(s)


```
// instantiates int compare(const int&, const int&)
cout << compare(1, 0) << endl;       // T is int
// instantiates int compare(const vector<int>&, const vector<int>&)
vector<int> vec1{1, 2, 3}, vec2{4, 5, 6};
cout << compare(vec1, vec2) << endl; // T is vector<int>
```
* the compiler will instantiate two different versions of compare. For the first call, the compiler will write and compile a version of compare with T replaced by int
```
int compare(const int &v1, const int &v2)
{
    if (v1 < v2) {
        return -1;
    } else if (v1 > v2){
        return 1;
    } else {
        return 0;
    }
}
```
* These compiler-generated functions are generally referred to as an instantiation of the template.