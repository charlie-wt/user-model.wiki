### The analyser module contains several functions that can be used to analyse stories, logged readings and simulations.

##### compare paths
```python
compare_paths(story, store1, store2, prnt=False)
```
Takes two stores (as output by `traverse` or `traverse_log`) and finds the edit distance between the pages taken to get a metric of difference.

##### path similarity
```python
path_similarity(story, store1, store2, prnt=False)
```
Similar to `compare_paths`, but uses the edit distance to find the degree of similarity between two stores.

##### page visits
```python
page_visits(story, stores, prnt=False)
```
Finds how many times each page was visited, for a number of readings.
Note: this function returns a *total count*. If you want to find the number of visits *per reading*, you would need to then divide the result of this function by `len(stores)`.

##### most visited
```python
most_visited(story, stores, prnt=False)
```
Similar to `page_visits`, but returns a list of tuples containing `(page, proportion_of_visits_to_this_page)` that is ordered by the number of visits from high to low.

##### log most visited
```python
log_most_visited(story, ppr, prnt=False)
```
Similar to `most_visited`, but takes a `paths_per_reading` dictionary instead of a `store` from a traversal.

##### get unreachables
```python
get_unreachables(story, stores=None, cache=None, prnt=False)
```
Tries to find any unreachable pages in the story from a number of readings. If `stores` is not specified, 150 random traversals will be done.
Returns a list of the unreached pages.

##### distance travelled
```python
distance_travelled(story, stores, prnt=False)
```
Returns a list of the distance travelled (in metres) for each reading in `stores`.
To get the average distance travelled per reading, you would then have to do:
```python
distances = analyser.distance_travelled(story, stores)
average_distance = sum(distances)/len(distances)
```

##### branching factor
```python
branching_factor(story, stores, prnt=False)
```
Uses a bunch of readings to determine the *branching factor* of a story; that is, the average number of options from each page.

##### filter readings
```python
filter_readings(epr, speed_threshold=5, legacy=False, demo_mode=False, prnt=False)
```
Takes in an `events_per_reading` dictionary (as returned by `importer.path_events_from_json`), tries to filter out any readings that are invalid or may have been done/not done in demo mode, and returns a `paths_per_reading` dictionary (as would be returned by `importer.path_pages_from_json`).

The `speed_threshold` defines the maximum walking speed willing to be taken as a real reading, in metres per second.

`legacy` should be set to true if the readings were taken from a log in the old ('card'-based) format.

`demo_mode` decides whether to keep only real readings (if `False`), or whether to keep only demo mode readings (if `True`).

It is recommended to use `importer.filtered_paths_from_json` instead of this to import and filter the readings in one step.

##### readings by stories
```python
readings_by_stories(paths_per_reading, stories, prnt=False)
```
Takes a `paths_per_reading` dictionary (as output by `importer.path_pages_from_json` or `importer.filtered_paths_from_json`), and returns only those readings that were of one of the specified `stories` (a list of `Story` objects).

##### measure ranker
```python
measure_ranker(story, ppr, ranker, cache=None, prnt=False)
```
Compares how the output of a given ranker function compares with the popularity of options taken in the logs.

Takes a `paths_per_reading` dictionary and a ranker function. Then, steps through each reading and at each point, find out the ranking of the page that was chosen most in the logs. A result of 0 means the ranker was more accurate. A higher result would mean it was less so.

Returns a list, where the number at each index represents the proportion of times the page most taken in the logs had this ranking (for instance, if `results[0]` is 0.5, that means half the time, the page most taken in the logs was also given the best ranking by the ranker function. If `results[1]` is 0.2, then 20% of the time the page most taken in the logs was given the second highest ranking by the ranker function and so on).

___
#### auxiliary & helper functions

##### levenshtein
```python
levenshtein(s1, s2)
```
Computes the Levenshtein Distance (aka edit distance) between two strings.

##### levenshtein similarity
```python
levenshtein_similarity(s1, s2)
```
Also gets the edit distance between two strings, but returns a result that represents the degree of similarity instead of the degree of distance.