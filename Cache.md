### The cache module defines Cache, which stores calculated heuristic values for pages.
It is highly recommended to use a cache, to avoid redundant calculations. They can also be exported and imported to/from files with their respective functions in the `exporter` and `importer` modules.

##### merge
```python
merge(caches)
```
Takes a list of caches, and merges them into one. Useful for processing the output of `importer.caches_from_csv` and `importer.caches_from_json`, to get one mega-cache.