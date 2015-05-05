Exploring the Reconstruction Space

The reconstruction space is actually closed, which I will show visually shortly. Exploring it, however, can be very tricky. Just because the space is mapped to doesn't mean we have it; indeed all we have is a function, and we are trying to find a closed form for its range! Since the function is inherently non-linear (the hint for this, if you're not familiar with neural networks, is that it takes two matrices to define a 3-layer network; in fact, a Nueral Network is a general function formed by piece-wise linear functions), this is super-nontrivial. We explore some options. In all of them, it is key that we have at least one element from the input set (since we have trained on something, this is necessary). We'll call this input x0:

1. "Jitter-Method (Exhaustive Search)" 

Feed x0 into the network and get its reconstruction. Take the reconstruction error (difference, energy normalized, between the reconstruction and the original input), and set that as the minimum bar for a reconstruction to be considered an element of the target set. Perturb, randomly (either through some morphological function or through random pixel changes) the input until you have a new image which has the same or lower reconstruction error. This must also be part of the input set. Repeat with this new image as x0

The main problem here is performance. Even if we restrict ourselves to binary color channels (not ridiculous, for segmented images), we still have O(n^2 )  time to find the next image. If this was a "search", we would have O((n^2 )!)  time to find the complete binary tree of accepted images, if it terminates (which it must, as I'll show). Since we aren't actually "searching" for anything, I don't think that analysis is legitimate, but the method is certainly very slow.

The second problem is that we haven't really created a fully autonomous program. Some of the space is junky noise, which this method tends to preference. A human still needs to pull out the good images, which sort of defeats the point.

2. Y-Roll Method

This was a breakthrough in the project. Fundamentally, a problem in the above approach was that it produced an identity approximation; if all you get back is what you put in, then it's hard to get new information

By shifting the output at reconstruction, we have a function which, rather than map back onto itself, maps onto the "next" element in the collection. Thus, when we pass x0 into C, it returns a new image of the collection of x. If we pass that new element in, we get another new element. Since these elements are continuous in their change, and since all elements are centered at the origin in pre-processing (eliminating translations), we receive, generally, rotations about the input object. I still have some problems when we shift across a classification border, and in determining a shift amount given feature size, but the process is very cool and promising.