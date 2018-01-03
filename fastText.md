This page documents my attempt to implement fastText as described in A. Joulin, E. Grave, P. Bojanowski, T. Mikolov, [_Bag of Tricks for Efficient Text Classification_](https://arxiv.org/abs/1607.01759).

I downloaded fastText using the instructions on the [fastText.cc](https://fasttext.cc/docs/en/support.html) site. On a Linux machine, you can check your version of gcc by typing `gcc --version` at the command line.

Next, I want to train word vectors on a large data set. The fastText site also offers [pre-trained models](https://fasttext.cc/docs/en/english-vectors.html) for download, but I'd like the experience of training the model myself. Downloading Matt Mahoney's enwik9.zip took 2-3 minutes with my network connection. I also used his Perl script to preprocess the raw text file.

Now that I have the preprocessed text data, I'm ready to train the word vector model. I can start by using the default parameters, but it will be worthwhile to read the section on playing with the parameters to try to get better results.

