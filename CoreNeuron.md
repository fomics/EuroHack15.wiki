**PI:** Fabien Delalondre

**Team:**
* Fabien Delalondre
* Timothée Ewart
* Pramod Kumbhar 
* Aleksandr Ovcharenko 

**Institution:** École polytechnique fédérale de Lausanne EPFL

**Application Area:** The CoreNeuron application is used to simulate the electrical activity of networks of fully
morphologically detailed neurons

**Strategy for the Hackathon:**
Fabien and Tim worked on the port of the CoreNeuron kernels on GPU. In the same time Pramod and Aleksandr worked
on the memory management of the application. When both groups succeed in their work, the works have been synchronised and merged. 

For the memory management, the API OpenACC memory functions have been privileged for a better control of the memory 
structure of the code.

**Preliminary results:**
The memory structure of the code has been managed correctly without memory corruption. The first GPU kernels gave a first speed up of a factor 8 compared to CPU. It still necessitates work to improve the performance.