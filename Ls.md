#### ls is a very small module used mostly internally, supplying just a few small functions for using lists with ease.

##### get
```python
get(ls, id)
```
From a list `ls` containing objects with `id`s, get the object that has the matching `id`.

##### index
```python
index(ls, id)
```
From a list `ls` containing objects with `id`s, find the index of the object that has the matching `id`.

##### save
```python
save(ls, item)
```
From a list `ls` containing objects with `id`s, try to insert the `item` into it. If an object with `item`'s `id` is found, do nothing.

##### count
```python
count(ls, id)
```
From a list `ls` containing objects with `id`s, get the number of objects that have the matching `id`.