### The heuristics module contains functions that calculate information based on pages.
They functions are only really used by ranker functions, so you probably won't need to interact directly with them unless you want to define new rankers.

##### distance
```python
distance(page, user, story, cache=None)
```
Straight line, 'as the crow flies' distance between the user and the page, in metres.
If the page has no location, this distance will be 0.

##### visits
```python
visits(page, user, story=None, cache=None)
```
The number of times a page has been visited already in the current reading.

##### walk_dist
```python
walk_dist(page, user, story, cache=None)
```
Walking distance between the user and the page as calculated by the OSRM routing machine, in metres.
If the page has no location, this distance will be 0.
Note: using this heuristic requires that an OSRM HTTP server be running at `localhost:5000`.

##### altitude
```python
altitude(page, user, story, cache=None)
```
The altitude of a page's location in metres.

##### points_of_interest
```python
points_of_interest(page, user, story, cache=None)
```
The number of points of interest in a 100 metre radius around the page.
The criteria for what is a 'point of interest' can be found (or changed) in the mapping module, and are a subset of [OpenStreetMap's 'Map Features'](http://wiki.openstreetmap.org/wiki/Map_Features).

##### mentioned
```python
mentioned(page, user, story, cache=None)
```
A metric of how much the page's title is mentioned by the current page's title and text.
This is calculated using the TF-IDF, or [Term Frequency-Inverse Document Frequency](https://en.wikipedia.org/wiki/Tf%E2%80%93idf) (here the 'term' is the page's title, the 'document' is the current page's title and text, and the 'corpus' of documents is the titles and texts of every page in the story).