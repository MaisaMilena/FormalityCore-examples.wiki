Given the tuple:
```javascript
def main:
  let tup = [t] (t 1 2 3 4) 
```
Let's define 3 auxiliary functions to get the first value, the last and inverted order.
```javascript
def inverse: [t]
  (t [a] [b] [c] [d]
    [t] (t d c b a)
  )

def lastEle: [t]
  (t [a] [b] [c] [d] d)

def firstEle: [t]
  (t [a] [b] [c] [d] a)
```

`firstEle` and `lastEle` work without returning a new tuple because we are returning only 1 value. Suppose we want to take the first two elements, something like this:
```javascript
def firstsEle: [t]
  (t [a] [b] [c] [d] (a b))
```
This will output `(1 2)`, we have `1` and `2`, that's "right", but when reading the output it means "one applied to two", and that doesn't make any sense. We can't work with these values anymore since they mean nothing. The correct approach would be return a `pair`, `&(1, 1)` or a `tuple`, `[t] (t 1 2)`.