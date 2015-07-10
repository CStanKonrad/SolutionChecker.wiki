You can run SolutionChecker with command line arguments, for example:

    ./check -nocolor -cmpf "diff" -cmpa "-b -B" example
It will replace green OK and red WA with white ones, and compare files with diff.

* `-nocolor` replace green OK and red WA with white ones
* `-cmpf "compare_function_name"` default is cmp/default
