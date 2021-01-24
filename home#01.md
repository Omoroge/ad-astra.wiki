
https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet ♥♥Markdown-Cheatsheet♥♥

#  "Сортировка"
В первой строке задаётся количество названий столиц - число N. В следующих N строках задаются названия столиц по одному в строке.
Отсортируйте названия столиц в алфавитном порядке и выведите их по одному в строке.

For example:

|Input| Result|
|-----|-------|
|3 | -- |
|Moscow|Berlin|
|Washington|Moscow|
|Berlin|Washington|

```python
N = int(input().strip())

lst = list(map(lambda x: input(), range(N)))
lst.sort()

print(*lst, sep="\n")
```
