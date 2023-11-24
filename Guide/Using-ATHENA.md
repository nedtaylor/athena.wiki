NOT YET MADE

This page details how to setup up and initialise a network model within a Fortran program using the ATHENA library.

As discussed elsewhere, the ATHENA library can be imported using

```plaintext
use athena
```

Now, we have access to the network model, data augmentation/normalisation procedures, optimisers, and metrics.

# Model initialising

To initialise a model, we need to initialise a `network_type` derived type variable. From here onwards, we will use the `network` as the name for the model variable. In our variable initialisation we need the following statement:

```plaintext
type(network_type) :: network
```

To add layers to the network, we need to call the following procedure

```plaintext
call network%add(LAYER_TYPE)
```

where `LAYER_TYPE` is the chosen type of the layer. The list of available layer derived types can be found \[here\](derived-types).

Here is an example of setting up a simple 3-layer dense/full neural network, with two layers being hidden layers (the first with 10 neurons, and the second with 2).

```plaintext
call network%add(full_layer_type(num_outputs=10))
call network%add(full_layer_type(num_outputs=2))
```

Note, we don't need to define the first (input) layer as its neurons are simply equal to each of the input features.

Whilst we have finished adding layers to the network, we must first define the optimiser. The following variable initialisation must be included at the start of the program or procedure:

```plaintext
type(optimiser_type) :: optimiser
```

We then need to initialise the learning rate parameter within the optimiser.

```plaintext
optimiser % learning_rate = 0.01
```

For a more detailed description for the optimiser derived type and its parameters can be found \[here\](guide/learning-parameters).

We now have the minimum of what is needed to compile our network.

```plaintext
call network%compile(optimiser=optimiser, loss_method="categorical_crossentropy", metrics="loss")
```

# Model training

With the model compiled, we can now train it on dataset features, `TRAIN_DATA`, and dataset labels, `TRAIN_LABELS`. To call training, we use the following procedure:

```plaintext
call network%train(TRAIN_DATA, TRAIN_LABELS, NUM_EPOCHS, BATCH_SIZE)
```

Here, `NUM_EPOCHS` and `BATCH_SIZE` are integers defining the number of epochs and batch size for learning on the training dataset, respectively.

Models can be trained and tested on integer and float datasets, of any rank/dimension.

# Model printing

The weights and biases (and other necessary features) can be printed to a file using the following procedure:

```plaintext
call network%print(file="network.out")
```

# Model testing

The model testing is very similar to the model training. We instead train on dataset features `TEST_DATA`, and dataset labels `TEST_LABELS`.

```plaintext
call network%test(TEST_DATA, TEST_LABELS)
```

Having followed this guide, one should be able to set up, train and print, and test a network model using the ATHENA library.