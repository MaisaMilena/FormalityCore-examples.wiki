A pair is a structure that holds two values. It is written as `&(a, b)`.

To access the first element we use `fst pair` and the second one, `snd pair`:

```
def main:
  let p  = &(8, 9)
  let f = fst p
  let s = snd p
  f
// output: 8
```
Now, let's create a function that receives a `pair` and return a `pair` with doubled values.
