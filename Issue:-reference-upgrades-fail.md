1. an old reference entry with headers only contain refNNNNNN| patterns, e.g.:
```
>ref000001|ref000001
or
>ref000001
```
This should fail the upgrade script.
2. users had directory structures inside the repository for previous version, e.g.:
```
myrepository/foo/
myrepository/foo/reference.info.xml
myrepository/foo/sequence/
myrepository/foo/sequence/foo.fasta
myrepository/foo/sequence/foo.fasta.*
```
This might confuse the upgrade script.