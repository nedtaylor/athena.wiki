```plaintext
dropblock2d_layer_type(
   input_shape,
   batch_size,
   rate,
   block_size
)
```

The `dropblock2d_layer_type` derived type provides a 2D DropBlock layer. DropBlock layers are modified Dropout layers that are optimised for convolution layers to take advantage of the spatial correlation of such data.

This layer creates a DropBlock layer that applies a mask to the input data to drop random blocks and pass this to the output. The same mask is applied to each sample in a batch. A unique mask is generated for every new batch iteration.

#### Arguments

* **input_shape**: The shape of the input data for one sample. This is required only if this layer is the first (non-input) layer of the network.
* **batch_size**: Integer. The number samples in a batch. This is optional (the enclosing network structure can handle it instead).
* **rate**: A real scalar. The average rate (fraction) of data that is to be dropped.
* **block_size**: An integer scalar. The block width. Currently, blocks are constrained to the same with and depth.