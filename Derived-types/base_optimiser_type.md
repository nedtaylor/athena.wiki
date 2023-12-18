```plaintext
base_optimiser_type(
   learning_rate=0.01,
   num_params=1,
   regulariser=None,
   clip_dict,
   lr_decay
)
```

The `base_optimiser_type` derived type provides a data structure that contains all optimisation/learning parameters for a network model. Most simply, it defines the learning rate for the model.

This type is the most basic method, applying a learning rate only. For extended/more intricate methods, refer to the [Optimisers](https://git.exeter.ac.uk/hepplestone/athena/-/wikis/Derived-types/Optimisers) page.

#### Arguments

* **learning_rate**: A real scalar. The rate of learning applied to the weights.
* **num_params**: An integer scalar. The number of learnable parameters in the model.
* **regulariser**: A derived type extended from the ```base_regulariser_type``` derived type.
* **clip_dict**: A derived data type defining weight clipping parameters. These nested parameters can be set using the `set_clip` procedure.
* **lr_decay**: A derived type extended from the ```base_lr_decay_type``` derived type.