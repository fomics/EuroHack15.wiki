Suppose you have an array of derived types, where the derived type has allocatable and/or pointer members, and you want to move the whole structure to the device.

    type mydt
        real, allocatable :: a(:),b(:)
    end type
    . . .
    type(mydt), allocatable :: x(:)
    . . .
    !$acc data copy( x(:) )
    {
        . . . ! what gets copied here?
    }

This probably won't do what you want.  It will copy x(1), x(2), x(3), ..., from the host to device, including the host pointers for members a and b.  You wanted the arrays for a and b to be copied as well.  This requires much more work.  You want (1) the array x to be copied, (2) for each element of x, copy its a and b members, and (3) attaching the device copy of x(i)%a pointer to the device copy of x(i)%a and similarly for b.  This is 2*nn+1 copy operations, and 2*nn attach operations.

There are two ways to do this, neither standard conforming, because some of the API routines don't have good Fortran interfaces.

    call acc_copyin( x(:) ) ! copy x
    do i = 1, nn
        call acc_copyin( x(i)%a(:) )
        call acc_attach( x(i)%a )
        call acc_copyin( x(i)%a(:) )
        call acc_attach( x(i)%a )
    enddo

Now, when you want the data to come out, it's important NOT to copy out the array x itself from the device to the host, since the device copy of x has its pointer members pointing to device memory, which is invalid on the host.

    for( i = 0; i < nn; ++i ){
        call acc_update_self( x(i)%n )! update nonpointer members, if necessary
        call acc_copyout( x(i)%a(:) ) !  x(i)%a array and delete
        call acc_copyout( x(i)%b(:) ) ! copy x(i)%b array and delete
    }
    call acc_delete( x )

The second extension is that when data clauses are used, if the data being moved is a struct member, and the struct itself is already present on the device, the pointee and pointer are attached.  The corresponding code using directives would be:

    !$acc enter data copyin(x(:))
    do i = 1, n
        #pragma acc enter data copyin( x[i].a[0:x[i].n] );
        #pragma acc enter data copyin( x[i].b[0:x[i].n] );
    enddo

If these extensions prove useful, we will consider proposing them to the OpenACC committee in the future.