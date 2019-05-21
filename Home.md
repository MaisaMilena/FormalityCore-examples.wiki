# Using Formality Core with examples

Let's take a look into [Formality Core](https://github.com/moonad/formality-core) making some simple exercises.
A more deep explanation about the language can be found in [Formality Core Wiki](https://github.com/moonad/formality-core/wiki).

## How to use Formality Core
1. You must have `npm` installed
2. On Terminal run `npm i -g formality-core`
3. Check its installation running `fmc`

**To run FormalityCode files (`.fmc`), be sure to have only one `.fmc` per folder. This is a Formality restriction.** 
> Obs: code comments are not working properly on Formality Core. Before run the code, delete the comments 

## Basic elements 
**( )**: function application   
**[ ]**: lambdas  
``` 
def main:
  let id = [x] x
  (id 3)
// output: 3
```
**{ }**: used to contain primitive operations as sum (+), division (/), or (|)  
``` 
def main:
  let sum      = [a] [b] {a + b}
  let div      = [a] {a / 5} // integer division
  let isHigher = [a] [b] {a > b}
  (isHigher (sum 9 1) (div 12) )
// 1. execute sum and div, getting the values 10 and 2
// 2. execute (isHigher 10 2) 
// 3. outputs 1 (true), because 10 is greater than 2
```