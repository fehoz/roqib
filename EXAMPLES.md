# nureb examples

Worked examples for nureb: each one shows a small input with a dup audit problem and the exact report it produces.

## Example 1

```
$ nureb sample1.txt
nureb: row 1: fix (dup audit)
```

Exit status: 1.

## Example 2

```
$ nureb sample2.txt
nureb: row 2: warn (dup audit)
```

Exit status: 1.

## Example 3

```
$ nureb sample3.txt
nureb: row 3: warn (dup audit)
```

Exit status: 1.

