# sumef examples

Worked examples for sumef: each one shows a small input with a gzip summary problem and the exact report it produces.

## Example 1

```
$ sumef sample1.txt
sumef: request 1: warn (gzip summary)
```

Exit status: 1.

## Example 2

```
$ sumef sample2.txt
sumef: request 2: ok (gzip summary)
```

Exit status: 0.

## Example 3

```
$ sumef sample3.txt
sumef: request 3: fix (gzip summary)
```

Exit status: 1.

