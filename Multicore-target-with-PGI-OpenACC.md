The PGI 15.7 compiler installed at the hackathon has a feature to generate parallel multicore code from OpenACC directives.  This is not available for general release, and is at alpha-level (not well-tested) quality.  The relevant command line flags are:

    -VH15.7 -ta=multicore -Minfo=accel -Mframe

The -VH15.7 flag selects the Hackathon 15.7 release, as described on [[Compiling with Latest Compilers]].

The -ta=multicore flag tells the compiler to interpret the OpenACC compute directives and generate parallel multicore code.  It generates similar code that it would for OpenMP directives.  It current has only a simple parallel schedule (only the outermost gang loop is parallelized) and while auto-vectorization is enabled (with -O2 or -fast), no OpenACC 'loop vector' clauses are honored.  Loop collapsing is also currently disabled.

The -Minfo=accel flag works as before.

The -Mframe flag is required for the 15.7 release, but will not be necessary in later releases.  If -Mframe flag must follow any optimization flag like -O2 or -fast.

Example:

    % pgcc -ta=multicore -Minfo=accel -Mframe test-managed.c  -VH15.7
    main:
         15, Generating Multicore code
             16, #pragma acc loop gang

Here, the compiler is running the loop at line 16 across gangs, which are essentially mapped to OpenMP threads.

If you want to use this feature after the hackathon and you have a PGI 15.7 installation, you can request access to this feature from PGI.  It requires a small modification to the installation to enable it.  We expect to include this feature for general release before the end of the year.