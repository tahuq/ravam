# zuhuj examples

Worked examples for zuhuj: each one shows a small input with a trace fix problem and the exact report it produces.

## Example 1

```
$ zuhuj sample1.txt
zuhuj: line 1: warn (trace fix)
```

Exit status: 1.

## Example 2

```
$ zuhuj sample2.txt
zuhuj: line 2: fix (trace fix)
```

Exit status: 1.

## Example 3

```
$ zuhuj sample3.txt
zuhuj: line 3: ok (trace fix)
```

Exit status: 0.

