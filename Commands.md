You can run SolutionChecker with command line arguments, for example:

    ./check -nocolor -cmpf "diff" -cmpa "-b -B" example
It will disable color output for geen OK and red WA, and compare files with diff.

* `-nocolor` disable color output for OK and WA
* `-cmpf "compare_function_name"` default is `-cmpf "cmp/default"`
* `-cmpa` compare function run arguments; default are `-cmpa "-bug"`
* `-oa` open input files in alphabetical order
* `-rpref` run prefix; default is `-rpref "./"`; for example if you want to check python code you can type `-rpref "python2 "` (space bar at the end of the interpreter name is required)
* `-f` to set subfolder of task_name_folder for checking; default is `""`; if you want to check program output from tasts/task_name_folder/your_folder type `-f "your_folder/"`
* `-was` wrong answer stop; program will stop checking after first WA 
