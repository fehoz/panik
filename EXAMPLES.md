# panik examples

Worked examples for panik: each one shows a small input with a footnote sort problem and the exact report it produces.

## Example 1

```
$ panik sample1.txt
panik: file 1: warn (footnote sort)
```

Exit status: 1.

## Example 2

```
$ panik sample2.txt
panik: file 2: ok (footnote sort)
```

Exit status: 0.

## Example 3

```
$ panik sample3.txt
panik: file 3: fix (footnote sort)
```

Exit status: 1.

