In the following I'm assuming you are building using GCC and profiling using
gprof.

1. Build with profiling support:
   make -j8 CXXFLAGS="-O2 -pg -finline-limit=4" LINKFLAGS="-pg"

   Note that most likely you do *not* want to build whatever decision procedure
   you use (MiniSat, Boolector) with profiling support as we don't care much
   about the details of that at this point. So just use the existing builds of
   the decision procedure.

2. Run your benchmarks; if you do intend to run several instances in parallel,
   please be aware that each run, by default, generates a file "gmon.out". These
   will clash if running multiple instances in the same directory, which can be
   worked around by setting GMON_OUT_PREFIX to some non-empty value, in which
   case a name is constructed from $GMON_OUT_PREFIX and each process' PID.

2. Collect all data in a single profile:
   gprof --sum your/build/of/cbmc `find ../ -name "gmon.out"`

   with the path to your build to be adjusted and also the "find" command.

3. Turn the summary profile into text:
   gprof your/build/of/cbmc gmon.sum > full.profile