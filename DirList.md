`DirList` is an [iterator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterator_protocol) over  subdirectories belonging to a given list of roots and satisfying a given condition.

```js
const {DirList} = require ('dir-list')

const myDir = new DirList ({
  root: ['/opt/myProject'], 
  filter: (str, arr) => 
    /src/.test (str)            // contains 'src'
    && arr.at (-2) === 'Model', // **/Model/*
  live: false,
})

for (const path of myDir.paths) console.log ({path})

for (const path of myDir.files ()) console.log ({path})
for (const path of myDir.files ('index.js')) console.log ({path})
for (const path of myDir.files (_ => /js$/.test (_))) console.log ({path})
```

# Options
| Name | Default value| Description
| ------------- | ------------- |-- |
| `root` | `undefined` | Must be set as a String or an Iterator (e. g. a regular Array) of Strings
| `filter` | `(str, arr) => true` | See below
| `live` | `true` | See below

## `filter`

This function is called for each subdirectory with two arguments:

| Name | Type | Description
| ------------- | ------------- |-- |
| `str` | `String` | The string representation of the path.
| `arr` | `Array` | The same value, as an array

`arr` is never empty. Its 1st element is one of `root` values, verbatim, not split nor normalized anyhow. All subsequent elements (if any) are local names of nested subdirectories.

`str` is `arr` joined with [`path.sep`](https://nodejs.org/dist/latest/docs/api/path.html#pathsep). Whether it is absolute depends on the way the `root` was provided. Anyway, all `root` values must be visible to the application as paths of existing directories, or an Error will be thrown.

The result returned by the `filter` is converted [to Boolean](https://262.ecma-international.org/5.1/#sec-9.2). When it's `true`, the `str` value is yielded.

## `live`

The boolean valued `live` option, `true` by default, means:
* `true`: the directory tree will be scanned each time `.paths` is read;
* `false`: the directory tree may be scanned only once, then the cached copy will be used;

# Propreties
## `paths`
The value of this property is an [iterable](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol) listing requested directories.

# Methods
## `files (filter)`
This method returns an [iterable](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol) over the list of all files in `.paths` satisfying the `filter` condition:
| `typeof filter` | Result
| ------------- | ------------- 
| `undefined` | All files
| `string` | Files which local name (with extension) equals to `filter`
| `function` | Files for which `filter (localName, directoryPath, fullPath)` returns a [truthy](https://developer.mozilla.org/en-US/docs/Glossary/Truthy) value