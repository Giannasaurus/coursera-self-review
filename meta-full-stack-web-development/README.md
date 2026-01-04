# Meta Full Stack Web Development

### Practicing with functions
> To code a function with a loop inside of it, first declare the function with the `function` keyword, then the function name. <br>
Ex. `function letterFinder() {}` <br>
Do not forget the pair of parentheses after the function name-- this is where we define parameters. Also a pair of curly braces where the body of our function lives. <br>
Inside the body of the function (within the curly braces), we declare a `for loop` with the `for()` block which takes 3 arguments: The initial value, the exit condition, and then the increment. <br>
Ex. `for (let i = 0; i < word.length; i++) { }`

### Creating arrays and objects
> To create an array, use the array literal syntax `[ ]` and assign it to a variable. <br>
Ex. `let clothes = [ ] <-- empty array` <br>
To create an object, use the object literal syntax `{ }` and assign it to a variable. <br>
Ex. `let favCar = { } <-- empty object`

### Error prevention
> To prevent errors, we use a `try-catch` block accompanied by a `throw new Error()` instance in the `try` block. The error in the try block will be caught by the catch block, which takes one parameter, the error. With the error you can log it to console or something

### Defensive programming
> To code a function declaration, write the `function` keyword followed by the function name, then open-close parentheses, then open-close curly parentheses for the function body. <br>
Ex. `function myFunc() { }` <br>
DEFENSIVELY (i forgor 💀): <br>
Write conditions in a `if-else` statement before it moves on to the actual function logic (guard condition) so we can filter out inputs. <br>
Ex.
> ```javascript
> function letterFinder(word, match) {
>   if (condition1 && condition2) {
>       // function logic
>   } else {
>       // if conditions not satisfied
>   }
> }
> ```