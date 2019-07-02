A pair is a structure that holds two values. It is written as `|a, b|`.

To access the first element we use `fst pair` and for the second one, `snd pair`:

```javascript
def main:
  let p  = [8, 9]
  let f = fst p
  let s = snd p
  f
// output: 8
```
> See that `fst` and `snd` doesn't need to be contained by parentheses because they are native operators. We only use parentheses to apply a function we created (as the case of doublePair).

Now, let's create a function that receives a pair and return a pair with doubled values.
```javascript
def doublePair: {x}
  let f = fst x
  let s = snd x
  [|f * 2|, |s * 2|]

def main: 
  (doublePair [5, 2])
```

Run it and you will receive an error about using `x` more than once. In the previous example, nothing went wrong because despite defining `f` and `s`, only the `f` value was computed. But now, we need to access both of them simultaneously.

To solve this, we can use `get` keyword! It allows the extraction of the pair elements with a projection to hold its values. Take a look:
```javascript
def doublePair: {x}
  get [f, s] = x
  [|f * 2|, |s * 2|]

def main: 
  (doublePair [5, 2])
// output: [10,4]
```