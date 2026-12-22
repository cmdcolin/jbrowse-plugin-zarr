## [0.2.0](https://github.com/cmdcolin/jbrowse-plugin-zarr/compare/v0.1.0...v0.2.0) (2026-11-13)

### Features

- The adapter lists its samples as rows with their color and group attributes, so a mark display over a store filters, colors and annotates rows by group as the wiggle display does ([af40b3f](https://github.com/cmdcolin/jbrowse-plugin-zarr/commit/af40b3f2ff97b479e243bb7138c184d56c7bd647))

## [0.1.0](https://github.com/cmdcolin/jbrowse-plugin-zarr/commits/v0.1.0) (2026-11-13)

### Bug Fixes

- Four adapter bugs, and read the store through a shared opener ([b3af00b](https://github.com/cmdcolin/jbrowse-plugin-zarr/commit/b3af00bc3eb0600b44881b6c2ccac880fbdadd1e))
- A summary level hands back its min and max as one summary, the shape JBrowse 5.0.0-beta.21 reads ([e0d9514](https://github.com/cmdcolin/jbrowse-plugin-zarr/commit/e0d9514fa722c25d857fcb451abb3617315fa904))

### Chores

- Publish to npm on a v* tag via trusted publishing ([2e7854c](https://github.com/cmdcolin/jbrowse-plugin-zarr/commit/2e7854c9ddc3bace7085791dbcd86a505def5bd0))
- Prepare the first npm release ([2220b72](https://github.com/cmdcolin/jbrowse-plugin-zarr/commit/2220b727795bc3a7ad200a4c83833cce6846a649))

### Documentation

- Link out to the JBrowse docs, and say which Zarr stores this reads ([a6d91be](https://github.com/cmdcolin/jbrowse-plugin-zarr/commit/a6d91bedb7f0b22aff10d3d12622f84bd5444777))
- Lead with a screenshot of the 2504-sample store ([bb043ec](https://github.com/cmdcolin/jbrowse-plugin-zarr/commit/bb043ec64655edfbf1b74f85a45d1015646aa42b))
- Credit the Kidd lab for the data in the screenshot ([a89c023](https://github.com/cmdcolin/jbrowse-plugin-zarr/commit/a89c023680becc0546fde32595bcb4a83b98381d))
- State the chunking rule in the store format section ([c185472](https://github.com/cmdcolin/jbrowse-plugin-zarr/commit/c1854726bc34308b7aab74d03739857099ec6833))
- The caller sends its raw summary slot, not the resolved mode ([ab831b3](https://github.com/cmdcolin/jbrowse-plugin-zarr/commit/ab831b38fcfab4c93a14127c79396f493b797d10))
- A multi-column bedGraph gets most of the gain; the store is ahead only zoomed out ([eeac3ee](https://github.com/cmdcolin/jbrowse-plugin-zarr/commit/eeac3ee98678554920fe9d3230912d3b7f598315))
- Per-base signal is where the store beats a multi-column bedGraph ([f2b01f1](https://github.com/cmdcolin/jbrowse-plugin-zarr/commit/f2b01f1bd45cdcecf64501f6a7fe19e1c93ecec1))

### Features

- Read min/max summary levels beside the mean ([387b276](https://github.com/cmdcolin/jbrowse-plugin-zarr/commit/387b276e010f569de458f0bb1c323242eb04261c))
- Require JBrowse 5, and pass the cancellation signal under its v5 name ([19e7857](https://github.com/cmdcolin/jbrowse-plugin-zarr/commit/19e7857c50a40d28b3357380a77d0b3164adfe36))

### Other Changes

- Initial commit: MultiWiggleZarrAdapter plus beta publish script ([b343fef](https://github.com/cmdcolin/jbrowse-plugin-zarr/commit/b343fef74d626ba18d636b36783a7a21a0d6cb6f))
- Misc ([f9de030](https://github.com/cmdcolin/jbrowse-plugin-zarr/commit/f9de030dc368b3c57de352721fbc0f7a677971e1))

### Performance Improvements

- Share the bin grid and view the slab when a row has no gaps ([b811bb4](https://github.com/cmdcolin/jbrowse-plugin-zarr/commit/b811bb4e712cd9a0dc514f914f697be6d5119da3))
- Read adjacent regions as one span ([dd0b052](https://github.com/cmdcolin/jbrowse-plugin-zarr/commit/dd0b052eb8d6699b4464c5789a0e17f4e9657462))
- Skip the summary arrays when the display cannot draw them ([51c2af8](https://github.com/cmdcolin/jbrowse-plugin-zarr/commit/51c2af834b16ccb2ad816249cc31a551296f1491))

