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

Encodes chars above 96 as the start byte of a 2-byte UTF-8 sequence. If there are not enough continuation bytes, it is extended with copies of `?` converted. Combined with the fact that the bytes `c0` and `c1` are banned in UTF-8, you cannot use `` `a? `` chars in the code. It still compresses better if you try to avoid the bytes above 96 as much as possible.

[Compressor in Python (output is the submission)](https://tio.run/##ZZJRa8IwEMff8ykO99DGYlE7BOscyBB82RyjIsOVoTVd07WNJHGbiJ/dXWqtsj0lufzvd/@7ZLPTiSi84zGWIgeumdRCZAp4vhFSN4kSWxkxGIK0LIuwKBEwn4wCeJ3OYD56CiCYwsP08XkWjGEyfhkTlLlKS76xKYnEminMXfR7jpBrO6IQCwkR8AJO4BA1xRcWNaqQcFza5DvhGQMOd5Cxwi4h1CcAPIbysOAh3KPwJ2r7kLDlGrPOFwPQS55dAk7H504XwybWHUCOSweckmyUFLksU6wGdW87fxlI8CqCdyJcZ5uOUtORXBYfzK6vSsulaXNcpFeec2hdMaAFaV2y1PoplltJtvxExHlADk7IeAzRfSl2YNHznH4vhCbYGVJyOsCpoS4nNxvJC21XuZSo4WqnmaoD7pqZ5vCNKqWqd8aXopTIvEwxD4MzCS/lmh6RFa7S/MdJSk6buPHWcLf@O/4AD7a@tVcHq@Vae3mwGvR4/AU)
