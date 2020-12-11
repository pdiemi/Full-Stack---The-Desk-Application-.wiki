**Task:** Fix bugs of the Application

**Developer:** Diemi Pham

**Date:** 11 Dec 2020

For this task, the developer was given the boilerplate code and asked to complete it by fixing the bugs. The boilerplate code was download from [Simplilearn-EDU git repository](https://github.com/Simplilearn-Edu/Full-Stack---The-Desk-Application-.git). 

**The bugs needed to be fixed were:**
- Add the missing source code to the application based on searching technique.
- Write source code for sorting the predefined array and ensure the functionality of the application.

**Steps taken to fix the bugs:**
- Since the project used `ArrayList` collection, the developer also used predefined collection methods to fix the bugs
- Ran the program and noticed bugged behaviors
- For searching bug:
     + Found the appropriate comments to code for the searching technique, method `searchExpenses()`
     + Fixed the variable typo, changed "`leng`" to "`length`"
     + Added code for taking search value from user
     + Added code for searching technique, used methods `ArrayList.contains()` and `ArrayList.indexOf()` to search for the user's input and show the user either index of the search value or the value was not found
- For sorting bug:
     + Found the appropriate comments to code for sorting the predefined array, method `sortExpenses()`
     + Fixed the variable typo, changed "`arrlength`" to "`arrLength`"
     + Added code for sorting technique using `Collections.sort()` and print out the sorted array
- Final ran the program to make sure all documented bugs are fixed
