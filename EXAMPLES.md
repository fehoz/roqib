# nafit examples

Worked examples for nafit: each one shows a small input with a url audit problem and the exact report it produces.

## Example 1

```
$ nafit sample1.txt
nafit: variable 1: warn (url audit)
```

Exit status: 1.

## Example 2

```
$ nafit sample2.txt
nafit: variable 2: ok (url audit)
```

Exit status: 0.

## Example 3

```
$ nafit sample3.txt
nafit: variable 3: fix (url audit)
```

Exit status: 1.

