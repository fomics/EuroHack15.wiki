Many of the EuroHack projects require basic numerical operations like FFTs or level-1/2/3 BLAS. For these it is highly advantageous to use the NVIDIA cuXXX libraries.  The corresponding user manuals can be found here:

* [cuFFT](http://docs.nvidia.com/cuda/cufft/index.html#axzz3cXmmT1Sq)
* [cuBLAS](http://docs.nvidia.com/cuda/cublas/index.html#axzz3cXmmT1Sq)
* [cuSPARSE](http://docs.nvidia.com/cuda/cusparse/index.html#axzz3cXmmT1Sq)
* [cuRAND](http://docs.nvidia.com/cuda/curand/index.html#axzz3cXmmT1Sq)

These libraries are heavily optimized for GPUs, and there is no reason to try to beat their performance by writing one's own.  The problem becomes one of interfacing the user's OpenACC code to these libraries.  Fortunately there are a number of comprehensive examples available:

[OpenACC Interoperability Tricks by Jeff Larkin](https://www.pgroup.com/lit/articles/insider/v5n2a2.htm)

[Interfacing an OpenACC program to cuFFT](https://www.olcf.ornl.gov/tutorials/mixing-openacc-with-gpu-libraries/)

[OpenACC/cuFFT interoperability by Adam Simpson](https://github.com/olcf/accelerator_interoperability)


  