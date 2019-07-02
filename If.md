`If` is a binary operation that receives a condition (evaluating 1 or 0), a `pair` (branch for options in case 1 and case 0) and returns one of the elements in `pair`.
`If` is written as `if n p`, where n == 1 evaluates to `fst p`, else, evaluates to `snd p`.

`if`, `then:` and `else:` can be written in the same line or different ones.     
For example:
```javascript
def higher: {a} {b} 
  if |a > b|
    then: "the first element is higher"
    else: "second element is higher"
```

Or even:
```javascript
def main:
  let cond = {a b} if |a > b| ["true", "false"]
  (cond 3 5)
  // output: "false"
```