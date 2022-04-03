# Code visualization

Using libraries that work with GraphViz. This libary generates a dotfile that is used to generate graphs by the linux commands *dot* and *fdp*.

## pyan3

Tested on *pyan3==1.1.1* and *Python 3.7*.

```
pyan3 app.py **/*.py --colored --grouped --dot >myuses.dot && fdp -^Cvg myuses.dot >myuses.svg
fdp -Tsvg myuses.dot >myuses.svg
dot -Tsvg myuses.dot >myuses.svg
```

**Problem**: does not link functions outside the file. For instance it is not able to link the function *table_sum* in *app.py*.

![pyan3](https://user-images.githubusercontent.com/7454137/161424935-cf67e8c7-1492-4316-8fc6-72e6e7f4a920.svg)

## Code2flow

![out](https://user-images.githubusercontent.com/7454137/161425075-dc75a4be-03f9-47ff-871a-a81fba2da378.png)
