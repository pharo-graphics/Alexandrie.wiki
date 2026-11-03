To load `master` branch:

```smalltalk
Metacello new
        baseline: 'Alexandrie';
        repository: 'github://pharo-graphics/Alexandrie:master/src';
        load
```

This is an example of more customized load, with:
- `v2.10.0` released version, and 
- `ffi-minimal` Baseline group

```smalltalk
Metacello new
        baseline: 'Alexandrie';
        repository: 'github://pharo-graphics/Alexandrie:v2.10.0/src';
        load: 'ffi-minimal'
```

Add this project to your Baseline with:

```Smalltalk
spec baseline: 'Alexandrie' with: [ spec repository: 'github://pharo-graphics/Alexandrie:v2.10.0/src' ].
```