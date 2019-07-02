Tuples may look like an "array of parameters" since it has the values that will be applied to some other function. Let's check some simple use cases to manipulate `tuples`.  
Given the tuple:
```javascript
def main:
  let tup = {t} (t 1 2 3 4) 
```
1. Build a function to return it first element.
```javascript
def firstEle: {t}
  (t {a} {b} {c} {d} a)
```
The return of `firstEle` says something like "given a tuple `t` with 4 pre-defined parameters, return only the value of `a`". It will work for any single return.
Now suppose we want to return the 2 initial values. We start with something like this:
```javascript
def firstsEle: {t}
  (t {a} {b} {c} {d} (a b))
```
This will output `(1 2)` if we evaluate it with the interpreter (`fmc main`, `fmc -u main`, `fmc -b main`), we have `1` and `2`, that's "right", but when reading the output it means "one applied to two", and that doesn't make any sense. We can't work with these values anymore since they mean nothing.   

The correct approach would be to return a `pair`, `[1, 2]` or a `tuple`, `{t} (t 1 2)` in case of using this return as a parameter for another function.
> Remember to check values on the interpreter and the interaction nets, as they may diverge. Using the interaction nets (`fmc -l main`) we would have the output as `1`, that is different from `(1,2)` on the interpreter meaning that something is wrong.

One of the correct approaches:
```javascript
def firstsEle: {t}
  (t {a} {b} {c} {d} [a, b])
// output on the interpreter : [1,2]
// output on interaction nets: [1,2]
```

**Challenge**:
Using `firstEle` returning a tuple with 2 elements, get the first one.

-----
Now, let's inverse the order of the tuple. Do you have any idea on how to do it?  
First, start thinking on how to return the tuple itself, as an identity function. You'll get something like this:
```javascript
def identity: {t}
  (t {a} {b} {c} {d}
    {t} (t a b c d)
  )
```
To invert its order, just inverse the order when passing the parameters!
 ```javascript
def inverse: {t}
  (t {a} {b} {c} {d}
    {t} (t d c b a)
  )
```