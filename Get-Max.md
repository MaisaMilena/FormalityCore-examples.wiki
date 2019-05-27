Let's work on getting the biggest number on a tuple of 2 elements.
```javascript
def max: [t]
  (t [a] [b] 
   if {a > b}
   then: a
   else: b
  )

def main:
  let tup = [t] (t 9 8)
  (max tup)
```
As you may guess, we receive an error about using a variable twice in `max`. Think about the alternatives.
Let's try using `cpy`:
```javascript
def max: [t]
  (t [a] [b]
   get &(a1, a2) = cpy a 
   get &(b1, b2) = cpy b
   if {a1 > b1}
   then: a2
   else: b2
  )
```
Run it to see that it will work as we wished it to.  
Another alternative and more "functional" is to think about how `True` and `False` syntax works in functional programming:
```
def True: [true] [false] [true]
def False: [true] [false] [false]
``` 
We can read `True` as "a function of 2 arguments which returns the first one", and `False` return the second.
Now think about this: `max` receives 2 arguments, look which is bigger and return it. That's similar, don't you think? Let's try this approach: 
```javascript
def max: [t]
  (t [a] [b] 
   if {a > b}
   then: [m] [n] (m) 
   else: [m] [n] (n)
  )

def main:
  let tup = [t] (t 9 8)
  (max tup)
```
The logic is right, since it catch that `9 > 8` printing `[m] [n] (m)`. But we wish a number, not a lambda. How to get the number `9` as the output?  
When we use `if {a + b}` we are "consuming" the parameters, so it has only a lambda to output. To return a value,  lambda needs to be applied to something and we are not doing this.
The way to get a value from `if` clause is using it as an application. To better understand this, check how `True` and `False` are used to match values in [Formality-Core wiki](https://github.com/moonad/formality-core/wiki/Datatypes#scott-encoding).

To get a return from `if` inside `max` we will need to use the parameters more than once: to apply the function and to check which of them is bigger. We need to duplicate it, and since we are not working with `boxes`, we don't need `dup`. Let's copy with `cpy`:

```javascript
def max: [t]
  (t [a] [b] 
   get &(a1, a2) = cpy a 
   get &(b1, b2) = cpy b 

   let bigger = 
    if {a1 > b1}
    then: [m] [n] (m)
    else: [m] [n] (n)

   (bigger a2 b2)
  )

def main:
  let tup = [t] (t 9 8)
  (max tup)
```
And it outputs `9`! 