Operators are symbols within DS that signify to do something. Operators are either arithmetic or conditional.

# Arithmetic #
Arithmetic operators are ones which complete some sort of arithmetic (adding, subtracting, etc). These are the current arithmetic operators:  

### Addition ###
**Symbol:** +  
**Example:** variable = 5 + 1 + 7  

### Subtraction ###
**Symbol:** -  
**Example:** variable = 5 - 1 - 3  

### Multiplication ###
**Symbol:** \*  
**Example:** variable = 5 * 2 * 3  

### Division ###
**Symbol:** /  
**Example:** variable = 5 / 2  

### Power ###
**Symbol:** ^  
**Example:** variable = 5 ^ 2  

### Root ###
**Symbol:** \`  
**Example:** variable = 125 \` 3  

## Order of Operations ##
DirectScript follows mathematics order of operations: Brackets, Exponents, Division, Multiplication, Addition, Subtraction. For example:   

```
variable = (1 + 2) * 5 + 12 / 3
print(variable)
```

This would print 19, and not 9.

# Conditional #
Conditional operators check some condition, and return a boolean (true or false). They are useful in if, else if, while, etc.

### Equals ###
**Symbol:** ==  
**Description:** Checks if the item on the left is equal to the one on the right.  
**Example:** 5 == 2 would be false, 5 == 5 would be true.  

### Not Equals ###
**Symbol:** !=  
**Description:** Checks if the item on the left is NOT equal to the one on the right.  
**Example:** 5 != 2 would be true, 5 != 5 would be false.  

### Similar ###
**Symbol:** ~  
**Description:** Checks if the item on the left is similar to the one on the right. Similar items do not have to be entirely equal, but may have subtle differences (e.g. cases in strings do not matter)  
**Example:** 5 ~ 2 would be false, "Hello" ~ "hello" would be true, "5" ~ 5 would be true.  

### Dissimilar ###
**Symbol:** !~  
**Description:** Checks if the item on the left is dissimilar to the one on the right.  
**Example:** 5 !~ 2 would be true, "Hello" !~ "hello" would be false, "5" !~ 5 would be false.  

### Less Than ###
**Symbol:** <  
**Description:** Checks if the item on the left is less than the one on the right.  
**Example:** 5 < 2 would be false, 5 < 5 would be false, 5 < 8 would be true.  

### Greater Than ###
**Symbol:** >  
**Description:** Checks if the item on the left is greater than the one on the right.  
**Example:** 5 > 2 would be true, 5 > 5 would be false, 5 > 8 would be false.  

### Less Than or Equal to ###
**Symbol:** <=  
**Description:** Checks if the item on the left is less than, or equal to the one on the right.  
**Example:** 5 <= 2 would be false, 5 <= 5 would be true, 5 <= 8 would be true.  

### Greater Than or Equal to ###
**Symbol:** >=  
**Description:** Checks if the item on the left is greater than, or equal to the one on the right.  
**Example:** 5 >= 2 would be true, 5 >= 5 would be true, 5 >= 8 would be false.  

## Practical Usage ##
Generally, we won't be checking if 5 is equal to 5, because we already know it is. Conditions are more useful when checking variables. You can either check a variable against some known value, or some other variable:   

```
variable = 5
if (variable == 5) {
    print("yay!")
}
```

This would print yay! But still, we know this would happen. Here's an even more practical usage of conditions:  

```
for (i=1,5) {
   if (i == 1) {
      print("This is the first entry: " + i)
   } else {
      print("This is another entry: " + i)
   }
}
```

This would print: This is the first entry: 1, and then This is another entry: 2 3 4 5 (on separate lines).