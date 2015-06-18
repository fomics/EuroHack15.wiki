Welcome to the EuroHack15 wiki!

****
This page contains material for the EuroHack15 OpenACC hackathon, held July 6-10, 2015 in Lugano Switzerland.  The goal of OpenACC hackathon is to provide application development teams a conducive environment to jump-start development of accelerator-capable versions of their applications by providing access to the best mentors from the OpenACC community from national labs, vendors and universities.
****

****
[[Logging into CSCS machines]]

[[Copying files from/to CSCS machines]]

[[Performance Profiling]]

[OpenACC profiling examples for CSCS/USI Summer School](https://bitbucket.org/jgphpc/pug/issue/36/summer-school-openacc-cce-perftools)

****
## Resources:
* [[Interfacing OpenACC with cuFFT/BLAS]]

****

## Implementing FFT

Implementing FFT in a performant and portable way (possibility to run (fast) on Teslas, MICs, CPUs) has come up as an issue. The FFTW interface has been discussed, however, it is a host only interface so doesn’t work well if your data is already on the device. Intel “Math Kernel Library” (MKL) has FFT functionality built in, which seems to be the equivalent for cuFFT on MIC [1]. It should be possible to build a common interface to both cuFFT and MKL-FFT that supports device pointers. This still leaves open how to fall back on non-Intel x86-systems - on CPU there should be a software fallback option, potentially using FFTW. A common interface could be built using preprocessor macros.

[1] https://software.intel.com/en-us/articles/the-intel-math-kernel-library-and-its-fast-fourier-transform-routines

****

