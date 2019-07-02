## Dup
Formality only allows us to use a term once. One way to use it twice is by using `dup`, which allow us to do duplications efficiently. It takes a boxed value, unboxes it, and makes as many copies as needed. Also, the number of boxes (or layers) containing a number cannot change due to [stratification condition](https://github.com/moonad/formality-core/wiki/Dups-and-Boxes#the-stratification-condition).  

Try this:
```javascript
def square: {x}
  |x * x|

def main:
  (square 3)
```
You get an error ``[ERROR]
Lambda variable `x` used more than once in:
{x} |x * x|``

Let's use `dup` and boxes:
```javascript
def square: {x}
  dup num = x
  |num * num|

def main:
  (square #3)
```
And we get: ``[ERROR]
Duplication variable `num` must always have exactly 1 enclosing box on the body of:
(dup num = x |num * num|)``  
The error is telling that we used a boxed number but forgot to put it back into a box. There are 2 ways of putting it into a box again:  
1. Using a box to contain the number returned in the function
```javascript
def square: {x}
  dup num = x
  #|num * num|
```
2. Using a box on each number before calculating the return, which will return a boxed number
```javascript
def square: {x}
  dup num = x
  |#num * #num|
```

If running the code using `fmc -s main` (show stats) the code will result in 9, a type `Num`. Running it with `fmc -e main` (interpreter and preserves EAL boxes) will result in `#9`, a type !Num, this is, boxed Num. But this will be discussed later, don't worry :D

## Cpy
`cpy` allows to clone a number, creating multiple copies of it:

```javascript
def square: {x}
  cpy x = x
  |x * x|

def main:
  (square 3)
```
