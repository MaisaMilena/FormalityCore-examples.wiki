# Using Formality Core with examples

Let's take a look into [Formality Core](https://github.com/moonad/formality-core) making some simple exercises.
A more deep explanation about the language can be found in [Formality Core Wiki](https://github.com/moonad/formality-core/wiki).

## How to use Formality Core
1. You must have [`npm`](https://www.npmjs.com/get-npm) installed
2. On Terminal run `npm i -g formality-core`
3. Check its installation running `fmc`

FormalityCore functions can be accessed by any other `.fmc` file in the same folder, it works like every file `import` the others. Despite this, only 1 `def main` will be executed and it'll be the last one found by the compiler. If you want different executions on `main`, separate the files on different folders.

## Running Formality Core code
On Terminal, go to the directory where Formality file is. To simply run the code, you can use `fmc main`.  
To see other running options, open the Terminal and type "fmc". You should be able to see a lot of options.
For now, let's pay attention to two of them: 
1. shows stats: `fmc -s main`
2. use an interpreter and preserves EAL boxes: `fmc -e main`

The first one, shows the code output, the number o rewrites in the Interaction Combinators Network (inet) and the number of passes. The inet removes boxed values on runtime (we will talk about this later), so sometimes [it may fail](https://www.reddit.com/r/haskell/comments/bp55ua/new_tool_for_exploring_optimal_reductions/enr3d42/), showing a wrong value. The second one, don't use inet and you can trust it's value.  
We recommend first running the code with `fmc -s main` and then checking its value with `fmc -e main`.
