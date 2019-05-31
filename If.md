It is a function that receives 2 arguments: a condition (evaluating 1 or 0) and a pair (branch for options in case 1 and case 0).
`If` is written as `if n p`, where n == 1 evaluates to `fst p`, else, evaluates to `snd p`.

`if`, `then:` and `else:` and be written in the same line or different ones.     
For example:
```javascript
def higher: {a} {b} 
  if |a > b|
    then: "first element is higher"
    else: "second element is higher"
```

```javascript
def main:
  let cond = then: "true" else: "false"
  cond
// output: ["true","false"]
```