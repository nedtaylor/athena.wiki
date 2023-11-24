```plaintext
optimiser_layer_type(
   method=None,
   learning_rate=None,
   momentum=0.0,
   regularise=.false.,
   regularisation=None,
   l1=0.0,
   l2=0.0,
   clip_dict
)
```

The `optimiser_type` derived type provides a variable containing all optimisation/learning parameters for a network model. Most simply, they define the learning rate for the model.

Learning parameters currently include learning rate, momentum-based learning, regularisation, and clip methods.

#### Arguments

* **method**: one of `"none"`, `"momentum"`, `"nesterov"`, and `"adam"` (**NOT YET IMPLEMENTED**). Optimisation method to be applied to all learnable model layers.
* **learning_rate**: A real scalar. The rate of learning applied to the weights.
* **momentum**: A real scalar. The momentum applied to the learning.
* **regularise**: Boolean whether to apply regularisation methods
* **l1**: A real scalar. The L1 regularisation parameter.
* **l2**: A real scalar. The L2 regularisation parameter.
* **clip_dict**: A derived data type defining weight clipping parameters. These nested parameters can be set using the `set_clip` procedure.