General Notes

I developed an MLP and a convolutional network [1] for this project; I hope to move the reconstruction step to a convolutional net, since they tend to handle spatial invariances better (which is exactly what I need). Right now, my net is fairly slow, performing about 20% slower on standard data sets (e.g., mint_38) than my favorite professional open-source package, the Deep Learning Toolbox (referenced below). I have moved the most complex parts to C in an attempt to levy this burden, but a lot of work is yet to be done. It's built in numpy, and features a mix of object oriented design, where useful, and a general structuring as a library. I was influenced by [2], which is a pretty great matlab implementation. 

Since the quality of the reconstruction is coupled with the quality of the training, getting good network performance was very important. When well trained, I could get under .1 percent misclassification, though my sets tend to be pretty particular (on canonical image classification sets, I have to work pretty hard to get below 1% misclassification). 

Several hyperparameters are included in my network. The key among them is dropout [3], which is one of the coolest improvements to nns in recent work (IMO). The mathematical idea is to model many different networks under different weight initialization and then average them, but this can be achieved by simply zeroing out nodes with some probability. I've also included weight penalty and a series of learning rate arguments (momentum, learning-rate scale, initial rate). I should add a few more of those for optimal performance. Upgrading to maxout [4] might help too.

In the future, besides transitioning to a convolutional net and speeding things up, I'd love to fit the network to a gaussian process to dynamically tune the parameters. Right now, they're pretty statically set. 

Figure 1 Image of IDE shown, including text highlighting, variable tracking, imbedded graphing, terminal, multi-tab support, and popup profiling gui 

