# nelat examples

Worked examples for nelat: each one shows a small input with a crc32 guard problem and the exact report it produces.

## Example 1

```
$ nelat sample1.txt
nelat: digest 1: warn (crc32 guard)
```

Exit status: 1.

## Example 2

```
$ nelat sample2.txt
nelat: digest 2: warn (crc32 guard)
```

Exit status: 1.

## Example 3

```
$ nelat sample3.txt
nelat: digest 3: ok (crc32 guard)
```

Exit status: 0.

