# Updated: Python Data Structures Lab

## Exercise 0: Example

```python
# Exercise 0: Example
#
# Create a list called `example_list` with three elements.
# Use a loop to collect the elements into a new list.
# Return the new list.

def example_list_function():
    example_list = ['element1', 'element2', 'element3']
    collected = []

    for element in example_list:
        collected.append(element)

    return collected

print('Exercise 0:', example_list_function())
```

## Exercise 1: List and Indexing

## Requirements

Inside the function:

1. Create a list named `students` with at least three names.
2. Assign the **second student** (index 1) to a variable named `second_student`.
3. Assign the **last student** to a variable named `last_student`.
4. Return a tuple in this format:

```python
(second_student, last_student)
```

### Function Skeleton

```python
def manage_students():
    # your code here

print('Exercise 1:', manage_students())
```

Expected return type: **tuple**

## Exercise 2: Loop and String Concatenation

## Requirements

Inside the function:

1. Create a tuple named `foods` with three food strings.
2. Create a variable named `meal` and assign it an empty string `""`.
3. Use a `for` loop to concatenate each food into `meal`, separated by a space.
4. Return the final string.

Example return:

```
"pizza tacos sushi"
```

### Function Skeleton

```python
def combine_foods():
    # your code here

print('Exercise 2:', combine_foods())
```

Expected return type: **string**

## Exercise 3: Slicing Tuples

## Requirements

Inside the function:

1. Create a tuple named `foods` with at least four food items.
2. Use slicing (example below) to create a new tuple containing only the last two foods.
3. Return that new tuple.

Example return:

```python
('tacos', 'sushi')
```

### Function Skeleton

```python
def slice_foods():
    # your code here

print('Exercise 3:', slice_foods())
```

Expected return type: **tuple**

## Exercise 4: Dictionaries and String Formatting

## Requirements

Inside the function:

1. Create a dictionary named `home_town` with:
   - city
   - state
   - population

Example:

```python
{
    "city": "New York",
    "state": "NY",
    "population": 8000000
}
```

2. Create a string using f-string formatting in this exact format:

```
"I was born in <city>, <state> - population of <population>"
```

3. Return the formatted string.

### Function Skeleton

```python
def hometown_info():
    # your code here

print('Exercise 4:', hometown_info())
```

Expected return type: **string**

## Exercise 5: Iterating Over Dictionary Items

## Requirements

Inside the function:

1. Re-create the `home_town` dictionary (do not rely on another function).
2. Define an empty list named `home_town_items`.
3. Use a `for` loop to iterate over the dictionary using `.items()`.
4. Append strings in this format to the list:

```
"<key> = <value>"
```

Example:

```python
["city = New York", "state = NY", "population = 8000000"]
```

5. Return the list.

### Function Skeleton

```python
def list_home_town_items():
    # your code here

print('Exercise 5:', list_home_town_items())
```

Expected return type: **list of strings**

## 💡 Mini Example: Tuple Slicing

```python
colors = ('red', 'blue', 'green', 'yellow')

# Get the last two colors
last_two = colors[-2:]

print(last_two)
```

### Output:

```python
('green', 'yellow')
```

---

### What’s Happening?

- `-1` → last item
- `-2` → second-to-last item
- `colors[-2:]` → start at the second-to-last item and go to the end

Here's a visual:

```python
colors = ('red', 'blue', 'green', 'yellow')

# Index positions:
#   0      1       2        3
# red   blue   green   yellow
#  -4     -3      -2       -1

last_two = colors[-2:]
```
