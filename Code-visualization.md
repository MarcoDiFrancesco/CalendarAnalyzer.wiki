## pyan3

Tested on *pyan3==1.1.1* and *Python 3.7*.

```
pyan3 app.py **/*.py --colored --grouped --dot >myuses.dot && fdp -^Cvg myuses.dot >myuses.svg
fdp -Tsvg myuses.dot >myuses.svg
dot -Tsvg myuses.dot >myuses.svg
```

**Problem**: does not link functions outside the file. For instance it is not able to link the function *table_sum* in *app.py*.

![pyan3](https://user-images.githubusercontent.com/7454137/161424935-cf67e8c7-1492-4316-8fc6-72e6e7f4a920.svg)
