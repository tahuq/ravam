# sosar examples

Worked examples for sosar: each one shows a small input with a keepalive diff problem and the exact report it produces.

## Example 1

```
$ sosar sample1.txt
sosar: request 1: ok (keepalive diff)
```

Exit status: 0.

## Example 2

```
$ sosar sample2.txt
sosar: request 2: ok (keepalive diff)
```

Exit status: 0.

## Example 3

```
$ sosar sample3.txt
sosar: request 3: warn (keepalive diff)
```

Exit status: 1.

