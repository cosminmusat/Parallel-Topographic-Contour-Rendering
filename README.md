# Parallel Topographic Contour Rendering (Marching Squares Algorithm)
Implemented a parallel version of the Marching Squares algorithm in C using Pthreads, optimizing the generation of topographic contour lines from large PPM images. The solution parallelizes both the rescaling and bicubic interpolation, ensuring thread-safe operations and consistent output with the sequential baseline. Achieved measurable speedup on multi-core systems while respecting constraints such as single thread-pool creation, no global variables, and correct synchronization.

Mușat-Mare Cristian-Cosmin
332 CD
Tema1 - APD

- Alocarile pe heap au fost scoase din functiile paralelizate si au fost puse in main, pentru a evita multiple alocari facute de mai multe threaduri.
- In functiile paralelizate am folosit pthread_exit in loc de return.
- Impartirea volumului de munca a fost realizata folosind formulele de calcul pentru start si end.
- Pentru a evita folosirea variabilelor globale, am folosit o structura pentru argumentele functiei de thread.
