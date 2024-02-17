The derived types provided by the ATHENA library can be separated into subcategories. The prominent derived type is

```plaintext
network_type
```

This is the container for a neural network and all its layers.

# Layer Types

The followin layer types are available:

* [Convolution layers](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/Derived-types/Layers/Convolution_layers)
* [Fully connected layers](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/Derived-types/Layers/Fully_Connected_layers) (aka dense layers)
* [Input layers](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/Derived-types/Layers/Input_layers) (automated)
* [Normalisation layers](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/Derived-types/Layers/Normalisation_layers)
* [Pooling layers](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/Derived-types/Layers/Pooling_layers)
* [Regularisation layers](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/Derived-types/Layers/Regularisation_layers)
* [Reshaping layers](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/Derived-types/Layers/Reshaping_layers) (automatic)

# Optimiser and associated types

There exist a set of derived types that are used to store the optimisation parameters and procedures, in addition to the training metrics. These types are:

* [`base_optimiser_type`](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/Derived-types/base_optimiser_type)
* [`sgd_optimiser_type`](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/Derived-types/sgd_optimiser_type)
* [`rmsprop_optimiser_type`](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/Derived-types/rmsprop_optimiser_type)
* [`adagrad_optimiser_type`](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/Derived-types/adagrad_optimiser_type)
* [`adam_optimiser_type`](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/Derived-types/adam_optimiser_type)
* `metric_dict_type`