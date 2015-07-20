## Reduction of member of struct

**From Gadget3 Group**

On one hand we would need to be able to do an reduction of a scalar, even if that is a member of an array or an struct, which I understood is seen by the compiler people already, so hopefully next compiler versions will allo do something like

`#pragma acc loop reduction(+P[i].pos[2])`