### The record module contains the Record class, which contains information on state that is built up to make the output of a traversal
The `store`s that are output by `traverser.traverse` and `traverser.traverse_log` are simply lists of `Record`s.

They are used make a more rich description of a traversal than just a list of pages.

##### Record
```python
class Record(page, options)
```
An instance of the `Record` class contains two main components: `page` and `options`.

`page` is a `Page` object, describing the page the user is at at that point in the traversal.

`options` is a dictionary:
```python
options = {
	Page1: 0.2,
    Page2: 0.4,
    Page3: 0.3,
    Page4: 0.1
}
```
Each key is a `Page`, representing a choice of where the user could go next. Its value is either the score given to it by the chosen ranker function (in the case of simulated readings) or the proportion of people that chose *that* page after passing the current page.

#### auxiliary & helper functions

##### fill options
```python
fill_options(options, visible)
```
If there are pages in the `visible` list that have no entry in `options`, add them with a score of 0.

##### add
```python
add(store, page, options, visible=None)
```
Make a new `Record` out of `page` and `options`. If `visible` is set, use it with `fill_options` to fill out any extra entries. Add the new `Record` to the `store`.