The derived types provided by the ATHENA library can be separated into subcategories. The prominent derived type is

[`network_type`](network_type)

This is the container for a neural network and all its layers.

# Layer Types

The following layer types are available:

- [Convolution layers](convolution-layers)
- [Fully connected layers](fully-connected-layers) (aka dense layers)
- [Normalisation layers](normalisation-layers)
- [Pooling layers](pooling-layers)
- [Regularisation layers](regularisation-layers)
* [Input layers](input-layers) (automated, **no page yet**)
* [Reshaping layers](reshaping-layers) (automatic, **no page yet**)

# Optimiser and associated types

There exist a set of derived types that are used to store the optimisation parameters and procedures, in addition to the training metrics. These types are:

- [Base optimiser](base_optimiser_type)
- [Stochastic Gradient Descent](sgd_optimiser_type)
- [RMSprop](rmsprop_optimiser_type)
- [Adam](adam_optimiser_type)
- [AdaGrad](adagrad_optimiser_type)
* `metric_dict_type`