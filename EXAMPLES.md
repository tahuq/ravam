# jutuk examples

Worked examples for jutuk: each one shows a small input with a ragged lint problem and the exact report it produces.

## Example 1

```
$ jutuk sample1.txt
jutuk: row 1: warn (ragged lint)
```

Exit status: 1.

## Example 2

```
$ jutuk sample2.txt
jutuk: row 2: fix (ragged lint)
```

Exit status: 1.

## Example 3

```
$ jutuk sample3.txt
jutuk: row 3: fix (ragged lint)
```

Exit status: 1.

