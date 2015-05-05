This project is all about exploring unknown spaces, so it was revealing to take a look at the expansion space implied by the inner layer of the network. We used two techniques; pca, and neural network dimension reduction [20]. Neither was very successful. We conclude from the process that the space was not well understood, and that several of the features were superfluous or distracting. This is not surprising, since my feature space was not very expertly chosen (I don’t claim a particular knowledge in computer vision).

The network reduction, shown in the second figure below, should, be far more effective at this task than pca. Where pca removes low energy information, that information tends to be some of the most important to understanding the space. Unfortunately, we could not get a network to train sufficiently to map the data into a 2 or 3 dimensional space for visualization, as shown below. This is probably due to the same factors listed above.

Graphing, here, is done using my own Lilac graphics suite with port into Python. It was only a few lines of code to create a 3D graphing program using Lilac!


-- insert images here --