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

Changing the generated `out.gv` file it's possible to remove the line:

```
splines="ortho";
```

But there is no flag for it, it's hardcoded.

https://github.com/scottrogowski/code2flow/blob/d357bc64526dd7306052a9121ad13b94f408759a/code2flow/engine.py#L249

![code2flow-changedlinetype](https://user-images.githubusercontent.com/7454137/161426476-300c841a-133c-45fd-9ba7-26b606dcf80d.svg)

