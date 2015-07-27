## Reduction of member of struct

**From Gadget3 Group**

On one hand we would need to be able to do an reduction of a scalar, even if that is a member of an array or an struct, which I understood is seen by the compiler people already, so hopefully next compiler versions will allo do something like

`#pragma acc loop reduction(+P[i].pos[2])`

## Zero-difference validation of GPU execution

**From ECHAM Group**

Can a mode be introduced into the OpenACC standard which guarantees the same IEEE arithmetic and order of execution on the GPU as on the CPU.  Even if it runs only on one core, this could be used to validate low-resolution test cases.  Zero difference testing is one of the prime methods for validating code in the climate modeling community.