Usage: compiler.py <input_file> [compiler_options]

compiler_options:
--registers n --- use at most n registers, putting other variables on the stack
--debug=True/False --- produce a log file
--f[flag] or --fno[flag] --- enable/disable the following:
move-biasing
tail-calls
lcse