```plaintext
random_setup(
   seed,
   num_seed,
   restart,
   already_initialised
)
```

The `random_setup` procedure offers a method of handling the random number generator seed. This procedure is useful for consistency purposes to ensure same initialisation as with previous runs using the ATHENA library. If `seed` argument is provided, the random number generator will be initialised using that value as the seed. If `num_seed` is provided, it extends the random number generator to that length. If both are provided and seed is either scalar, or a list of length 1 or `num_seed`, then seed is used to populate all elements of the random number generator. If `seed` is not provided, then the system clock will be used for seeding.

This is a procedure that initialises the random seed if called for the first time in a program.

#### Arguments

* **seed**: Optional. Random seed
* **num_seed**: Optional. An integer scalar. Length of seed vector.
* **restart**: Optional. Boolean whether to restart seed initialisation.
* **already_initialised**: Optional. Boolean whether seed already initialised.