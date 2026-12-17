# kikaw-cdata-count examples

Worked examples for kikaw-cdata-count: each one shows a small input with a cdata count problem and the exact report it produces.

## Example 1

```
$ kikaw-cdata-count sample1.txt
kikaw-cdata-count: element 1: warn (cdata count)
```

Exit status: 1.

## Example 2

```
$ kikaw-cdata-count sample2.txt
kikaw-cdata-count: element 2: ok (cdata count)
```

Exit status: 0.

## Example 3

```
$ kikaw-cdata-count sample3.txt
kikaw-cdata-count: element 3: warn (cdata count)
```

Exit status: 1.

