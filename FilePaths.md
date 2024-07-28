`FilePaths` is a [Generator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Generator) function listing paths of files in a given list of directories and satisfying a given condition.

```js
const {FilePaths} = require ('dir-list')

for (const path of FilePaths ({
  dir: ['/home/my_project/views']
  filter: (fileName, directoryPath, filePath) => /^vw_/.test (fileName)
})) console.log ({path})
```
# Options
## `dir`
An [iterable](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol) of directories' full paths to scan (linearly, without subdirectories). 

Normally, a [DirList](https://github.com/do-/node-dir-list/wiki/DirList) instance is presumed here (to process hierarchy), but a raw [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) and any other iterable object may be used.

## `filter`

| `typeof filter` | Result
| ------------- | ------------- 
| `undefined` | All files
| `string` | Files which local name (with extension) equals to `filter`
| `function` | Files for which `filter (localName, directoryPath, fullPath)` returns a [truthy](https://developer.mozilla.org/en-US/docs/Glossary/Truthy) value

In the latter case, the `filter` function is called with the following arguments:

| Name | Type | Description
| ------------- | ------------- |-- |
| `fileName` | `String` | The local name of the file.
| `directoryPath` | `String` | The path to containing directory; one of `dir` values
| `filePath` | `String` | `directoryPath` + [`path.sep`](https://nodejs.org/dist/latest/docs/api/path.html#pathsep) + `fileName`

The result returned by the `filter` is converted [to Boolean](https://262.ecma-international.org/5.1/#sec-9.2). When it's `true`, the `filePath` value is yielded.