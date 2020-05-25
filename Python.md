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
- Strings are immutable.
- `len(string)` lenght of string.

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
```py
'abc' * 3   # 'abcabcabc'
```
```py
s = ' '.join(['a','b','c']) # 'a b c'
```

##### String slicing
`string[start:stop:stepover]` creates slice from string. 
```py
'0123'[0]    # '0' (string)
'0123'[1:3]  # '12'
'0123'[1:]   # '123'
'0123'[:2]   # '01'

'012345'[1:5:2]  # '13'
'012345'[::3]    # '03'

'012345'[-2]     # '4'
'012345'[-2:6]   # '45'
'012345'[2:-2]   # '23'
'012345'[::-1]   # '543210'
'012345'[::-2]   # '531'
```
##### Formatted strings
```py
print('User {} is {}.'.format('John', 33))

print('User {1} is {0}.'.format(33, 'John'))

print('User {name} is {age}.'.format(name='John', age=33))
```
```py
name = 'John'
age = 33

print(f'User {name} is {age}.')

print(f'Name is {len(name)} chars long.')
```

#### Booleans
- `True` or `False`
```py
bool(1)   # True
bool(0)   # False
bool(None)# False
bool(123) # True
bool('ab')# True
bool('0') # True
bool(0.0) # False
bool(0.01)# True
bool([])  # False
bool([0]) # True
```
```py
2 - True  # 1
2 - False # 2
```

#### Lists
- Lists are mutable.
- `len(list)` lenght of list.
```py
li = [1, 2, 3]
li = ['a', 'b', 'c']
li = [1, 2, True, 'abc']

matrix = [[1], [2, 3], [4]]
matrix[1][0] = 300
```

- `li = list[:]` or `li = list.copy()` copy of list.
- `li = list(range(3))` creates list `[0,1,2]`.
- `li = list(range(2,5))` creates list `[2,3,4]`.

##### Adding into list
- `list.append(obj)` appends object into list.
- `list.insert(index, obj)` inserts obj into index.
- `list.extend([obj1, obj2, ...])` appends objects.

##### Removing from list
- `list.pop()` pops last item out of list.
- `list.remove(obj)` removes object.
- `list.clear()` removes all.

##### Retriving list items
- `list.index(obj, [start, [stop]])` finds object in list.
- `obj in list` returns True if object is in list.
- `list.count(obj)` occurences of object in list.
- `list.sort()` sorts list.
- `li = sorted(list)` returns sorted copy of list.
- `list.reverse()` reverses list.

##### List slicing
- `list[start:stop:stepover]` creates slice from list. 
```py
[0,1,2,3,4,5][1:5:2]  # [1, 3]
[0,1,2,3,4,5][2:-2]   # [2, 3]
```

##### List unpacking
```py
a,b,c = [1,2,3] # a==1, b==2, c==3

a,b,*other = [1,2,3,4]  # a==1, b==2, c==[3,4]

a,*other,b = [1,2,3,4]  # a==1, other==[2,3], b==4
```

#### Dictionaries
```py
di = {
    'a': 1, 
    'b': 'hello',
    'c': True
}
di['b'] = 200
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