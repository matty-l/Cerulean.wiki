In looking to speed up my network, I added some structure graphing and gui-profiling tools to the IDE I built for debugging. One of the consequences was noting the most expensive parts of training, shown in the table at the bottom of the section (take all times to be relative). Since computing matrix multiplication was, unsurprisingly, the most time consuming part by a huge margin, I thought: "great, let's make my own matrix multiplication function in C and speed things up!" The surprising part, for me, was that it numpy's large-matrix multiplication is extremely difficult to beat. Where small matrix multiplication can be beaten by optimizing for loop unraveling and removing overheads (see my Lilac Graphics project for an example implementation), large matrix multiplication is delegated to BLAS (i.e., Fortran), and is performed in sub-O(n^3 )  time (Strassen's algorithm, particularly). Beating well-written Fortran math functions is very difficult.

The original profiling of the network training process yielded the following results

Time	Function
17.038	Dot (numpy)
07.915	array construction
03.700	tolist (numpy)
02.063	"train", general


The matrix multiplication algorithm I’ve included in the program is written in C with a Python wrapping, and indeed beats numpy significantly. It is a parallel block algorithm with particular care to enforcing memory cohearnace to avoid cache line drops. The Python-end applies a Bayesian regression method to adaptively sample thread numbers to optimize performance given the unknowable state of the computer at runtime. 

 The authors of [12] indicate that an extremely well written Strassen’s can beat a O(n^3 )  algorithm, but I was unable to reproduce the cacheing benefits of the block algorithm when using Strassen’s. I also experimented with pushing parts of the algorithm to the GPU, but was unable to overcome the overhead implicit, though [13, 19, e.g.] imply that this may be possible too. The following table summarizes my results – my package is called CeLinalg. The matrices were random values between 0 and 1, of dimension

(N-1)×(N+1) with insignificant precautions made to make sure that Matlab wasn’t caching results. 

Table 2: Matrix Multiplication Performance
 	Time Per Call (s)	Elapsed Time	Num Calls	N	Notes
Numpy	0.111	55.62	500	500	
CeLinalg	0.043	21.65	500	500	Blocksize of 100
PyCuda [17]	0.061	30.50	500	500	Uses GPU
Matlab	0.0072	3.581	500	500	


There are various sources - [14], e.g.,  - that describe the reasons behind Matlab’s success; I will have to get up very early to reproduce such results.  A longer-term strategy would be to more fundamentally parallelize the network or place it on the GPU, e.g., [18] 

The algorithm was optimized to avoid cache misses. By reordering the loops, we were able to optimize with the following improvements; given are scores as defined in [15]. Matrices were (N-1)×(N+1);M calculations were performed with block size B. T denotes time in seconds, C denotes the number of calls 

Table 3: Optimizing Cache Performance
 	L1	L3	DRAM	Store	N	M	B	Stalls	T/C	T
Original	0.021	0	0	0.001	0	0	500	400	50	.269	.003323	13.29
Revised	0.0017	0	0	0.001	0	0	500	400	50	.257	.003271	13.08


 Performance gains in this way were small, but noticeable in the long run, since huge matrices are required in training. 