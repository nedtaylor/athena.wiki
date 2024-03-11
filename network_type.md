```plaintext
network_type(
   layers=None,
   optimiser,
   loss_method,
   metrics,
   batch_size
)
```

The `network_type` derived type provides a model that groups layers into a single object with training and inference procedures.

As with all derived types, it can be initialised without providing any arguments using:
```
type(network_type) :: network
```

In doing so, the individual layers of the network model need to be added using the `network_type%add` procedure. Then, loss function and optimiser should be provided as arguments when calling the `network_type%compile` or `network_type%train` procedures.

#### Arguments

* **layer**: `container_layer_type`. A container containing individual layer derived types extended from the [`base_layer_type`](base_layer_type).
* **optimiser**: Optional, class of [`base_optimiser_type`](base_optimiser_type). Defines the optimiser for the network.
* **loss_method**: Optional, string. Name of the loss method (see [Loss methods](loss-methods)).
* **metrics**: Optional, string or `metric_dict_type`. Defines the metric used for evaluating the network. Defaults to "loss". If string, currently supports "loss" or "accuracy".
* **batch_size**: Optional, integer. The number samples in a batch.



## Procedures

The `network_type` contains multiple procedures. Most are not needed for user handling. A list of the procedures expected to be handled externally can be found below.

***
### `print` procedure
```
call network_type%print(file)
```
Prints the network to a file.
#### Arguments
* **file**: output filename

***
### `read` procedure
```
call network_type%read(file)
```
Reads the network from a file.
#### Arguments
* **file**: input filename

***
### `add` procedure
```
call network_type%add(layer)
```
Appends a layer to the network.
#### Arguments
* **layer**: `base_layer_type` instance

***
### `reset` procedure
```
call network_type%reset()
```
Resets the network, i.e. clears all contained data.

***
### `compile` procedure
```
call network_type%compile(optimiser, loss_method=None, metrics="loss", batch_size=1, verbose=0)
```
Compiles the network, initialises all contained elements.
#### Arguments
* **optimiser**: instance of [`base_optimiser_type`](base_optimiser_type). Defines the optimiser for the network.
* **loss_method**: Optional, string. Name of the loss method (see [Loss methods](loss-methods)).
* **metrics**: Optional, string or `metric_dict_type`. Defines the metric used for evaluating the network. Defaults to "loss". If string, currently supports "loss" or "accuracy".
* **batch_size**: Optional, integer. The number samples in a batch.
* **verbose**: Optional, integer. Verbosity level.

***
### `train` procedure
```
call network_type%train(
                        input, output,
                        num_epochs, batch_size,
                        addit_input=None, addit_layer=None,
                        plateau_threshold=0.01, shuffle_batches=.true.,
                        batch_print_step=20, verbose=0
)
```
Trains the network on input and output data.
#### Arguments
* **input**: Real. Input data.
* **output**: Real. Expected output data.
* **num_epochs**: Integer. The maximum number of epochs to train over.
* **batch_size**: Optional, integer. The number samples in a batch. **DEPRECATED**
* **addit_input**: Optional, 2D array (features x samples). Additional input data.
* **addit_layer**: Optional, integer. Layer at which to insert the additional input data.
* **plateau_threshold**: Optional, real. Threshold for identifying learning plateau.
* **shuffle_batches**: Optional, boolean. Defines whether to shuffle batch order each epoch.
* **batch_print_step**: Optional, integer. Step size between batch training information printing.
* **verbose**: Optional, integer. Verbosity level.

***
### `test` procedure
```
call network_type%test(
                       input, output,
                       addit_input=None, addit_layer=None,
                       verbose=0
)
```
Tests the network on input and output data.
#### Arguments
* **input**: Real. Input data.
* **output**: Real. Expected output data.
* **addit_input**: Optional, 2D array (features x samples). Additional input data.
* **addit_layer**: Optional, integer. Layer at which to insert the additional input data.
* **verbose**: Optional, integer. Verbosity level.

***
### `predict` procedure
```
network_type%predict(
                     input,
                     addit_input=None, addit_layer=None,
                     verbose=0
)
```
Predicts output data using the trained network based on the provided input data.
#### Arguments
* **input**: Real. Input data.
* **addit_input**: Optional, 2D array (features x samples). Additional input data.
* **addit_layer**: Optional, integer. Layer at which to insert the additional input data.
* **verbose**: Optional, integer. Verbosity level.
#### Returns
A rank 2 array (outputs x samples) of predictions.


***
### `forward` procedure
```
call network_type%forward(input, addit_input=None, layer=None)
```
Performs one forward propagation of the input data through the entire network.
#### Arguments
* **input**: Real. Input data.
* **addit_input**: Optional, 2D array (features x samples). Additional input data.
* **layer**: Optional, integer. Layer at which to insert the additional input data.

***
### `backward` procedure
```
call network_type%backward(input, output)
```
Performs one backward propagation of the input data through the entire network.
#### Arguments
* **input**: Real. Input data.
* **output**: Real. Loss values (errors) associated with each output of the final layer of the network.

***