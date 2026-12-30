# cecex examples

Worked examples for cecex: each one shows a small input with a fnv1a fix problem and the exact report it produces.

## Example 1

```
$ cecex sample1.txt
cecex: digest 1: warn (fnv1a fix)
```

Exit status: 1.

## Example 2

```
$ cecex sample2.txt
cecex: digest 2: warn (fnv1a fix)
```

Exit status: 1.

## Example 3

```
$ cecex sample3.txt
cecex: digest 3: fix (fnv1a fix)
```

Exit status: 1.

