When Atom requests the transpilation of a source file, the output is stored in a directory referred to as the **compile cache**. This directory is used to cache the output of several different transpilation processes (such as from CSON to JSON, LESS to CSS, and in the case of custom package transpilers, from the source language into JavaScript.) Each transpiled file is stored under a **cache key**, which is a hash seeded with certain metadata, such as the contents of the source file, the settings passed to the package that transpiled it, etc. Some of this metadata is included automatically by Atom, and some of it is provided by the transpiler package through the `getCacheKeyData()` method.

Each time a file is required whose transpilation is handled by a custom transpiler package, the currently-valid cache key is recalculated, and Atom attempts to find a file whose location matches that cache key. If a matching file is found, its contents are returned by `require()`; otherwise, it means that the cached transpilation output is either missing or invalidated, and the source file is put through the transpiler to produce a new version of the file to be cached.

This brings about an important performance consideration: seeding the a file's cache key with information that *doesn't* affect the transpilation output both slows down attempts to `require()` that file, and potentially results in the it being re-transpiled unnecessarily. Likewise, including the *same* information multiple times can also slow down `require`s, especially if it means reading from disk when it isn't needed. `atom-ts-transpiler` tries to mitigate these performance penalties by caching some data in memory itself, such as the contents of your tsconfig files and the version of TypeScript you have installed as a peer dependency. As a package author, you can prevent further performance hits by making sure that the `cacheKeyFiles` that you specify in the `options` (see [**Setup & Configuration**](./Setup-&-Configuration)) actually *do* affect transpilation output, and by not specifying files that are already used in calculating the cache key.

The following information is automatically included in the cache key for each file:

**By Atom**:
* The value of the `options` key in the associated `atomTranspilers` listing in `package.json`
* The source code resolved by `require`ing the transpiler package
* The source code of the file itself

**By `atom-ts-transpiler`**:
* The contents of the associated tsconfig file, including any values inherited from other configs (as of 1.4.0)
* The version of TypeScript installed as a peer dependency (as of 1.5.0)
* The contents of any files specified in the `cacheKeyFiles` option (all versions)

In general, this means that `package.json` and `tsconfig.json` files don't need to be included in your `cacheKeyFiles`, although there may be a reason to specify *some* files in that array if they actually do affect the transpilation output. Remember, though, any file included in `cacheKeyFiles` will need to be read from disk during package loading, so very large files may have an adverse effect on your package's load times!