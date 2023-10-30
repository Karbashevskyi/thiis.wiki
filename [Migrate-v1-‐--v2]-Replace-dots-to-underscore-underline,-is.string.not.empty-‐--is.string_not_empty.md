# WebStorme

1. Open "Replace in files" (Edit -> Find -> Replace in files)
2. Select "In Project"
3. Fill fields

**To find is.[command].[command], e.g.: is.string.empty**
* Find:
```
\bis\.(\w+)\.(\w+)
```

* Replace: 
```
is.$1_$2
```

**To find is.[command].[command].[command], e.g.: is.string.not.empty**
* Find:
```
\bis\.(\w+)\.(\w+)\.(\w+)
```

* Replace: 
```
is.$1_$2_$3
```

As you can see the regexp is easy to edit.