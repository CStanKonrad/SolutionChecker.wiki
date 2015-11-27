You can run SolutionChecker with command line arguments, for example:

    ./check -nocolor -cmpf "diff" -cmpa "-b -B" example
It will disable color output for geen OK and red WA, and compare files with diff.

* `-nocolor` disable color output for OK, WA and ERR
* `-cmpf "compare_function_name"` default is `-cmpf "cmp/default"`
* `-cmpa` compare function run arguments; default are `-cmpa "-bug"`
* `-oa` open input files in alphabetical order
* `-tn` test name (for example `-tn "test1.in"`); default is `-tn ""`; if test name <> `""`, then only this test will be used
* `-tsf` test super folder; default is `-tsf tasks/`
* `-rpref` run prefix; default is `-rpref "./"`; for example if you want to check python code you can type `-rpref "python2 "` (space bar at the end of the interpreter name is required)
* `-srpref` solution run prefix
* `-grpref` generator run prefix
* `-prpref` pattern run prefix
* `-tf` default is `""`; if you want to check program output from `tasks/task_name_folder/your_folder` type `-tf "your_folder/"`
* `-sf` default is `""`; if you want to use solution from `tasks/task_name_folder/your_folder` type `-sf "your_folder/"`
* `-sn` solution name; default is task name
* `-gen generator_name n` calls generator_name program n times with argument seed
* `-gena "generator args"` arguments sent to generator from command line
* `-gseed` generator seed (for example `-gseed 3`)
* `-gseedt` generator_seed = time(0)
* `-pat` pattern program name; pattern program can be used to generate correct answers for .in tests (for example `-pat pattern.py`
* `-was` wrong answer stop; program will stop checking after first WA
* `-tles` time limit exceeded stop; program will stop checking after first TLE
* `-errs` error stop; program will stop checking after first ERR
* `-ncs` program will stop checking after first (wa or error or tle)
* `-tera` used with `-was`, `-tles`, `-errs`, `-ncs` will ask if you want to stop checking
* `-savwa` when your solution answer is bad SolutionChecker will save it into `input_file_directory/solution.wa/output_file_name.wa`
* `-time` for example `-time 1.08s`; default is `-time ""`; it will kill process after provided time
* `-stal` for example `-stal 1024`, `-stal unlimited`; stack limit in KB
* `-cmd command_file`

