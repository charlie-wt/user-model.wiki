### The exporter module contains various functions to output different results and data structures to a csv or json file.


##### paths per reading to csv
```python
paths_per_reading_to_csv(ppr, filename='mypaths_per_reading', prnt=False)
```
Exports a `paths_per_reading` dictionary (as output by `importer.path_pages_from_json` and `importer.filtered_paths_from_json`) to a csv file.

Format:
```
reading1.id, reading1.page1.id, ..., reading1.pageN.id
                       ...
readingN.id, readingN.page1.id, ..., readingN.pageN.id
```

##### paths to csv
```python
paths_to_csv(stores, filename='mypaths', prnt=False)
```
Exports lists of pages to a csv file.

Format:
```
path1.page1.id, ..., reading1.pageN.id
                ...
pathN.page1.id, ..., pathN.pageN.id
```

##### path to csv
```python
path_to_csv(stores, filename='mypath', prnt=False)
```
Exports a single list of pages to a csv file.

Format:
```
path1.page1.id, ..., reading1.pageN.id
```

##### stores to csv
```python
stores_to_csv(stores, story, filename='mystores', prnt=False)
```
Exports a list of stores to a csv file, each one separated by an empty row. If a page has no probability, it was not visible at that point.

Format:
```
          page, probability of going to page...
              ,   page1.id,   page2.id,   page3.id,   page4.id,   ...,   pageN.id
path1.page1.id,        0.2,           ,        0.6,        0.2,   ...,           
path1.page2.id,        0.1,        0.3,           ,        0.4,   ...,        0.1
                                             ...
path1.pageN.id,        0.3,           ,           ,           ,   ...,        0.6

path2.page1.id,        0.2,           ,        0.6,        0.2,   ...,           
                                             ...
```

##### store to csv
```python
store_to_csv(store, story, filename='mystore', prnt=False)
```
Exports a single store to a csv file. If a page has no probability, it was not visible at that point.

Format:
```
          page, probability of going to page...
              ,   page1.id,   page2.id,   page3.id,   page4.id,   ...,   pageN.id
path1.page1.id,        0.2,           ,        0.6,        0.2,   ...,           
path1.page2.id,        0.1,        0.3,           ,        0.4,   ...,        0.1
                                             ...
path1.pageN.id,        0.3,           ,           ,           ,   ...,        0.6
```

##### cache to csv
```python
cache_to_csv(cache, filename='mycache', prnt=False)
```
Exports a cache to a csv file.

Format:
```
info_type1,        page,  other_page,   value
info_type1,        page,  other_page,   value
                     ...
info_type2,        page,       value
info_type2,  other_page,       value
                     ...
```

##### regression to csv
```python
regression_to_csv(reg, filename='myregression', prnt=False)
```
Exports regression parameters (list/matrix of weight & biases) to a csv file.

Format:
```
weight[0][0], weight[0][1],  ...,   weight[0][N]
                     ...
weight[N][0], weight[N][1],  ...,   weight[N][N]

     bias[0],      bias[1],  ...,        bias[N]
```

If the regression is linear, there should only be one column. If it is logistic, there should only be two (as there are only two output classes).

##### logreg to csv
```python
logreg_to_csv(reg, filename='mylogreg', prnt=False)
```
Exports logistic regression parameters (matrix of weight & biases) to a csv file.
Is an alias for `regression_to_csv`, and thus has the same format.

##### linreg to csv
```python
linreg_to_csv(reg, filename='mylinreg', prnt=False)
```
Exports linear regression parameters (list of weight & biases) to a csv file.
Is an alias for `regression_to_csv`, and thus has the same format.

##### nn to csv
```python
nn_to_csv(reg, filename='mylogreg', prnt=False)
```
Exports a neural network to a csv file.

Format:
```
w1,    ...,    ..., ...,   ...,   ...
w1, weight, matrix, for, first, layer
w1,    ...,    ..., ...,   ...,   ...
          ...repeat to wN...
b1,   bias, vector, for, first, layer
          ...repeat to bN...
```

##### cache to json
```python
cache_to_json(cache, filename='mycache', prnt=False)
```
Exports a cache to a json file.

Format:
```
{
	"info_type1": {
    	"page1.id": {
	    	"other_page1.id": val,
	              ...
	    	"other_pageN.id": val,
        }
        ...
        "pageN.id": {
	    	"other_page1.id": val,
	              ...
	    	"other_pageN.id": val,
        }
    }
	"info_type2": {
    	"page1.id": val,
              ...
    	"pageN.id": val,
    }
}
```

##### stores to json
```python
stores_to_json(stores, filename='mystores', prnt=False)
```
Exports a list of stores to a json file.

Format:
```
[
	[
    	{
        	"options": {
            	"other_page1.id": val,
                ...
            	"other_pageN.id": val,
            },
            "page": current_page1.id
        },
        ...
        {
        	"options": {
            	"other_page1.id": val,
                ...
            	"other_pageN.id": val,
            },
            "page": current_pageN.id
        },
    ]
    ... repeat for N readings.
]
```

##### store to json
```python
store_to_json(store, filename='mystore', prnt=False)
```
Exports a single store to a json file.

Is a simple alias to `stores_to_json`, and so has the same format.

##### compare paths to csv
```python
compare_paths_to_csv(store1, store2, filename='compare paths', prnt=False)
```
Exports the results of `analyser.compare_paths` to a csv file.

##### path similarity to csv
```python
path_similarity_to_csv(store1, store2 filename='path similarity', prnt=False)
```
Exports the results of `analyser.path_similarity` to a csv file.

##### page visits to csv
```python
page_visits_to_csv(story, stores, filename='page visits', prnt=False)
```
Exports the results of `analyser.page_visits` to a csv file.

Format:
```
page1.id, num_visits
        ...
pageN.id, num_visits
```

##### most visited to csv
```python
most_visited_to_csv(story, stores, filename='most visited', prnt=False)
```
Exports the results of `analyser.most_visited` to a csv file.

Format:
```
 most_popular_page.id, prop_visits
        ...
least_popular_page.id, prop_visits
```

##### get unreachables to csv
```python
get_unreachables_to_csv(story, stores=None, cache=None, filename='get unreachables', prnt=False)
```
Exports the results of `analyser.get_unreachables` to a csv file.

##### distance travelled to csv
```python
distance_travelled_to_csv(story, stores, filename='distance travelled', prnt=False)
```
Exports the results of `analyser.distance_travelled` to a csv file.

##### branching factor to csv
```python
branching_factor_to_csv(story, stores, filename='branching factor', prnt=False)
```
Exports the results of `analyser.branching_factor` to a csv file.

##### measure ranker to csv
```python
measure_ranker_to_csv(story, stores, filename='measure ranker', prnt=False)
```
Exports the results of `analyser.measure_ranker` to a csv file.

Format:
```
0, proportion_of_times_taken_in_logs
1, proportion_of_times_taken_in_logs
              ...
N, proportion_of_times_taken_in_logs
```
(where N is the highest (worst) ranking any page was given).

___
#### auxiliary & helper functions

##### clip filename
```python
clip_filename(filename, extension)
```
If the supplied `filename` string contains an extension, remove it and put the correct `extension` there. If it doesn't have any extension there, add `extension`.

##### page id
```python
page_id(page)
```
Get the ID of a 'page'. If the supplied page is not a `Page` (such as if it represents the option to quit, or the state of not being at a page at the start of a story), return some other relevant string.