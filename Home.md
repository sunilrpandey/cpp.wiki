```cpp
int myArray[3] = { 1, 2, 3 };
int myArray[] = { 1, 2, 3 };
int myArray[2][2] = { { 0, 1 }, { 2, 3 } };
```
Auto and decltype
keywords are used for type deduction during compilation

Alternatively, two ampersands can be used. This normally designates an rvalue
reference, but in the case of auto it makes the compiler automatically deduce either an
rvalue or an lvalue reference, based on the given initializer.
```cpp
int i = 1;
auto&& a = i; // int& (lvalue reference)
auto&& b = 2; // int&& (rvalue reference)

decltype(3) b = 3; // int&&
decltype(auto) = 3; // int&& C++14
decltype(5) getFive() { return 5; } // int
auto getValue(int x) -> decltype(x) { return x; } // int
```

The ability to use auto for return type deduction was added in C++14. This enabled
the core return type to be deduced directly from the return statement,
auto getValue(int x) { return x; } // int

Moreover, auto can be used together with decltype to deduce the exact type
following the rules of decltype.
decltype(auto) getRef(int& x) { return x; } // int&

Lambda
auto sum = [](int x, int y) { return x + y; }; C++11
auto sum = [](auto x, auto y) { return x + y; }; C++14 

pass reference and init in lambda and launch lambda func
int a = 8, b = 2;
[&, &b=a](){a += b;}();
cout << a << "   " << b << endl; // will output 16,2
