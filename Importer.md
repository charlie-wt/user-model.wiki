### The importer module contains a bunch of functions to import various things from JSON or csv files where appropriate.

##### story from json
```python
story_from_json(filename, prnt=False)
```
Imports a story in JSON format from the specified file.

##### stories from json
```python
stories_from_json(filenames, prnt=False)
```
Imports a list of stories in their JSON formats from the specified files. 

##### path events from json
```python
path_events_from_json(filename, stories, legacy=False, prnt=False)
```
Gets all the `logEvents` from a user log JSON file that pertain to moving between pages, and returns them. This may be preferable to `path_pages_from_json` since this format retains the time at which each page was visited, but in most cases `path_pages_from_json` or `filtered_paths_from_json` would be preferred.

`stories` is a `Story` or a list of `Story`s. Only readings from the specified `stories` will be loaded in; others will be ignored.

Setting `legacy` to `True` allows importing of logs in the old format.

The events are returned as a dictionary, in the following format:
```python
events_per_reading = {
    Reading1: [LogEvent1, LogEvent2, ..., LogEventN],
    Reading2: [LogEvent1, LogEvent2, ..., LogEventN],
}
```
Where each key is a `Reading` object, and each element in the values are `LogEvent`s.

##### path pages from json
```python
path_pages_from_json(filename, stories, legacy=False, prnt=False)
```
Similar to `path_events_from_json`, but the paths are formed of `Page` objects instead of `logEvent`s. The returned `paths_per_reading` dictionary is useful to other functions.

##### filtered paths from json
```python
filtered_paths_from_json(filename, stories, legacy=False, demo_mode=False, prnt=False)
```
Returns a `paths_per_reading` dictionary from the specified files, but first attempts to filter out any impossible readings. Additionally, if `demo_mode` is left `False`, the function will try to filter out any demo mode readings. If it is set to 	`True`, it will filter out *non*-demo mode readings.

`filename` can be a single file, or a list. In this case the `legacy` argument will decide whether to treat the file as having the `legacy` format. `filename` can also be a dictionary, with the following format:
```python
{ filename: is_legacy, ... }
```
Where `is_legacy` is a bool. This allows you to load in both legacy and non-legacy log files at the same time.

The demo mode filter uses the default maximum walkspeed of 5 metres per second, but if you want to change this you'll have to use `path_events_from_json` then pipe the output through [`analyser.filter_readings`](https://github.com/charlie-wt/user-model/wiki/Analyser#filter-readings).

##### cache from csv
```python
cache_from_csv(filename, prnt=False)
```
Loads in a `Cache` from a `.csv` file as exported by `exporter.cache_to_csv`. Useful for not having to calculate heuristics every time the program is run.

##### caches from csv
```python
caches_from_csv(filenames, prnt=False)
```
Loads in many `Cache`s from their `.csv` files as exported by `exporter.cache_to_csv`. Returns the `Cache`s in a list.

##### cache from json
```python
cache_from_json(filename, prnt=False)
```
Similar to above, but uses the JSON format.

##### caches from json
```python
caches_from_json(filenames, prnt=False)
```
Loads in many `Cache`s from their `.json` files as exported by `exporter.cache_to_json`. Returns the `Cache`s in a list.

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
merge_paths_per_readings(pprs)
```
Takes a list of `paths_per_reading` dictionaries (as output by `path_pages_from_json` or `filtered_paths_from_json`) and merges them into one. Useful if you have old & new logs you wish to analyse together.

*Note*: this is performed automatically by `filtered_paths_from_json`, if you give it multiple files.

___
#### auxiliary & helper functions

##### other things from json
`page_from_json(json)`, `function_from_json(json)`, `condition_from_json(json)` and `location_from_json(json)` are all used by `story_from_json` to create objects for the different components from a story. They each take a dictionary representing the json, and don't read files. `log_event_from_json(json, legacy=False)` is used by `path_events_from_json` for a similar purpose.

##### num
```python
num(string)
```
Takes a string and returns its number (`int` or `float`) representation where applicable, but returns the string if it can't.