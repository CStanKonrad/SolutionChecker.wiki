Welcome to the SolutionChecker wiki!
___
**How to use SolutionChecker**

1. Open your linux terminal in SolutionChecker directory.
2. Type `./COMPILE.sh`, if it doesn't work you probably need to type `chmod +x COMPILE.sh` before typing `./COMPILE.sh`.
3. Example task is to read string of characters and write them in reversed order. You can check this solution by typing `./check example`, if it doesn't work you need to type `chmod +x check tasks/example/example cmp/default`
4. `./check solution_name` = SolutionChecker opens directory `tasks/solution_name/` and looks for all files with suffix `.in` for all of them SolutionChecker runs `run_prefixsolution_name < found_file.in > tmp/tested.out` and `cmp_function_name cmp_function_arguments tasks/solution_name/found_file.out tmp/tested.out` if compare function returns 0 writes OK else WA.
5. In `settings.txt` each line represents one argument string, for example to enable checking with diff you can type:  
`-cmpf`  
`diff`  
`-cmpa`  
`-b -B`  
to start your solution from check folder you can type:  
`-sf`  
`../../`  