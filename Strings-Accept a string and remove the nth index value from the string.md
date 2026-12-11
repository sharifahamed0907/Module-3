# Module-3
# 🧹 Strings-Remove Nth Index Character from a String

## 🎯 Aim
To write a Python program that accepts a string and removes the character at a specified index.

## 🧠 Algorithm
1. Define a function named `remove` that takes the input string as an argument.
2. Read the index `n` from the user input.
3. Initialize an empty string `a` to store the new string.
4. Iterate over each index of the string using a `for` loop.
5. Check if the current index `i` is not equal to `n`.
6. If `i != n`, append the character at index `i` to string `a`.
7. After the loop, return the modified string `a`.
8. Print the final result.

## 💻 Program
```
# Define a function named remove that takes the input string as an argument
def remove(text):
    # Read the index n from the user input
    n = int(input("Enter the index of the character to remove: "))
    
    # Initialize an empty string a to store the new string
    a = ""
    
    # Iterate over each index of the string using a for loop
    for i in range(len(text)):
        # Check if the current index i is not equal to n
        if i != n:
            # Append the character at index i to string a
            a += text[i]
            
    # Return the modified string a
    return a

# Accept the input string from the user
user_string = input("Enter a string: ")

# Call the function and print the final result
result = remove(user_string)
print("Modified string:", result)
```

## Output
```
Enter a string: Python
Enter the index of the character to remove: 2
Modified string: Pyhon
```

## Result
Thus a Python program has been created that accepts a string and removes the character at a specified index.
