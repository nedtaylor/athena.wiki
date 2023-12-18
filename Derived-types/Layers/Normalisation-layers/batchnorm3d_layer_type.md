```plaintext
batchnorm3d_layer_type(
   input_shape=None,
   momentum=0.99,
   epsilon=0.001,
   gamma_init_mean=1.0,
   gamma_init_std=0.01,
   beta_init_mean=0.0,
   beta_init_std=0.01,
   kernel_initialiser='ones',
   bias_initialiser='zeros',
   moving_mean_initialiser='zeros',
   moving_variance_initialiser='ones'
)
```

The `batchnorm3d_layer_type` derived type provides a 3D batch normalisation layer (e.g. normalisation over samples within a batch for 3D spatial data).

This layer normalises over samples within a batch to improve stability of data.

#### Arguments

* **input_shape**: The shape of the input data for one sample. This is required only if this layer is the first (non-input) layer of the network.
* **momentum**: A real scalar. Defines the speed at which learning is performed.
* **epsilon**: A real scalar. A small positive number that is used to avoid division by zero.
* **gamma_init_mean**: The mean of initial gamma values (for gaussian random initialisation).
* **gamma_init_std**: The standard deviation of initial gamma values (for gaussian random initialisation).
* **beta_init_mean**: The mean of initial beta values (for gaussian random initialisation).
* **beta_init_std**: The standard deviation of initial beta values (for gaussian random initialisation).
* **kernel_initialiser**: Initialiser for the kernel weights, i.e. gamma (see [Initialisers](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/initialisers)).
* **bias_initialiser**: Initialiser for the biases, i.e. beta (see [Initialisers](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/initialisers)).
* **moving_mean_initialiser**: Initialiser for the moving mean, for momentum-based learning (see [Initialisers](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/initialisers)).
* **moving_variance_initialiser**: Initialiser for the moving variance, for momentum-based learning (see [Initialisers](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/initialisers)).