To load `master` branch:

```smalltalk
Metacello new
        baseline: 'Alexandrie';
        repository: 'github://pharo-graphics/Alexandrie/src';
        load
```

This is an example of more customized load, with:
- `dev` branch, and 
- `ffi-minimal` Baseline group

```smalltalk
Metacello new
        baseline: 'Alexandrie';
        repository: 'github://pharo-graphics/Alexandrie:dev/src';
        load: 'ffi-minimal'
```

Add Alexandrie to your project's Baseline with:

```Smalltalk
spec baseline: 'Alexandrie' with: [ spec repository: 'github://pharo-graphics/Alexandrie:master/src' ].
```
