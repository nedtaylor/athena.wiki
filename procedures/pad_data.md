```plaintext
pad_data(
   data=None
   data_padded,
   kernel_size=None,
   padding_method=None,
   sample_dim=None,
   channel_dim=None,
   constant=0
)
```

The `pad_data` procedure offers a method of padding a dataset. This is useful for padding data for convolutional layers.

This is a procedure that pads data along all dimensions, excluding `sample_dim` and `channel_dim`, if specified.

#### Arguments

* **data**: An integer or real array of dimensions n (n=1..5). The input features dataset.
* **data_padded**: Output. An array of same type and dimensions as `data`. The data is padded according to the specified `padding_method`.
* **kernel_size**: An integer or 1D-array of length = data dimension (minus one for each of `sample_dim` and `channel_dim`). Specifies the height, width and depth of the padding kernel. Providing a scalar integer specifies the same value for all dimensions. If a list, the order is assumed the order of the dimensions the kernel size is intended for (skipping over `sample_dim` and `channel_dim`).
* **padding_method**: one of `"valid"`, `"same"`, `"zero"`, `"full"`, `"circular"`, `"reflection"`, or `"replication"`.
* **sample_dim**: Optional. Dimension of data that relates to sample/record. If specified, this dimension will not be padded.
* **channel_dim**: Optional. Dimension of data that relates to image channel. If specified, this dimension will not be padded.
* **constant**: Optional. A constant used for filling in the padding region. Only used if `padding_method` is `"same"`, `"full"`, or `"zero"`.