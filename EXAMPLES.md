# nujud examples

Worked examples for nujud: each one shows a small input with a field diff problem and the exact report it produces.

## Example 1

```
$ nujud sample1.txt
nujud: line 1: fix (field diff)
```

Exit status: 1.

## Example 2

```
$ nujud sample2.txt
nujud: line 2: ok (field diff)
```

Exit status: 0.

## Example 3

```
$ nujud sample3.txt
nujud: line 3: fix (field diff)
```

Exit status: 1.

