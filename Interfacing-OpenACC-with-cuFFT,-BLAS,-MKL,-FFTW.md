Many of the EuroHack projects require basic numerical operations like FFTs or level-1/2/3 BLAS. For these it is highly advantageous to use the NVIDIA cuXXX libraries.  The corresponding user manuals can be found here:

* [cuFFT](http://docs.nvidia.com/cuda/cufft/index.html#axzz3cXmmT1Sq)
* [cuBLAS](http://docs.nvidia.com/cuda/cublas/index.html#axzz3cXmmT1Sq)
* [cuSPARSE](http://docs.nvidia.com/cuda/cusparse/index.html#axzz3cXmmT1Sq)
* [cuRAND](http://docs.nvidia.com/cuda/curand/index.html#axzz3cXmmT1Sq)

These libraries are heavily optimized for GPUs, and there is no reason to try to beat their performance by writing one's own.  The problem becomes one of interfacing the user's OpenACC code to these libraries.  Fortunately there are a number of comprehensive examples available:

[OpenACC Interoperability Tricks by Jeff Larkin](https://github.com/olcf/openacc-interoperability)

[Interfacing an OpenACC program to cuFFT](https://www.olcf.ornl.gov/tutorials/mixing-openacc-with-gpu-libraries/)

[OpenACC/cuFFT interoperability by Adam Simpson](https://github.com/olcf/accelerator_interoperability)

Implementing FFT in a performant and portable way (possibility to run (fast) on Teslas, MICs, CPUs) has come up as an issue. The FFTW interface has been discussed, however, it is a host only interface so doesn’t work well if your data is already on the device. Intel “Math Kernel Library” (MKL) has FFT functionality built in, which seems to be the equivalent for cuFFT on MIC [1]. It should be possible to build a common interface to both cuFFT and MKL-FFT that supports device pointers. This still leaves open how to fall back on non-Intel x86-systems - on CPU there should be a software fallback option, potentially using FFTW. A common interface could be built using preprocessor macros.

[1] https://software.intel.com/en-us/articles/the-intel-math-kernel-library-and-its-fast-fourier-transform-routines


  