The derived types provided by the ATHENA library can be separated into subcategories. The prominent derived type is

```plaintext
network_type

This is the container for the neural network and all its layers.
```

This gives the user access to the following neural network layers:

```plaintext
conv2d_layer_type
conv3d_layer_type

maxpool2d_layer_type
maxpool3d_layer_type

full_layer_type
```

Additional layers are also made available, but should not be required to use, as ATHENA handles and inserts them internally where needed in a netwok:

```plaintext
input1d_layer_type
input3d_layer_type
input4d_layer_type

flatten2d_layer_type
flatten3d_layer_type
```