Statements are actions, they do something, and may also return something. Statements are categorized into generic (language-based) statements, Sponge statements and internal statements.

# Generic Statements #
Below is a full list of current generic statements, what they do, and an example of each.  
Any _\*argument\*_ that is italicized and is surrounded by asterisks is optional.

### Absolute ###
**Usage:** abs(number)  
**Returns:** The absolute number.  
**Example:** abs(-1) returns 1  
**Description:** Gets the absolute value for a number.  

### Boolean ###
**Usage:** bool(arg)  
**Returns:** The boolean value.  
**Example:** bool("true") returns true  
**Description:** Gets the boolean value of a literal.  

### Ceil ###
**Usage:** ceil(number)  
**Returns:** The rounded number.  
**Example:** ceil(0.25) returns 1  
**Description:** Rounds a number up to the nearest unit (one).

### Character ###
**Usage:** chr(number)  
**Returns:** The corresponding character.  
**Example:** chr(65) returns A  
**Description:** Gets the character corresponding to its ordinal in the ASCII chart.  

### Contains ###
**Usage:** contains(container [string, array or map], item)  
**Returns:** True if the item is in the container.  
**Example:** contains("hello", "l") returns true, contains({1, 2, 3}, 4) returns false, contains({"key" : "value"}, "otherkey") returns false  
**Description:** Checks if an item is present in a container (which can be a string, array or map).

### Date ###
**Usage:** date(format, _\*unixMillis\*_)  
**Returns:** The formatted date.  
**Example:** date("h:mm a") returns the current 12-hour time.  
**Description:** Gets the absolute value for a number. For more details on formats, see: https://docs.oracle.com/javase/7/docs/api/java/text/SimpleDateFormat.html  

### Decrement ###
**Usage:** --number or number--  
**Returns:**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;--number: The number after its decreased by 1.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;number--: The number before its decreased by 1.  
**Example:** For a variable **number** with the value 2:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;--number returns 1  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;number-- returns 2  
**Description:** Subtracts one from a variable, and returns the value either before, or after the decrement.  

### Ends With ###
**Usage:** endswith(string, sequence)  
**Returns:** True if the string ends with the given sequence.  
**Example:** endswith("hello", "llo") returns true  
**Description:** Checks if a string ends with the given sequence.  

### Find/Index of ###
**Usage:** find(string, sequence)  
**Returns:** The location of the sequence, or -1 if it is not within the string.  
**Example:** find("hello", "he") returns 0  
**Description:** Gets the index of which a given sequence appears in a string.  

### Floor ###
**Usage:** floor(number)  
**Returns:** The rounded number.  
**Example:** floor(0.75) returns 0  
**Description:** Rounds a number down to the nearest unit (one).

### Increment ###
**Usage:** ++number or number++  
**Returns:**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;++number: The number after its increased by 1.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;number++: The number before its increased by 1.  
**Example:** For a variable **number** with the value 2:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;++number returns 3  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;number++ returns 2  
**Description:** Adds one to a variable, and returns the value either before, or after the increment.

### Join ###
**Usage:** join(string, glue, _\*startIndex\*_, _\*endIndex\*_)  
**Returns:** A string containing the contents of an array, glued together by another string.  
**Example:** join({"hello", 5, 2}, ", ") returns "hello, 5, 2"  
**Description:** Joins the contents of an array together by a glue string.  

### Lowercase ###
**Usage:** lowercase(string)  
**Returns:** The string with all its letters in lowercase.  
**Example:** lowercase("HeLlO") returns hello  
**Description:** Converts any uppercase letters into their lowercase counterparts.  

### Millis ###
**Usage:** millis()  
**Returns:** The unix milliseconds (from epoch).  
**Example:** millis() returns the current unix time  
**Description:** Gets the current unix time. For more details, see: https://docs.oracle.com/javase/7/docs/api/java/lang/System.html#currentTimeMillis()

### Number ###
**Usage:** number(arg)  
**Returns:** The number value.  
**Example:** number(5) returns tr5e  
**Description:** Gets the number value of a literal.  

### Ordinal ###
**Usage:** ord(character)  
**Returns:** The ordinal of a character.  
**Example:** ord("A") returns 65  
**Description:** Gets the ordinal of a character, according to the ASCII chart. This is the opposite of character (chr).  

### Random Double ###
**Usage:** randomdouble(_\*Minimum\*_, _\*Maximum\*_)  
**Returns:** A random double (decimal number) from the minimum to the maximum.  
**Example:** randomdouble(5, 10) may return 7.65378  
**Description:** Gets a random decimal number between the two bounds.  

### Random Integer ###
**Usage:** randomint(_\*Minimum\*_, _\*Maximum\*_)  
**Returns:** A random integer (non-decimal number) from the minimum to the maximum.  
**Example:** randomint(5, 10) may return 7  
**Description:** Gets a random non-decimal number between the two bounds.  

### Read File ###
**Usage:** readfile(filepath)  
**Returns:** The contents of the file.  
**Example:** readfile("C:/file.txt") will return the contents of the file file.txt in the C drive  
**Description:** Gets the contents of a file, and returns it in a string.  

### Repeat ###
**Usage:** repeat(something, times)  
**Returns:** Repeats something x number of times.  
**Example:** repeat("b", 5) returns {"b", "b", "b", "b", "b"}  
**Description:** Repeats a string, number, or any data type for as many times as specified and stores it in an array.  

### Replace ###
**Usage:** replace(string, sequence, _\*replacement\*_)  
**Returns:** The string with its replaced sequence.  
**Example:** replace("hello", "l", "p") returns heppo, replace("hello", "l") returns heo  
**Description:** Replaces a sequence in a string with something else, or deletes it entirely if no replacement is specified.  

### Round ###
**Usage:** round(number)  
**Returns:** The rounded number.  
**Example:** round(0.25) returns 0, round(0.75) returns 1
**Description:** Rounds a number 0.5 up to the nearest unit (one).

### Script (not declaration) ###
**Usage:** script(getter)  
**Getters:** line, scriptLine
**Returns:** Something based on the getter.  
**Example:** script("line") will return the line in the script file, script("scriptLine") will return the line of the script.  
**Description:** A statement pertaining to script functionality.

### String ###
**Usage:** string(arg)  
**Returns:** The string value.  
**Example:** string(true) returns "true", string(1) returns "1".  
**Description:** Gets the string value of a literal.  

### Sublist ###
**Usage:** sublist(array, start, _\*end\*_)  
**Returns:** The sub-list.  
**Example:** sublist({1, 2, 3, 4}, 2) returns {2, 3, 4}, sublist({1, 2, 3, 4}, 2, 3) returns {2, 3}  
**Description:** Creates a sub-list from the given bounds of a larger list.  

### Substring ###
**Usage:** substring(string, start, _\*end\*_)  
**Returns:** The sub-string.  
**Example:** substring("1234", 2) returns "234", substring("1234", 2, 3) returns "23"  
**Description:** Creates a sub-string from the given bounds of a larger string.

### Trim ###
**Usage:** trim(string)  
**Returns:** The trimmed string.  
**Example:** trim("    blah blah      ") returns "blah blah"    
**Description:** Removes any leading or trailing whitespace (spaces, tabs or new lines) from a string.     

### Uppercase ###
**Usage:** uppercase(string)  
**Returns:** The string with all its letters in uppercase.  
**Example:** uppercase("HeLlO") returns HELLO  
**Description:** Converts any lowercase letters into their uppercase counterparts.  
  
  
**Statements that do not return anything:**  
### Break ###
**Usage:** break  
**Description:** To be used within a loop (for, while, etc) to exit the loop fully.  
**Example:** 
```
while (true) {
   break
   print("hello")
}
```
Would not return anything.

### Call ###
Documentation needed.

### Continue ###
**Usage:** continue  
**Description:** To be used within a loop (for, while, etc) to move on to the next iteration.  
**Example:** 
```
for (i = 1,5) {
  if (i == 2) {
    continue
  }
  
  print (i)
}
```
Would only return 1 3 4 5 (on separate lines).

### If, Else if, and Else ###
**Usage:**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if (condition) {  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;} else if (condition) {  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;} else {  
**Description**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If: Executes anything within its block only if the condition inside is true (the condition is only checked once)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Else if: To be used after an if statement, if the first if statement (or any else if statements after it) are all false, and the condition inside is true, the code inside will be executed.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Else: If the stream of if and else if statements above it are all false, this will be executed. There can only be one else statement per stream.  
**Examples:**  
```
if (1 == 1) {
  print("First")
} else if (2 == 3) {
  print("Second")
} else if (2 == 2) {
  print("Third")
} else {
  print("Fourth")
}
```

This sequence will ONLY print First.  

```
if (1 == 5) {
  print("First")
} else if (2 == 3) {
  print("Second")
} else if (2 == 2) {
  print("Third")
} else {
  print("Fourth")
}
```

This sequence will ONLY print Third.

### For ###
**Usage:** for (var = min, max, _\*increment\*_) {  
**Description:** Creates a counting loop, in which the code block is executed as long as the variable is within the bounds. The current state of the count is also saved in the variable specified.  
**Example:**
```
for (i=1,10,2) {
   print(i)
}
```

This would print 1 3 5 7 9 on separate lines.  

### For each ###
**Usage:** foreach (variable in array) {  
**Description:** Creates a loop in where the code block will go through all items in an array, setting the value of a variable to each one through each loop.  
**Example:**
```
foreach (item in {"hello", 1, 6}) {
  print (item)
}
```

This would print hello 1 6 on separate lines.

### For K,V (key value) ###
**Usage:** forkv(key, value in map) {  
**Description:** Similar to foreach, except it is used for maps, and both the key and value of the map entry are set to separate variables.  
**Example:**
```
forkv(key, value in {"hello" : 5, "key" : "value"}) {
  print (key + ", " + value)
}
```

This would print hello, 5 key, value on separate lines.  

### Print ###
**Usage:** print(something)  
**Description:** Prints something out to the console.  
**Example:** print("Hello World!") would print Hello World! to the console.  

TODO: Finish statements