```plaintext
full_layer_type(
   num_outputs,
   num_inputs,
   num_addit_inputs,
   activation_function="none",
   activation_scale=1.0,
   kernel_initialiser=empty,
   bias_initialiser=empty
)
```

The `full_layer_type` derived type provides a 2D convolution layer (e.g. spatial convolution over areas).

This layer creates a fully- (densely-) connected layer, a standard neural network layer.

#### Arguments

* **num_outputs**: Positive integer. Number of output neurons (dimensionality of output space).
* **num_inputs**: Integer. Number of input neurons. Defaults to number of outputs of previous layer.
* **num_addit_inputs**: Positive integer. Number of additional inputs to this layer that have been exempt from entering previous layers.
* **activation_function**: Activation function for the layer (see [Activation Functions](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/activation-functions)).
* **activation_scale**: A real scalar. Defaults to `1.0`.
* **kernel_initialiser**: Initialiser for the kernel weights (see [Initialisers](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/initialisers)).
* **bias_initialiser**: Initialiser for the biases (see [Initialisers](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/initialisers)).