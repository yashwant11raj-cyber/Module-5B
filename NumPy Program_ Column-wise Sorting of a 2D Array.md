# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim

To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program

```
import numpy as np

rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns: "))

print("Enter the elements row-wise:")
elements = []
for i in range(rows):
    row = list(map(int, input().split()))
    elements.append(row)

arr = np.array(elements)
sorted_arr = np.sort(arr, axis=0)

print("\nOriginal Array:\n", arr)
print("\nColumn-wise Sorted Array:\n", sorted_arr)
```

## Sample Output

```
Enter number of rows: 2
Enter number of columns: 3
Enter the elements row-wise:
30 10 20
15 40 5

Original Array:
 [[30 10 20]
 [15 40  5]]

Column-wise Sorted Array:
 [[15 10  5]
 [30 40 20]]
```

## Result

Thus, the NumPy program to sort the elements in each column of a 2D array in ascending order was written, executed, and verified successfully.
