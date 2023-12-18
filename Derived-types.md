The derived types provided by the ATHENA library can be separated into subcategories. The prominent derived type is

```plaintext
network_type
```

This is the container for a neural network and all its layers.

# Layer Types

Next, the following layer types are available:

* [`conv2d_layer_type`](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/Derived-types/Convolution-layers/conv2d_layer_type)
* [`conv3d_layer_type`](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/Derived-types/Convolution-layers/conv3d_layer_type)
* [`dropout_layer_type`](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/Derived-types/Dropout-layers/dropout_layer_type)
* [`dropblock2d_layer_type`](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/Derived-types/Dropout-layers/dropblock2d_layer_type)
* [`dropblock3d_layer_type`](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/Derived-types/Dropout-layers/dropblock3d_layer_type)
* `maxpool2d_layer_type`
* `maxpool3d_layer_type`
* [`full_layer_type`](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/Derived-types/Fully-Connected-layers/full_layer_type)

Note: additional layers are also made available, but should not be required to use, as ATHENA handles and inserts them internally where needed in a netwok:

* `input1d_layer_type`
* `input3d_layer_type`
* `input_4d_layer_type`
* `flatten2d_layer_type`
* `flatten3d_layer_type`

# Optimiser and associated types

There exist a set of derived types that are used to store the optimisation parameters and procedures, in addition to the training metrics. These types are:

* [`base_optimiser_type`](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/Derived-types/base_optimiser_type)
* [`sgd_optimiser_type`](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/Derived-types/sgd_optimiser_type)
* [`rmsprop_optimiser_type`](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/Derived-types/rmsprop_optimiser_type)
* [`adagrad_optimiser_type`](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/Derived-types/adagrad_optimiser_type)
* [`adam_optimiser_type`](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/Derived-types/adam_optimiser_type)
* `metric_dict_type`