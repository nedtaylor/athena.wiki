```plaintext
dropout_layer_type(
   input_shape,
   batch_size,
   rate,
   num_masks
)
```

The `dropout_layer_type` derived type provides a Dropout layer. A dropout layers randomly sets input units to 0 with a frequency of `rate` at each step during training time. The remaining inputs are scaled by 1/(1-rate) so as to keep the sum of inputs unchanged.

A dropout layer can help prevent overfitting as it stops the network relying too heavily on any singular neuron or feature in the dataset.

This layer creates a Dropout layer that applies a mask to the input data to drop random blocks and pass this to the output. A unique mask is applied to each sample in the dataset (and a new set of masks is generated every batch/epoch).

#### Arguments

* **input_shape**: The shape of the input data for one sample. This is required only if this layer is the first (non-input) layer of the network.
* **batch_size**: Integer. The number samples in a batch. This is optional (the enclosing network structure can handle it instead).
* **rate**: A real scalar. The average rate (fraction) of data that is to be dropped.
* **num_masks**: An integer scalar. The number of unique masks to generate each batch (i.e. the batch size).