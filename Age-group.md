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
Now run the code and see what happens. Yeah, we are using `x` twice in `getCategory`, so we need to copy it.
One option would be to use `dup`, but it needs boxes. This would lead us to [unnecessary complexity](https://gist.github.com/MaisaMilena/cd7e76a9f27fc43ed99c95e7ee024c9e). As we are just working with numbers, a better option is to use `cpy`.

Easy, right? Now assume that a teenager is someone with age less than or equal to 17. Can you modify the program only using `cpy`?

I hope you got a code as:
```javascript
def isTeenager: {x}
  cpy x = x
  ||x < 17| | |x == 17||
...
```


 