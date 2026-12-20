## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
```
dict1 = {'a': 10, 'b': 20, 'c': 30}
dict2 = {'c': 40, 'd': 50}


def merge(d1, d2):
    return {**d1, **d2}


result = merge(dict1, dict2)
print(result)
```

## Output
<img width="875" height="303" alt="image" src="https://github.com/user-attachments/assets/5674fa77-eeea-475a-aefa-33819f463c81" />

## Result
This the python program is executed successfully.
