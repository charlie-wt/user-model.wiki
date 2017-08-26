### The mapping module contains functions that utilise various mapping services to gain geographical data.
It's mainly for use by functions in the `heuristics` module, but you can use it to customise what types of points of interest are looked for.

##### dist
```python
dist(loc1, loc2, prnt=False)
```
Gets the walking distance between two `(latitude, longitude)` tuples.

*Note:* requires an OSRM HTTP server to be running at `localhost:5000`, and the [`osrm-py`](pypi.python.org/pypi/osrm-py/) module.

##### alt
```python
alt(loc, prnt=False)
```
Gets the altitude of a `(latitude, longitude)` tuple.

*Note:* requires the [`SRTM.py`](https://pypi.python.org/pypi/SRTM.py/) module.

##### poi
```python
poi(loc, radius=100, prnt=False)
```
Finds the number of points of interest within `radius` metres of `loc`.

The [OverPass API](http://www.overpass-api.de) is used for the query.

What is considered a 'point of interest' is determined by the `features` dictionary in the `mapping` module, and is a subset of OpenStreetMap's [Map Features](http://wiki.openstreetmap.org/wiki/Map_Features). This dictionary can be changed to find different points of interest.

*Note:* Sending requests to the OverPass API has been found to be disproportionately slow. It is recommended to use a cache (and save it to a file for later) if you want to use this metric.