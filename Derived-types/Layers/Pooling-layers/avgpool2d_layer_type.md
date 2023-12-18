```plaintext
avgpool2d_layer_type(
   input_shape=None,
   pool_size=2,
   stride=2
)
```

The `avgpool2d_layer_type` derived type provides a 2D average pooling layer (e.g. average pooling over two spatial dimensions).

This layer creates a pooling kernel that is applied as a mask with the layer input to produce tensor of outputs.

#### Arguments

* **input_shape**: The shape of the input data for one sample. This is required only if this layer is the first (non-input) layer of the network.
* **pool_size**: An integer or 1D-array of 2 integers. Specifies the width and depth of the pooling kernel. Providing a scalar integer specifies the same value for all dimensions. `Default = 2`.
* **stride**: An integer or 1D-array of 2 integers. Specifies the strides of the pooling along each spatial dimension. Providing a scalar integer specifies the same value for all dimensions. `Default = 2`.