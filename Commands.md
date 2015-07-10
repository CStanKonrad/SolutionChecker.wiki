You can run SolutionChecker with command line arguments, for example:

    ./check -nocolor -cmpf "diff" -cmpa "-b -B" example
It will disable color output for geen OK and red WA, and compare files with diff.

* `-nocolor` disable color output for OK and WA
* `-cmpf "compare_function_name"` default is cmp/default
