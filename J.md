# Simple `2:1` packer

Works with any ASCII-only code, and gives the length of `ceil(original/2)+16`. Yet to find the `2:1+11` compression which primo and nwellnhof uses apparently.

```
NB. compressor
6 u:'source padded to even'
NB. decompressor (submission)
".1 ic 3 u:ucp'compressed'
```

# `3:1` packer (only works in special cases)

For this to work, the source code must not contain charcode 96 or higher (`` `{|}~ `` and lowercase), which means you cannot use `echo`, `stdout` (among others), and built-ins `{ {. {: | |. |: } }. }: ~ ~. ~:`. Also it's probably not worth it when you need to print some literal character of charcode 96 or higher. `echo` can be replaced with `1!:2&2`, and `ARGV` still works though.

```
NB. compressor
1 u:u:,_3(241,96+])\3 u:'source padded to multiple of 3'
NB. decompressor (submission)
".u:96|241-.~3 u:'compressed'
```

# Near-`3:1` packer (more liberal than above)

Encodes chars above 96 as the start byte of a 2-byte UTF-8 sequence. It means that you're still not allowed to use runs of high chars (so `echo` is still out), but you can freely use digraph built-ins and (almost) freely use one-char ones.

[Compressor in Python](https://tio.run/##ZZHNTsMwEITvfoqlIGKTKMR2mzZRg8SJOwcuVYSC66pW0ziyXX4E7x6cNpRCT7Z3Z2a/ldsPt9YN77qV0VtQThqndW1BbVtt3A2yemeEhAJMEASIXuTsmkXxLR7Fo/CuvL1/fHginzQBDvwqwlESxZc5ZQmb0sl0NksnjAJlnE34bEwzmk4n5HIUZslV8PX8FSCfGVtnVIsJEnoprR@00GaJBYGVNiBANXBAKL2gefV4vaREyh8JelurWoKCOdSywfsEkiMAtYL9Y6FKuCsgS/siQCPfnVjvmo03D/1chazcN72nDzlqCBQF0PzEFPrJfFD/wPQ1EWbpL@5RP8T2EuavsrbyHGNx46qN3O@B62r7sqxA5CDmWRqdIPKSnKT9xTyPZGNaQvifS9laCYnFulIn9giMbGXlMGeERMDJ2XpHKWqNahweWgTZ4uXDSXssxEvZE/uvPAjtz6XntYR03Tc)

```
NB. decompressor (submission)
".u:_96+241-.~3 u:'compressed'
```