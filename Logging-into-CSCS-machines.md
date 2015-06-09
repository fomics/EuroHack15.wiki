### Programming Environment for EuroHack15

Your account will be given to you either by the project lead or one of the project mentors in late May.

## Accessing CSCS systems - the front end node Ela

You will be given a EuroHack account with a username of the form hckXX (for some number XX) and
a password. The account is valid until July 17, 2015.

In order to gain access to CSCS systems you need to first access our front-end machine Ela which is
accessible as ela.cscs.ch.
Access Ela by means of ssh as follows:

   ssh -Y hckXX@ela.cscs.ch

## Accessing CSCS systems - Piz Daint

The machine that we will use is called Piz Daint. Piz Daint consists of the main supercomputer and a
set of front-end nodes which you would typically access for compilation, batch job submission, file
transfers and use of performance tools. The front end nodes are accessible as daint.cscs.ch and
you can access these as:

   ssh -Y daint

We wish to avoid the need to use batch submission scripts and therefore we need to access the
internal login nodes of Piz Daint directly. The internal nodes are named as daint01, daint02 and
daint03 and from Ela you can access these as:

   ssh -Y daintYY

where YY is one of 01, 02 or 03.
