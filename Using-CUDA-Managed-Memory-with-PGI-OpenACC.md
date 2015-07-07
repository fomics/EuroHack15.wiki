The PGI 15.5 and 15.7 compilers (see the page [[Compiling with Latest Compilers]]) have a command line option to allocate all dynamic memory in CUDA Unified (Managed) Memory.  The runtime will then notice that the data is allocated in managed memory and leave the data movement to the CUDA driver.  This removes most of the need for any data clauses, and the same pointers will work on both host and GPU, meaning pointer-based data structures should just work.  There are some significant problems with the current managed memory implementation on Kepler, but this will be fixed in future hardware.  This only works for dynamically allocated memory (C:malloc/calloc/free, C++:new/delete, Fortran:allocate/deallocate), and you are limited to the size of the memory on the device, so 6GB at most on Piz Daint.

Compile and link with the -ta=tesla:managed flag.

An example:

    #include <stdio.h>
    #include <stdlib.h>
    int main(){
        float *a, *b;
        int i, n, e;
        n = 1000;
        a = (float*)calloc(sizeof(float),n);
        b = (float*)calloc(sizeof(float),n);
        for(i=0;i<n;++i) a[i] = 0;
        for(i=0;i<n;++i) b[i] = i;

        #pragma acc parallel loop
        for(i = 0; i < n; ++i) a[i] = b[i] + 1;
        e = 0;
        for( i=0;i<n;++i) if(a[i] != i+1)++e;
        printf( "%d errors\n", e);
        return e;
    }   

If I build normally and run with PGI_ACC_NOTIFY=3 (print a line for each data movement and kernel launch):

    cc -dynamic -VH15.7 -o test-nomanaged test-managed.c -ta=tesla -Minfo
    main:
         12, Memory zero idiom, loop replaced by call to __c_mzero4
         15, Accelerator kernel generated
             Generating Tesla code
             16, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
         15, Generating copyout(a[:1000])
             Generating copyin(b[:1000])
    PGI_ACC_NOTIFY=3 ./test-nomanaged
    upload CUDA data  file=/users/hck60/test/test-managed.c function=main line=15 device=0 variable=b bytes=4000
    launch CUDA kernel  file=/users/hck60/test/test-managed.c function=main line=15 device=0 num_gangs=8 num_workers=1 vector_length=128 grid=8 block=128
    download CUDA data  file=/users/hck60/test/test-managed.c function=main line=17 device=0 variable=a bytes=4000
    0 errors

Note the lines for upload and download.  Now I build and run with managed memory:

    cc -dynamic -VH15.7 -o test-managed test-managed.c -ta=tesla:managed -Minfo
    main:
         12, Memory zero idiom, loop replaced by call to __c_mzero4
         15, Accelerator kernel generated
             Generating Tesla code
             16, #pragma acc loop gang, vector(128) /* blockIdx.x threadIdx.x */
         15, Generating copyout(a[:1000])
             Generating copyin(b[:1000])
    PGI_ACC_NOTIFY=3 ./test-managed
    launch CUDA kernel  file=/users/hck60/test/test-managed.c function=main line=15 device=0 num_gangs=8 num_workers=1 vector_length=128 grid=8 block=128
    0 errors

The -Minfo messages are the same for the two compiles, but at runtime the version compiled for managed memory will dynamically allocate the arrays in managed memory, and the OpenACC runtime will leave the data movement to the CUDA driver.  Remember to set the LD_LIBRARY_PATH for the PGI 15.7 install directory, as described in the [[Compiling with Latest Compilers]] page.