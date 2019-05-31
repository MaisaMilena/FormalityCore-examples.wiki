## Basic elements 
**( )**: function application   
**{ }**: lambdas  
```javascript
def main:
  let id = {x} x
  (id 3)
// output: 3
```
**| |**: used to contain primitive operations as sum (+), division (/), or (|). Operators has no precedence, each operation must be contained by one pair of this symbol.
``` javascript
def main:
  let sum      = {a} {b} |a + b|
  let div      = {a} |a / 5| // integer division
  let isHigher = {a} {b} |a > b|
  (isHigher (sum 9 1) (div 12) )
// 1. execute sum and div, getting the values 10 and 2
// 2. execute (isHigher 10 2) 
// 3. outputs 1 (true), because 10 is greater than 2
```