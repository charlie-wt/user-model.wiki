### The printer module contains functions for printing various things to the console.
It's mainly used internally by other functions (when their `prnt` options are set to `True`), so this will rarely be used on its own.

##### print all paths
```python
print_all_paths(stores, story=None, print_id=False)
```
Prints a list of the pages taken in stores (the output of `traverser.traverse` and `traverser.traverse_log`). If `print_id` is left as `False`, only the page names are printed. If it is `True`, the pages' IDs are also printed. Setting `story` to a Story simply prints an extra title at the top.

##### print pages
```python
print_pages(pages, story=None, print_id=False)
```
Prints a list of pages by name. Also works with a `store` (the output of `traverser.traverse` and `traverser.traverse_log`). If `print_id` is `True`, page IDs are also printed. If `story` is set, a title line is also printed.

##### print paths per reading
```python
print_paths_per_reading(story, paths_per_reading)
```
Prints a `paths per reading` dictionary (the output of `importer.path_pages_from_json` and `importer.filtered_paths_from_json`).

##### print events per reading
```python
print_events_per_reading(story, events_per_reading
```
Prints an `events_per_reading` dictionary (the output of `importer.path_events_from_json`).

##### print store
```python
print_store(store)
```
Prints a store, as output by `traverser.traverse` and `traverser.traverse_log`.

##### print sim log comparison
```python
print_sim_log_comparison(sim_path, log_path)
```
Prints the paths from a simulated traversal and a log-based traversal side-by-side, for comparison. `sim_path` and `log_path` can be the direct outputs of `traverser.traverse` and `traverser.traverse_log`, or just the list of pages.

#### Functions used internally by other parts of the system

##### print story
```python
print_story(story, reading=None)
```
Prints out the name and ID of a story, as well as a basic count of its various parts - pages, conditions, functions, locations, and (if reading is not `None`) variables.

Used by `importer.story_from_json`.

##### print user state
```python
print_user_state(user)
```
Prints out the current Page and location (lat, lon) of the user.

Used by `traverser.traverse`.

##### print visible
```python
print_visible(vis, story, us=None)
```
Prints the currently visible pages of the `story` (contained in `vis`), and (if `us`,a User, is not `None`) how far away they are from the user in a straight line.

Used by `traverser.traverse`.

##### print page ranking
```python
print_page_ranking(pages, probs)
```
Prints a list of pages and their probabilities. Doesn't do any ordering on its own - assumes the input is of the desired ordering.

used in `decider.best` and `decider.rand`, if `decider.prnt` is set to `True`.

##### print options
```python
print_options(options, page)
```
Prints the `options` from the given `page`. Similar to `print_page_ranking`, but takes an `options` dictionary as output by a ranker.

Used by `traverser.traverse_log`.

##### print walk full options
```python
print_walk_full_options(visible, options, allow_quitting)
```
Prints the visible pages, options taken by users and their intersection for a log-based traversal.

Used by `traverser.traverse_log`.

##### print cache
```python
print_cache(cache)
```
Prints the entire contents of a heuristics cache.

Used by `importer.cache_from_csv` and `importer.cache_from_json`.

##### print filtered paths count
```python
print_filtered_paths_count(stories, ppr, demo_mode)
```
Prints a list of story names, and how many readings were found after putting them through `importer.filtered_paths_from_json`.

##### print stories
```python
print_stories(stories)
```
Prints a list of story names.

___
#### auxiliary & helper functions

##### pc
```python
pc(num, dec=0)
```
Converts a number (from 0 to 1) to a percentage string, with `dec` decimal places.

##### fmt
```python
fmt(num, dec=0, suf='')
```
Rounds a number to `dec` decimal places, and returns a string with the suffix `suf`.

##### truncate
```python
truncate(word, length=16, ellipses=True)
```
Truncates a string to `length` characters maximum. If `ellipses` is set, then words longer than the maximum length get their last three characters replaced by '...' .