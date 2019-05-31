Let's build a simple example where we have to print a category depending on age.
```javascript
def isTeenager: {x}
  |x < 18|

def isAdult: {x}
  |x < 60|

def getCategory: {x}
  if (isTeenager x) 
  then: "boring teenager" 
  else: 
    if (isAdult x) 
    then: "cool adult"
    else: "respect the elder"

def main: 
  (getCategory 15)
```
Now run the code and see what happens. Yeah, we are using `x` twice in `getCategory`, so duplication is needed ([read more](https://github.com/MaisaMilena/FormalityCore-examples/wiki/Duplication)).
1. We need to use `dup`, which only works on boxed elements
2. To be able to duplicate `x` in `getCategory`, we need a `boxed number` as a parameter
3. We are passing a boxed number to `getCategory`, unboxing it with `dup` and we should box it again before return (read more about [Stratification Condition](https://github.com/moonad/formality-core/wiki/Dups-and-Boxes#the-stratification-condition)). As we should box any return, the best place to put the `#` if before `if`.
```javascript
def isTeenager: {x}
  |x < 18|

def isAdult: {x}
  |x < 60|

def getCategory: {x}
  dup age = x 
  #if (isTeenager age) 
  then: "boring teenager" 
  else: 
    if (isAdult age) 
    then: "cool adult"
    else: "respect the elder"

def main: 
  (getCategory #15)
```
Easy, right? Now assume that a teenager is someone with age less than or equal to 17. You have to work only with unboxed values to do it, that is, you can't use `dup`. How you are going to fix it?  
You have 3 options:
1. Add 1 more parameter in `isTeenager`
```javascript
def isTeenager: {x} {y}
  ||x < 17| | |y == 17||
...
#if (isTeenager age age)
...
```
2. Using a `pair`
```javascript
def isTeenager: {x} 
  get [aux1, aux2] = x
  ||aux1 < 17| | |aux2 == 17||
...
#if (isTeenager [age, age]) 
...
```
3. Use `cpy` which can be used to copy numbers. Given a number `n`, returns `&(n, n)`, a `pair` with two copies of the element.
```javascript
def isTeenager: {x} 
  get [aux1, aux2] = cpy x
  ||aux1 < 17} | |aux2 == 17||
...
#if (isTeenager age) 
...
```