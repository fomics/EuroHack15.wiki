**PI:** Stu Blair

**Team:**
* Stu Blair
* Carl Albing
* Mark Schnabel
* Beau Bayless
* Alex Grund (mentor)
* Andreas Jocksch (mentor)


**Institution:** United States Naval Academy

**Application area:**  Lattice Boltzmann method (LBM) based computational fluid dynamics simulation code, written in C/C++ with a version that has accelerator support via CUDA. The application supports three-dimensional internal fluid flows over a range of Reynolds numbers – creeping flow through low Mach number turbulent flow.

**Starting point:**  4 MPI ranks and 8 OpenMP threads/rank over 2M points --> 174 M lattice point updates / second (LPU/s)

**Experiences:**  First OpenACC implementation: 18 M LPU/s; incremental changes.   Breakthrough: 757M LPU/s.  Changed to more efficient data access (improved cache hits), achieved 1.3G LPU/s (this also improved the CPU-only version to 227 M LPU/s).

**Positive:** NVIDIA Visual Profiler, PGI compiler information, Cray compiler, Piz Daint access;  Great experience with mentors, experts, venue.

[Final Presentation](https://github.com/fomics/EuroHack15/blob/master/doc/FinalPresentations/FluidFlow.pdf)