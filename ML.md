### The ml module is used for training machine learning models, for use by rankers.


##### logreg
```python
logreg(ppr, cache=None, learning_rate=0.01, epochs=100, batch_size=1, num_folds=1, train_prop=0.9, random_weights=False, convergence_threshold=0.0001, exclude_poi=False, prnt=False)
```
Generates a logistic regression model (using L2 regularisation), where the outputs for an input represent the confidence the page will be chosen, and the confidence the page will not be chosen.

`ppr` is a `paths_per_reading` dictionary (as output by `importer.path_pages_from_json` or `importer.filtered_paths_from_json`).
Most of the other options pertain to the learning:

- `learning_rate` is how quickly the weights of each feature change at each step.
- `epochs` is how many times the learner will go through the entire training set and use it to update the weights of the model.
- `batch_size` is the number of inputs that will be used at once to update the weights of the model. If it is set to 1, for instance, inputs will be processed one at a time and after each input the weights will be updated. If it is set to `None`, the batch size will be that of the whole input set - every input will be lumped together and used to update the weights.
- `num_folds` is the number of folds to use to cross-validate the model. If `num_folds` is left as 1, cross validation will not be used and instead `train_prop` will be used to split the training and testing sets.
- `train_prop` is the proportion (from 0 to 1) of the input set that will be used to train. The rest will be used to test. If `num_folds` is set to something other than one, this value is ignored.
- `random_weights` is a boolean that determines whether the weights of the model are initialised randomly, or as zeros.
- `convergence_threshold` is the minimum change in the cost function of the model - if the error of the model changes from one step to the next by an amount less than `convergence_threshold`, then the model can be assumed to have converged, and the iterations finish early. If this value is <= 0 or `None`, convergence is not checked and the full number of epochs run.

If the `exclude_poi` option is set, the `points_of_interest` heuristic will not be used. This is because the queries to get this information take far longer than any other part of the program, and so are not useful for testing. However, if you load in a `Cache` from a file, this can be left as `False` with no increase in time.

##### linreg
```python
linreg(ppr, cache=None, learning_rate=0.01, epochs=100, batch_size=1, num_folds=1, train_prop=0.9, random_weights=False, convergence_threshold=0.0001, exclude_poi=False, prnt=False)
```
Generates a linear regression model, where the output for an input represents the confidence the page will be chosen.

The parameters and their meanings are identical to that of `logreg`.

##### nn
```python
nn(ppr, cache=None, learning_rate=0.01, epochs=100, batch_size=None, num_hidden_layers=2, hidden_layer_size=5, num_folds=1, train_prop=0.9, convergence_threshold=0.0001, exclude_poi=False, prnt=False)
```
Trains a feedforward neural network on the model, using [ReLU](https://en.wikipedia.org/wiki/Rectifier_(neural_networks)) activation and the [Adam](https://arxiv.org/abs/1412.6980v8) optimizer.

Most of the parameters are identical to that of `logreg` and `linreg`, except with the addition of:
`num_hidden_layers`, which controls the number of hidden layers.
`hidden_layers_size`, which determines how many neurons are in each of the hidden layers.

___
#### auxiliary & helper functions

##### formalise
```python
formalise(ppr, cache=None, prnt=False, normalise=True, excluse_poi=False, enforce_ordering=True)
```
The formalise function is used to take a `paths_per_reading` dictionary (as output by `importer.path_pages_from_json` or `importer.filtered_paths_from_json`) and put it into a format interpretable by the machine learning algorithms - `(xs, ys)`.

`xs` is a list containing every input vector (one vector for each page that can be chosen at every point of choice in every story).

`ys` is a list of corresponding outputs - 1 if the page was chosen, and 0 if not.

The input vectors contain an entry for the `walk_dist`, `visits`, `altitude`, `points_of_interest` and `mention` heuristics, as well as the corresponding rankings by these heuristics against other pages visible at the same point in the reading.

If the `normalise` option is set, each the values of each feature in the input vector are normalised.

If the `exclude_poi` option is set, the `points_of_interest` heuristic will not be used. This is because the queries to get this information take far longer than any other part of the program, and so are not useful for testing.

If the `enforce_ordering` option is set, the readings will be given a consistent ordering before processing. This lets you get consitently learned models.

##### make input
```python
make_input(story, user, pages, cache=None, exclude_poi=False)
```
Used for turning a list of pages (representing the pages available to the user at a certain point) into a list of input vectors, containing heuristic values and ranking according to them.

If the `exclude_poi` option is set, the `points_of_interest` heuristic will not be used. This is because the queries to get this information take far longer than any other part of the program, and so are not useful for testing.

##### normalise inputs
```python
normalise_inputs(inputs, in_means=None, in_stddevs=None, out_means=None, out_stddevs=None)
```
takes a list of values as output by `formalise`, and normalises them by feature.

If `in_means` and/or `in_stddevs` are set, then these values will be used as the mean and standard deviation to normalise the values.
If `out_means` and/or `out_stddevs` are set, then the mean and/or standard deviation of `inputs` will be output to these values for use elsewhere.

##### one hot
```python
one_hot(data, num_classes=None)
```
Takes a list of class labels, and outputs a probability distribution where every probability is 0 except for the probability of the class label which is 1.

##### batches
```python
batches(data, batch_size)
```
Takes a big list of data and splits it into many batches.