Let's build a simple example where we have to print a category depending on age.
```javascript
def isTeenager: [x]
  {{x < 18} | {x == 18}}

def isAdult: [x]
  {x < 60}

def getCategory: [x]
  if (isTeenager x) 
  then: "boring teenager" 
  else: 
    if (isAdult x) 
    then: "cool adult"
    else: "respect the elder"

def main: 
  (getCategory 10)
```
Now run the code and see what happens. Yeah, we are using `x` twice in `getCategory`, so a duplication is needed ([read more](https://github.com/MaisaMilena/FormalityCore-examples/wiki/Duplication)).
1. We need to use `dup`, which only works on boxed elements
2. To be able to duplicate `x` in `getCategory`, we need to pass a `boxed number` as parameter and then also return a boxed value.
3. Where should we put the box in `getCategory`?
```javascript
def isTeenager: [x]
  {x < 18}

def isAdult: [x]
  {x < 60}

def getCategory: [x]
  dup age = x 
  if (isTeenager age) 
  then: "boring teenager" 
  else: 
    if (isAdult age) 
    then: "cool adult"
    else: "respect the elder"

def main: 
  (getCategory #10)
```
If we box `age` like `if (isTeenager #age)`, then we will won't be able to use `isAdult`, since we are passing a boxed value (`#age`) and the primitive operator `<` requires a number (`age`).

