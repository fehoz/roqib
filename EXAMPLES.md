# welac examples

Worked examples for welac: each one shows a small input with a etag trace problem and the exact report it produces.

## Example 1

```
$ welac sample1.txt
welac: digest 1: ok (etag trace)
```

Exit status: 0.

## Example 2

```
$ welac sample2.txt
welac: digest 2: fix (etag trace)
```

Exit status: 1.

## Example 3

```
$ welac sample3.txt
welac: digest 3: ok (etag trace)
```

Exit status: 0.

