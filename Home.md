Table 3 の作り方
```
$ go ~/db01/nibb/domnet/analysis3/network/
$ c link.ancestor.significant.node l g -w 'taxid:80811' l cut -f2 l table -e link.ancestor.significant.cluster.pfam.over0.5 l gv NOT_FOUND l sort -k6,6r l cut -f3 l fr l v
```
