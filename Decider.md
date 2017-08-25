### The decider module contains functions to decide what page to move to in a traversal, given a score distribution as output by a ranker function.

##### best
```python
best(pages, options)
```
Simply chooses the page with the highest score.

##### rand
```python
rand(pages, options)
```
Generates a random number, and uses the scores as a probability distribution from which to choose the page. Higher scored pages will still be chosen more often, but there will be some variance.