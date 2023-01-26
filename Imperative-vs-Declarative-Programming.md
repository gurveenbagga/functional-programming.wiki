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


### NOTE:
We write iterations all the time to process a list of objects and to work with sets and maps. The iterators we’re used to in Java are familiar and primitive, but not simple. Not only do they take a few lines of code to work with; they’re also quite hard to compose.
How do we iterate and print each element in a collection? We could use a for loop. How do we select some elements from a collection? With the same for loop, but some extra mutable variables have to step in to support the opera- tion. Now after selecting the values, how do we reduce the results to a single value, such as a minimum, a maximum, or an average? More looping, more mutable variables.
Why Code in the Functional Style?
  
That’s like having a jack-of-all-iterations, but a master of none. Java now provides specialized internal iterators for various operations: one to simply loop, one to map data values, one to filter out select values, one to reduce, and several convenience functions to pick the min, the max, the average, and so on. In addition, these operations nicely compose so we can combine a variety of them to implement the business logic with greater ease and less code.




