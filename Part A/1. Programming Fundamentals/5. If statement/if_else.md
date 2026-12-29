# If Statement
An if statement runs a block of code if the condition is true.  
We do similar things in real life, like using an umbrella if it's raining, or wearing a coat if it's cold.


- i.e
```bash
if (age > 17) {
  cout << "You are an adult!\n";
} 
```

# If-else
The code block that belongs to the ```else``` will only be executed in case the condition in the ```if``` is false.

- i.e
```bash
if (age > 17) {
  cout << "You are an adult!\n";
} else {
  cout << "You are not an adult yet.\n";
}
```

*else-if*
We can also use else if to check more than one condition, so that we get more than two outcomes.

```bash
if (age < 13) {
  cout << "You are a child";
} else if (age < 20) {
  cout << "You are a teenager";
} else {
  cout << "You are an adult";
}
```

__Note__ the if is always first, the else is always last, and the else if statements are in between.
#

### Nested If Statements
A nested if statement is an if statement inside another if statement.  

Nested if statements are useful in cases where you want to check a condition, only if another condition is true.


```bash
if (age < 13) {
  cout << "You are a child";
} else if (age < 20) {
  cout << "You are a teenager";
  if (age > 17) {
    cout << "\n and an adult!";
  } 
} else {
  cout << "You are an adult";
}

```