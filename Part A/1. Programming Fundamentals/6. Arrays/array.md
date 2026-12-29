# Array 
An ordered collection of items , having a name.

```fruits = ['mango', 'apple', 'kiwi']```  

# Operation on Array
- read
- update
- insert
- remove

Following this example for ```C++``` 
```bash
# c++
vector<string> fruits = {"apple", "mango", "kiwi"};
```


## Read  
```bash
# reading the fruit at index 1
cout << fruits[1];
```

## Update
```bash
# updating/overwriting the fruit of index 1 
fruits[1] = "banana";
```

## Insert
```bash
# at end 
fruits.push_back("pineapple");  # apple, mango, kiwi , pineapple

# at desired index (1)
fruits.insert( fruits.begin() + 1 , "pineapple" );  # apple , pineapple, mango, kiwi
```

## remove 
```bash
# removing from desired idx (1) = mango
# apple, mango, kiwi
fruits.erase( fruits.begin() + 1 );  # apple , kiwi
```



# Strict Definition of an Array
Arrays found in modern languages like Python or JavaScript are flexible, meaning arrays can grow, shrink, and hold different types of values. Other programming languages, like C and Java, require arrays to be defined more strictly.  

A more strict definition of an array means that in addition to being a collection of values, an array is also:

- fixed length
- same data type for all values
- stored contiguously in memory
Fixed length means that the array length (the number of values inside the array), cannot be changed.   

When using the C programming language for example, if you have created an array of 4 values, the array length (4) is fixed and cannot be changed. So if you want to insert a 5th value at the end of your array, you must create a new array 5 values long, put in the original 4 values, and put the 5th value in the last place in new array where there is now place for it.  

Same datatype means that all values in the array must be of the same type, so they must all be whole numbers for example, or decimal numbers, or characters, or strings, or some other data type.  

Having the array stored contiguously in memory means that the values are stored right after each other in one block of memory, like a group of friends living right next to each other on the same street. Read more about how arrays are stored in memory here.  

Using arrays in their strict form gives the user full control over how the program actually executes, but it also makes it hard to do certain things, and it is more prone to errors.  

When in need for more flexible/dynamic array functionality in languages such as C or Java, developers often use libraries to help them get the expanded dynamic array functionality they are looking for.  

