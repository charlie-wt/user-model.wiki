### The importer module contains a bunch of functions to import various things from JSON or csv files where appropriate.

##### story from json
```python
story_from_json(filename, prnt=False)
```
Imports a story in JSON format from the specified file. 

##### path events from json
```python
path_events_from_json(filename, story=None, legacy=False, prnt=False)
```
Gets all the `logEvents` from a user log JSON file that pertain to moving between pages, and returns them. This may be preferable to `path_pages_from_json` since this format retains the time at which each page was visited, but in most cases `path_pages_from_json` or `filtered_paths_from_json` would be preferred.

If `story` is specified, only events from the given story are returned. Otherwise, all events from ever story are returned.

Setting `legacy` to `True` allows importing of logs in the old format.

##### path pages from json
```python
path_pages_from_json(filename, story, legacy=False, prnt=False)
```
Similar to `path_events_from_json`, but returns a list of `Page` objects instead of `logEvents`. Returns a `paths_per_reading` dictionary, which is useful to other functions.

`story` must be specified here, in order to generate `Page` objects.

##### filtered paths from json
```python
filtered_paths_from_json(filename, story, legacy=False, prnt=False)
```
Returns a `paths_per_reading` dictionary from the specified file, but first attempts to filter out any impossible or demo-mode readings. This uses the default maximum walkspeed of 5 metres per second, but if you want to change this you'll have to use `path_events_from_json` then pipe the output through `analyser.filter_readings` (described elsewhere).

##### cache from csv
```python
cache_from_csv(filename, prnt=False)
```
Loads in a `Cache` from a `.csv` file as exported by `exporter.cache_to_csv`. Useful for not having to calculate heuristics every time the program is run.

##### cache from json
```python
cache_from_json(filename, prnt=False)
```
Similar to above, but uses the JSON format.

##### stores from csv
```python
stores_from_csv(filename, prnt=False)
```
Similar to `cache_from_csv`, but reads in stores (as output by `traverse` or `traverse_log`).

##### stores from json
```python
stores_from_json(filename, prnt=False)
```
Similar to above, but uses the JSON format.

##### merge paths per readings
```python
merge_paths_per_readings(ppr1, ppr2)
```
Takes two `paths_per_reading` dictionaries (as output by `path_pages_from_json` or `filtered_paths_from_json`) and merges them into one. Useful if you have old & new logs you wish to analyse together.

___
#### auxiliary & helper functions

##### other things from json
`page_from_json(json)`, `function_from_json(json)`, `condition_from_json(json)` and `location_from_json(json)` are all used by `story_from_json` to create objects for the different components from a story. They each take a dictionary representing the json, and don't read files. `log_event_from_json(json, legacy=False)` is used by `path_events_from_json` for a similar purpose.

##### num
```python
num(string)
```
Takes a string and returns its number (`int` or `float`) representation where applicable, but returns the string if it can't.