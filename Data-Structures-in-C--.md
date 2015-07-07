Suppose you have a class, where the class has members that are pointers to arrays, and you want to move the whole structure to the device.

    typedef class{
        float *a, *b;
        int n;
        void inca( float xx ){
            for( int i=0; i<n; ++i ) a[i] += x;
        }
    }mystruct;
    . . .
    mystruct x;
    . . .
    #pragma acc data copy( x )
    {
        x.inca( 2.0 );
    }

This probably won't do what you want.  It will copy the struct 'x' from the host to device, including the host pointers for members a and b.  You wanted the arrays for a and b to be copied as well.  This requires much more work.  You want (1) the array x to be copied, (2) copy its a and b members, and (3) attaching the device copy of x.a pointer to the device copy of x.a and similarly for b.  This is 3 copy operations, and 2 attach operations.

There are several ways to do this.  One method is standard conforming, using API routines to move the data:

    mystruct* dx; // device copy of x
    dx = (mystruct*)acc_copyin( x, sizeof(mystruct) ); // copy x
    float* da, *db;
    da = (float*)acc_copyin( x.a, sizeof(float)*x.n ); // copy x.a array
    acc_memcpy_to_device( &dx.a, &da, sizeof(float*) ); // attach x.a
    db = (float*)acc_copyin( x.b, sizeof(float)*x.n ); // copy x.b
    acc_memcpy_to_device( &dx.b, &db, sizeof(float*) );  // attach x.b

Now, when you want the data to come out, it's important NOT to copy out the class x itself from the device to the host, since the device copy of x has its pointer members pointing to device memory, which is invalid on the host.


    acc_update_self( &x.n, sizeof(int) );  // update nonpointer members, if necessary
    acc_copyout( x.a, sizeof(float)*x.n ); // copy x[i].a array and delete
    acc_copyout( x.b, sizeof(float)*x.n ); // copy x[i].b array and delete
    acc_delete( x, sizeof(mystruct)*nn );

The PGI compiler has two extensions to simplify this. The first is a new API routine, acc_attach, which works by updating the device copy of a pointer by the device copy of its pointee.  The first loop above to do the copyin would be simplified (somewhat) to:

    acc_copyin( x, sizeof(mystruct) ); // copy x;
    acc_copyin( x.a, sizeof(float)*x.n ); // copy x.a array
    acc_attach( &x.a ); // attach x.a
    acc_copyin( x.b, sizeof(float)*x.n ); // copy x.b
    acc_attach( &x.b );  // attach x.b

The second extension is that when data clauses are used, if the data being moved is a struct member, and the struct itself is already present on the device, the pointee and pointer are attached.  The corresponding code using directives would be:

    #pragma acc enter data copyin(x[0:1])
    #pragma acc enter data copyin( x.a[0:x.n] );
    #pragma acc enter data copyin( x.b[0:x.n] );

Inside a class member function, of course, the 'this' pointer is implicitly referenced whenever a data member is used.  Inside a class member function, the above examples would be:

    mystruct* dthis; // device copy of this
    dthis = (mystruct*)acc_copyin( this, sizeof(mystruct) ); // copy this
    float* da, *db;
    da = (float*)acc_copyin( a, sizeof(float)*n ); // copy a array
    acc_memcpy_to_device( &dthis.a, &da, sizeof(float*) ); // attach a
    db = (float*)acc_copyin( b, sizeof(float)*n ); // copy b
    acc_memcpy_to_device( &dthis.b, &db, sizeof(float*) );  // attach b

Using acc_attach:

    acc_copyin( this, sizeof(mystruct) ); // copy this;
    acc_copyin( a, sizeof(float)*n ); // copy a array
    acc_attach( &a ); // attach a
    acc_copyin( b, sizeof(float)*n ); // copy b
    acc_attach( &b );  // attach b

And using directives:

    #pragma acc enter data copyin(this[0:1])
    #pragma acc enter data copyin( a[0:n] );
    #pragma acc enter data copyin( b[0:n] );

The class itself must be copied to the device before any of its members for the attach operation to work.