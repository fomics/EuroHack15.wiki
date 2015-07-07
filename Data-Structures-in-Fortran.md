    #pragma acc enter data copyin(x[0:1])
    #pragma acc enter data copyin( x.a[0:x.n] );
    #pragma acc enter data copyin( x.b[0:x.n] );
