## cv (const and volatile) type qualifiers
* `const`: defines that the type is constant (a non-mutable subobject of a const object)
* `volatile`: defines that the type is volatile (a subobject of a volatile object, or a mutable subobject of a const-volatile object)

For any type T (including incomplete types), other than `function type` or `reference type`, there are three more distinct types in the C++ type system: `const-qualified` T, `volatile-qualified` T, and `const-volatile-qualified` T.

https://en.cppreference.com/w/cpp/language/cv

Const member functions: <br>
The idea of const functions is not allow them to modify the object on which they are called, so that accidental changes to objects are avoided.


## `#pragma once` versus `#ifndef`

## Lambda expressions
https://en.cppreference.com/w/cpp/language/lambda
