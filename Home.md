# Welcome to the real_array wiki!
 
## How to start?
Copy & Paste real_array.h and real_array.tpp in your project folder. Then `#include "real_array.h"` in your source file.
## How it works?
You can use real_array to replace C-like arrays. The main difference between real_array and others containers is the indexing: to access the n-th element you have to use [n] instead of [n-1].                                                                Let me show you an example:<br>
```cpp
jfet::real_array<int> my_array {1,2,3,4,5,6};
std::cout << my_array[2] << " It will print 2 instead of 3" << std::endl;
std::cout << my_array.at(4) << " It will print 4 instead of 5" << std::endl;
```
## Why?
I'm a student, I need to improve myself and I #code4fun

## Constructors
You can create a new real_array in three ways:
```cpp
jfet::real_array<int> my_array; // it contains 0 elements
jfet::real_array<int> my_array(10); // it contains 10 elements with undefined values
jfet::real_array<int> my_array {1,2,3,4,5,6,7,8,9,0}; // it contains 10 defined elements
```

## Methods
You can use:
* **size()** to know how many element are inserted in the real_array
* **lenght()** to know how many element are inserted in the real_array
* **front()**  to get a reference to the first element
* **back()**  to get a reference to the last element
* **data()**  to get first element's address
* **last_data()**  to get last element's address
* **at(size_t n)** to get a reference to the element at position n in the real_array 

## Overloaded Operators
* **[size_t n]** use it like a normal array, but remember n <-> n-th
* **==** checks if two real_array have same size && contain same elements in the same order
* **!=** checks if two real_array have different size || contain same elements in different order || contain different elements
* **>** checks if a real_array is strictly greater than another (if sizes are equals it check element-wise, starting from most significant value)
* **<** checks if a real_array is strictly smaller than another (if sizes are equals it check element-wise, starting from most significant value)
* **>=** checks if a real_array is greater than another (if sizes are equals it check element-wise, starting from most significant value)
* **<=** checks if a real_array smaller than another (if sizes are equals it check element-wise, starting from most significant value)
* **<<** prints every value contained in the real_array

## Iterators
Four type of iterators (random_access_iterator) are available:
* jfet::real_array::iterator using **begin()** and **end()** methods
* jfet::real_array::const_iterator using **cbegin()** and **cend()** methods
* jfet::real_array::reverse_iterator using **rbegin()** and **rend()** methods
* jfet::real_array::const_reverse_iterator using **crbegin()** and **crend()** methods

## Rule of five
Yes, you can count on the power of move semantics

## P.S.
You can use:
* `jfet::char_array` instead of `jfet::real_array<char>`
* `jfet::string_array` instead of `jfet::real_array<string>`
* `jfet::int_array` instead of `jfet::real_array<int>`
* `jfet::float_array` instead of `jfet::real_array<float>`
* `jfet::double_array` instead of `jfet::real_array<double>`

Note that jfet::real_array transfers its constness to the contained objects, therefore elements inserted in a const real_array are not editable. 



### #code4fun                                                                                                                                                                                                                  