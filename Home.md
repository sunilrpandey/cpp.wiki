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

> decltype(auto) getRef(int& x) { return x; } // int&

Lambda
```cpp
auto sum = [](int x, int y) { return x + y; }; C++11
auto sum = [](auto x, auto y) { return x + y; }; C++14 

pass reference and init in lambda and launch lambda func
int a = 8, b = 2;
[&, &b=a](){a += b;}();
cout << a << "   " << b << endl; // will output 16,2
```
Unique_ptr
```cpp
unique_ptr<ClassName> p = make_unique<ClassName>(name);
unique_ptr<ClassName> p(new ClassName(name));
reset(new ptr)
p = up.release()
```
Template
```cpp
constexpr T maxValue = T(1000);
template<>
constexpr double maxValue<double> = 2000;
```
Tuple
```cpp
std::tuple<int, std::string , double>
make_tuple(i,"Sunil",100.0);
get<2>(tple)
tie(id,name,sal) = getDetail(5);
```
Structure binding
```cpp
auto [id1, name1, sal1] = tuple(10);
auto [stid, stname, stsal] = struct_inst; //for struct also
std::map<int,std::string> record;
for(auto[roll, name] : record) {
        cout << roll << ": " << name << endl;
    }
auto [pos, success] = record.insert({300,"jkl"});
```
Namespace
```cpp
namespace outer::inner{
    void innerFun(){ cout << "Hello from inner namespace" << endl;}
}

outer::inner::innerFun();
```
if in c++17
```cpp
1. 
if(const auto& iter = find(begin(vecStrings),end(vecStrings),"abc"); iter != vecStrings.end()) {
        *iter = "ABC DEF";
    }
2.
if constexpr (is_integral<T>::value) {
        return value;
    } else {
        return value.length();
    }
```
Bind
```cpp
auto diff_func_rev = std::bind(&diff, _2, _1); // first param is second and seond is fist
auto divide_110 = std::bind(&divideBy,  110, _1); //first param is bound and second param is to provided by caller
auto sum2 = std::bind(&sum3,50,_2,_1); a50bis_2andc_1
auto sum4 = std::bind(&sum3,_2,50,_1); b50ais_2andc_1
```
Variable Argument
```cpp
void log() {
    return;
}

template <typename T, typename... Args>
void log(T val, Args... args){
    cout << val << "\t";
    log(args...);
}
log("variadic", 12, 3.444);

```
Shared_Ptr
```cpp
shared_ptr<Dog> sp_arr(new Dog[3], [](Dog * p){ cout << "\nCustom Deleting..."; delete [] p;});
```
Initialization Order
1. Init List
2. Constructor
3. attibut init


