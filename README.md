# Smart List Filter & Rebuilder

## Student Details

**Register Number:** 646
**Personalization Used:** Option A – Register Number Logic

---

## Problem Description

This program processes a mixed list containing numbers and strings. It separates them into two different lists using a `for` loop and conditional statements, then applies a personalized rule based on the register number.

---

## Logic Used

* Each element in the list is checked one by one.
* If the element is `"python"` or `"loop"` → it is stored in the string list.
* Otherwise → it is stored in the number list.
* Counters track how many numbers and strings are present.
* Since the last digit of register number **646 is even**, the **number list is reversed**.

---

## Concepts Used

* Lists
* For loop
* Conditional statements
* Basic arithmetic operator (%)

---

## Input

```
data = [10, "python", 25, "loop", 45]
```

---

## Output

```
Numbers list: [45, 25, 10]
Strings list: ['python', 'loop']
Total numbers: 3
Total strings: 2
```

---

## Program Code

```python
roll_no = 646
data = [10, "python", 25, "loop", 45]
nums = []
words = []
num_count = 0
str_count = 0
for x in data:
    if x == "python" or x == "loop":
        words.append(x)
        str_count = str_count + 1
    else:
        nums.append(x)
        num_count = num_count + 1
if roll_no % 2 == 0:
    temp = []
    for i in range(len(nums)-1, -1, -1):
        temp.append(nums[i])
    nums = temp
    
print("Numbers list:", nums)
print("Strings list:", words)
print("Total numbers:", num_count)
print("Total strings:", str_count)
```

---

## Conclusion

The program successfully separates mixed data into two lists and applies personalized logic based on register number. It demonstrates understanding of loops, lists, and conditions without using advanced functions.

---
