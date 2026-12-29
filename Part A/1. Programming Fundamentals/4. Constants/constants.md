# Constants in Programming Fundamentals 
A constant is a value that cannot be changed after it is assigned.


i.e 
```bash
# c++ 
const int pi = 3.14;  # not changable
```

## Need of Constants
- Prevent the value from changing accedently, like URL , PI etc.
- So the value is safe .


#
## Changing the Value of Constants
Once a constant is assigned, trying to change it will usually cause an error or be ignored, depending on the language.
- C++
```bash
const double PI = 3.14159;
PI = 3;   # Error: assignment of read-only variable
```

- Python 
```bash
PI = 3.14159
PI = 3   # This works in Python, but it is not recommended
print(PI)
```