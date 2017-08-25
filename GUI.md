### The gui module contains various functions to draw results in a GUI window.

#### Individual components
For each main GUI component, there is a function to create a window and display it, and another to simply generate a matplotlib subplot which can be integrated into a larger window if wanted.

There are four main GUI components that can be drawn:

##### Visit Proportions

This is a bar chart showing how many times per reading each page was taken. The pages can be sorted either in the order they appear in the story's json file, or by number of visits (from high to low). You can either use readings from a simulation, from logged readings, or from both (stacked on the same chart).

To draw in a window:
```python
visit_proportions(story, sim_store=None, ppr=None, sort='')
```
`ppr` is a `paths_per_reading` dictionary. If `sort` is set to `'story'`, the pages will be sorted by when they appear in the story json. Otherwise, they'll be sorted by number of visits (descending).

To generate the plot only:
```python
visit_proportions_plot(ax, story, sim_store=None, ppr=None, sort='')
```
Where `ax` is the matplotlib subplot you wish to use to store this plot.

##### Text Info

Some basic textual info on a story:
- Number of readings
- Step ahead prediction accuracy of a given ranker function
- Average distance travelled, per reading
- Branching factor
- Unreachable pages

To draw in a window:
```python
text_info(story, ppr=None, stores=None, sim_store=None, ranker=None, cache=None)
```
For any ommitted arguments, their associated pieces of text info will simply not be drawn.

To generate the plot only:
```python
text_info_plot(ax, story, ppr=None, stores=None, sim_store=None, ranker=None, cache=None)
```
Where `ax` is the matplotlib subplot you wish to use to store this plot.

##### Path Comparison

Two side-by-side lists of pages visited in two readings (usually a simulation and a log-based reading), for comparison. A numerical score of path similarity is also displayed.

To draw in a window:
```python
path_comparison(story, sim_store, log_store)
```

To generate the plot only:
```python
path_comparison_plot(ax, story, sim_store, log_store)
```
Where `ax` is the matplotlib subplot you wish to use to store this plot.

##### Ranker Measure

A bar chart showing for rankings given by a ranker function (0 = best, going upwards), how many times was a page with this ranking chosen most in the logs?
Generally speaking, more weighting towards 0 means a more accurate ranker.

To draw in a window:
```python
measure_ranker(story, ppr, ranker, cache=None)
```
Where `ppr` is a `paths_per_reading` dictionary.

To generate the plot only:
```python
measure_ranker_plot(ax, story, ppr, ranker, cache=None)
```
Where `ax` is the matplotlib subplot you wish to use to store this plot.

#### Composites
There are two functions which can be used to draw many of these components together in a window.

##### Show Main Three

```python
show_main_three(story, ppr, stores, sim_store, log_store, ranker, cache=None)
```
This will show the main three metrics used to compare logs and simulation.

##### Show All

```python
show_all(story, ppr=None, stores=None, sim_store=None, log_store=None, ranker=None, cache=None)
```
This will show every component together.

___
#### auxiliary & helper functions

```python
hide_graph_stuff(ax)
```
Hides axis label and ticks from a subplot, for the non-graph components.