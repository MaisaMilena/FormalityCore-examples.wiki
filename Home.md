# Using Formality Core with examples

Let's take a look into [Formality Core](https://github.com/moonad/formality-core) making some simple exercises.
A more deep explanation about the language can be found in [Formality Core Wiki](https://github.com/moonad/formality-core/wiki).

## How to use Formality Core
1. You must have `npm` installed
2. On Terminal run `npm i -g formality-core`
3. Check its installation running `fmc`

**To run FormalityCode files (`.fmc`), be sure to have only one `.fmc` per folder. This is a Formality restriction.** 
> Obs: code comments are not working properly on Formality Core. Before run the code, delete the comments 

## Running Formality Core code
To simply run the code you can run `fmc main`.  
To see other running options, open the Terminal and type "fmc". You should be able to see a lot of options.
For now, let's take attention to two of them: 
1. shows stats: `fmc -s main`
2. use an interpreter and preserves EAL boxes: `fmc -e main`

The first one, shows the code output, the number o rewrites in the Interaction Combinators Network (inet) and the number of passes. The inet removes boxed values on runtime (we will talk about this later), so sometimes [it may fail](https://www.reddit.com/r/haskell/comments/bp55ua/new_tool_for_exploring_optimal_reductions/enr3d42/), showing a wrong value. The second one, don't use inet and you can trust it's value.  
We recommend first running the code with `fmc -s main` and then checking its value with `fmc -e main`.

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