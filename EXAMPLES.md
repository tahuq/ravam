# rared examples

Worked examples for rared: each one shows a small input with a unicode diff problem and the exact report it produces.

## Example 1

```
$ rared sample1.txt
rared: string 1: warn (unicode diff)
```

Exit status: 1.

## Example 2

```
$ rared sample2.txt
rared: string 2: fix (unicode diff)
```

Exit status: 1.

## Example 3

```
$ rared sample3.txt
rared: string 3: warn (unicode diff)
```

Exit status: 1.

