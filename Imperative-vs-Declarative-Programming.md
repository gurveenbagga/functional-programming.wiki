## Imperative Programming

1. This type of programming paradigm describes how the program executes.
2. Focus on control flow and steps to execute a program.
3. Code can be long and complex
3. Eg. Procedural Programming, Object Oriented Programming
4. Languages - Java, C, Python, Ruby

## Declarative Programming

1. This type of programming paradigm describes what the program intends to do.
2. Focus on the output of the program rather than how it is executed.
3. Code is concise, not very detailed, efficient 
3. Eg. Functional Programming
4. SQL, Prolog

## Reference Example
https://github.com/gurveenbagga/functional-programming/blob/master/src/main/java/TotalValuesExample.java

### The Big Gains of Functional-Style Code
1. We avoided explicit mutation or reassignment of variables, which are often sources of bugs and result in code that’s hard to make concurrent. In the imperative version we repeatedly set the totalOfDiscountedPrices variable within the loop. In the functional-style version, there is no explicit muta- tion in our code. Fewer mutations leads to fewer errors in code.
2. The functional version can easily be parallelized. If the computation was time consuming, we can easily run it concurrently for each element in the list. If we parallelized the imperative version, we’d have to worry about concurrent modification of the totalOfDiscountedPrices variable. In the func- tional version we gain access to the variable only after it’s fully baked, which removes the thread-safety concerns.
3. The code is more expressive. Rather than conveying the intent in multiple steps—create an initial dummy value, loop through prices, add discounted values to the variable, and so on—we simply ask the list’s map() method to return another list with discounted values, and sum it.
4. The functional-style version is more concise.
5. The functional-style version is more expressive.
6. The functional-style version is more intuitive.





