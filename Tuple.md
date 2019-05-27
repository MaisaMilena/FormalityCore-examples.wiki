Working on a code that uses a lot of boxes and `dup` can become complex, so is a good practice to avoid using them unnecessarily. A good option over `dup` is `cpy`, that applied to a number, return a `pair` of copies. For example, if you want 4 copies of `1` you will need to do something like:
```javascript
def copy4: [x]
  get &(aux1, aux2) = cpy x
  get &(aux3, aux4) = cpy aux2
  get &(aux5, aux6) = cpy aux4
  &(&(aux1, aux3), &(aux5, aux6))

def main:
  (copy4 1) 
// Outputs: &(&(1,1),&(1,1))
```
See that using `pair` to work with more than 2 values can become hard to read and manipulate. Luckily, this situation can be held by `tuple`. In a `tuple` the values are pre-defined to be used as parameters on some function. Check this example:
```javascript
def main:
  let pair = &(1,2)
  get &(a,b) = pair
  a
```
Becomes: 
```javascript
def main:
  let pair = [t] (t 1 2)
  (pair [a] [b]
    a
  )
```

A tuple only holds a known number of values, so, if we want to make 3 or 4 copies of an element, we can do auxiliar functions as:
```javascript
def cpy3: [x]
  get &(c1, c2) = cpy x
  get &(c3, c4) = cpy c2
  [t] (t c1 c3 c4)
```
```javascript
def cpy4: [x]
  get &(c1, c2) = cpy x
  get &(c3, c4) = cpy c2
  get &(c5, c6) = cpy c4
  [t] (t c1 c3 c5 c6)
```
Then, we can use the values as:
```javascript
def main: 
  (cpy4 5 [a] [b] [c] [d]
    {{{a + b} + c} + d} 
  )  
```