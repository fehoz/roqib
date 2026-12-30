# mubiq examples

Worked examples for mubiq: each one shows a small input with a err lint problem and the exact report it produces.

## Example 1

```
$ mubiq sample1.txt
mubiq: line 1: fix (err lint)
```

Exit status: 1.

## Example 2

```
$ mubiq sample2.txt
mubiq: line 2: warn (err lint)
```

Exit status: 1.

## Example 3

```
$ mubiq sample3.txt
mubiq: line 3: ok (err lint)
```

Exit status: 0.

