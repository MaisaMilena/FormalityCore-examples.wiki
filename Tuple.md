Working on a code that uses a lot of boxes and `dup` can become complex, so is a good practice to avoid using them unnecessarily. A good option over `dup` is `cpy`, that applied to a number, return a `pair` of copies. The problem is that `cpy` only holds 2 copies, what if we want a lot more? Then we can use a `tuple`. The idea is similar to using a `pair` but a `tuple` can hold as many pre-fixed numbers of values as needed. Check this example:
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

