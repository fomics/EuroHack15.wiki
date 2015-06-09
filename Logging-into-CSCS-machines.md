## Programming Environment for EuroHack15

Your account will be given to you either by the project lead or one of the project mentors in late May.

### Accessing CSCS systems - the front end node Ela

You will be given a EuroHack account with a username of the form hckXX (for some number XX) and
a password. The account is valid until July 17, 2015.

In order to gain access to CSCS systems you need to first access our front-end machine Ela which is
accessible as ela.cscs.ch.
Access Ela by means of ssh as follows:

`ssh -Y hckXX@ela.cscs.ch`

### Accessing CSCS systems - Piz Daint

The machine that we will use is called Piz Daint. Piz Daint consists of the main supercomputer and a
set of front-end nodes which you would typically access for compilation, batch job submission, file
transfers and use of performance tools. The front end nodes are accessible as daint.cscs.ch and
you can access these as:

`ssh -Y daint`

We wish to avoid the need to use batch submission scripts and therefore we need to access the
internal login nodes of Piz Daint directly. The internal nodes are named as daint01, daint02 and
daint03 and from Ela you can access these as:

`ssh -Y daintYY`

where YY is one of 01, 02 or 03.

### Default Environment on Daint

Having logged in to Daint, you will have a default basic environment and directories in 3 file systems
which you can access as $HOME, $PROJECT and $SCRATCH. Note that only $SCRATCH is
available on the compute nodes, however, it is volatile, and might be scrubbed if files are inactive for
long periods of time.

CSCS uses the module command to change your programming environment.
If you issue the command `module list` you will see your currently loaded modules. If you issue the command `module avail` you see all of the available modules that you can load.  If you want to load a module then issue the command `module load <modulename>` for some <modulename>, for example,

`module load scalasca`

For a simple description of what a module provides use `module help <modulename>`

###Compilation Environment

In order to compile codes you will need to select a programming environment for a specific compiler.
Available compilers on Daint are the Cray compiler, Intel and GNU and these are loaded using the
module names as shown in the following table.

* Cray `PrgEnv-cray`
* PGI `PrgEnv-pgi`
* Intel `PrgEnv-intel`
* GNU `PrgEnv-gnu`

The compiler programming environments on the Cray XC30 provides convenient wrappers that you
can use for compilation, and these wrappers ensure that any libraries and header files that you have
loaded through the module command are included or linked automatically.
The wrapper command for Fortran codes is `ftn`
The wrapper command for C++ codes is `CC`
The wrapper command for C codes is `cc`
You just need to use these wrappers and they will take care of adding the include paths and linking
the libraries. You may need to load additional modules, and then the wrappers will again take care of
adding the correct paths.
You will just need to compile an executable from a single source file as in this example for a Fortran
code:

