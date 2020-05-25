## Data Types

`type(exp)` type of the expression.
`bin(number)` binary representation of number as string.
`int('0b101', 2) # 5` or `int('5') # 5` parses number. 
`str(123)` parses as string.

### Fundamental Data Types
- `int`
- `float`
- `bool`
- `str`
- `list`
- `tuple`
- `set`
- `dict`
- `complex`

#### Numbers
```py
print(2 ** 3) # 2^3 == 8

print(7 / 3) # 2.3333333333333335
print(7 // 3) # 5 div 3 == 1 
```

#### Strings
```py
s = 'string'
s = "string"
s = '''multiple
line
string
'''
```
```py
s = 'string' + 123 # Error
s = 'string' + str(123)
```
```py
weather = "It's \"kind of\" sunny\n"
```

##### Substrings
`string[start:stop:stepover]` creates substring from string. 
```py
'0123'[0]    # '0' (string)
'0123'[1:3]  # '12'
'0123'[1:]   # '123'
'0123'[:2]   # '01'
'012345'[1:5:2]  # '13'
'012345'[::3]    # '03'
```
##### Formatted strings
```py
print('User {} is {}.'.format('John', 33))

print('User {1} is {0}.'.format(33, 'John'))

print('User {name} is {age}.'.format(name='John', age=33))

name = 'John'
age = 33
print(f'User {name} is {age}.')
```

### Classes (Custom Types)

### Specialized Data Types

### `None`

## Variables
- Letters, Numbers, Underscores
- Case-sensitive
- Must start with lowercase or underscore.
- snake_case

```py
a,b,c = 1,2,3
```
