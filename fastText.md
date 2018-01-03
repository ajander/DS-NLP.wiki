My attempt to implement fastText as described in A. Joulin, E. Grave, P. Bojanowski, T. Mikolov, [_Bag of Tricks for Efficient Text Classification_](https://arxiv.org/abs/1607.01759).

I downloaded fastText using the instructions on the [fastText.cc](https://fasttext.cc/docs/en/support.html) site. On a Linux machine, you can check your version of gcc by typing `gcc --version` at the command line.

Next, I want to train word vectors on a large data set. The fastText site also offers [pre-trained models](https://fasttext.cc/docs/en/english-vectors.html) for download, but I'd like the experience of training the model myself. 