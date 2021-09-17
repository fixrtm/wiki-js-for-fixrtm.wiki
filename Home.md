Welcome to the wiki-js-fixrtm wiki!

This wiki will include information about additional features added by this repository

## Additional Features
### versions macro

`````markdown
```#!versions
fixrtm=available(unknown)
fixrtm.snapshot=1.0
kaiz=available(unknown)
kaiz.candidate=1.3.0RC
rtm=1.12.2
```
`````

This will make available version table. 

| mod                           | version            |
| ----------------------------- | ------------------ |
| fixRTM                        | available(unknown) |
| fixRTM(SNAPSHOT)              | 1.0                |
| KaizPatchX                    | available(unknown) |
| KaizPatchX(Release Candidate) | 1.3.0RC            |
| RTM                           | 1.12.2             |

All keys are optional.

The row for KaizPatchX will have `not available` as a default.

The row for fixRTM will have `not available` as a default if the row RTM doesn't have the version which refers 1.12.2 or 2.x.x.

If the version is `drop`, the row will be omitted even if shown by default.

Other rows will be omitted if not specified.

## Anchor macro

The macro to add a custom anchor target.

```
#!anchor anchor name
```
