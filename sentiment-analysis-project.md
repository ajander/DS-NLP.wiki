#### Topics to Learn About

* Denoising Sequence-to-Sequence Autoencoder

#### Useful Links

* [Keras Documentation](https://keras.io/)
* [Building Autoencoders in Keras](https://blog.keras.io/building-autoencoders-in-keras.html) - Good guide to Keras coding style. From the Keras blog, written by one of the authors of Keras.
* [DeepSpell code on GitHub](https://github.com/MajorTal/DeepSpell) - Good details in here and in the linked blog post.
* [Deconvolutional Paragraph Representation Learning](https://arxiv.org/pdf/1708.04729.pdf) - Not about correcting text, but has some info on character-level distance metrics and process for randomly introducing errors to create training set.

#### To Do

* Code a sequence-to-sequence autoencoder. Randomly replace characters and see how well it can reconstruct original input.
* Figure out how to vectorize character-level data for input to LSTM.
  * In [The Unreasonable Effectiveness of Recurrent Neural Networks](http://karpathy.github.io/2015/05/21/rnn-effectiveness/), Karpathy uses one-hot encoding to vectorize character-level input.
  * The Keras team [recommends](https://github.com/keras-team/keras/issues/40) padding with zeros to get sequences all of the same length. 
  * [Other sources](https://stackoverflow.com/questions/38189070/how-do-i-create-a-variable-length-input-lstm-in-keras) suggest masking. 
* Need to define an appropriate loss function, such as edit distance.
* Look for ways to improve model performance. 
* Get Keras with TensorFlow backend installed on home laptop.
