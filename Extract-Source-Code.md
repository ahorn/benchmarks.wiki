When benchmarks are built from an existing project, it is desirable to only include relevant source code.

For this, gcc could be helpful.

`gcc -M -MF build.info` 

This command returns a list of source code files which we required during the compilation.

See also:

* [-M option](http://gcc.gnu.org/onlinedocs/gcc-4.7.2/gcc/Preprocessor-Options.html#index-M-926)
* [-MF option](http://gcc.gnu.org/onlinedocs/gcc-4.7.2/gcc/Preprocessor-Options.html#index-MM-929)

When this list of files is long, it could be infeasible to look at them individually. Of course, GCC's -E option could coalesce all these files into a single one. However, the result is often unreadable because all macros are inlined. In contrast, CBMC's goto-instrument command has a --dump-c option which gives more readable results:

`goto-cc ${SRC} -o gtcc.out`

`goto-instrument --dump-c ./gtcc.out path/to/dump.c`