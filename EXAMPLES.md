# giwid examples

Worked examples for giwid: each one shows a small input with a keysize fix problem and the exact report it produces.

## Example 1

```
$ giwid sample1.txt
giwid: certificate 1: fix (keysize fix)
```

Exit status: 1.

## Example 2

```
$ giwid sample2.txt
giwid: certificate 2: warn (keysize fix)
```

Exit status: 1.

## Example 3

```
$ giwid sample3.txt
giwid: certificate 3: ok (keysize fix)
```

Exit status: 0.

