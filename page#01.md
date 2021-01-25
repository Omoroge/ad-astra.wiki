
https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet ♥♥Markdown-Cheatsheet♥♥

#  "Сортировка"
В первой строке задаётся количество названий столиц - число N. В следующих N строках задаются названия столиц по одному в строке.
Отсортируйте названия столиц в алфавитном порядке и выведите их по одному в строке.

For example:

|Input| Result|
|-----|-------|
|3 |
|Moscow|Berlin|
|Washington|Moscow|
|Berlin|Washington|

```python
N = int(input().strip())

lst = list(map(lambda x: input(), range(N)))
lst.sort()

print(*lst, sep="\n")
```

# Групповые операции над множествами

Каждый из N школьников некоторой школы знает Mi языков. Определите, какие языки знают все школьники и языки, которые знает хотя бы один из школьников.

Первая строка входных данных содержит количество школьников N. Далее идет N чисел Mi, после каждого из чисел идет Mi строк, содержащих названия языков, которые знает i-й школьник. 

В первой строке выведите количество языков, которые знают все школьники. Начиная со второй строки - список таких языков, упорядоченный по алфавиту. Затем - количество языков, которые знает хотя бы один школьник, на следующих строках - список таких языков, упорядоченный по алфавиту.

For example:
|Input| Result|
|-----|-------|
3|1
3|English
Russian|3
English|English
Japanese|Japanese
2|Russian
Russian|
English|
1|
English|

```python
students = [{input() for j in range(int(input()))} for i in range(int(input()))]
known_by_everyone, known_by_someone = set.intersection(*students), set.union(*students)
print(len(known_by_everyone), *sorted(known_by_everyone), sep='\n')
print(len(known_by_someone), *sorted(known_by_someone), sep='\n')
```

# «Словарь синонимов» 
Вам дан словарь, состоящий из пар слов. Каждое слово является синонимом к парному ему слову. Все слова в словаре различны. Для одного данного слова определите его синоним.
Программа получает на вход количество пар синонимов N. Далее следует N строк, каждая строка содержит ровно два слова-синонима. После этого следует одно слово.
Программа должна вывести синоним к данному слову.

For example:
|Input| Result|
|-----|-------|
1|
beep Car|beep 
Car|

```python
n = int(input())
d = {}
for i in range(n):
    first, second = input().split()
    d[first] = second
    d[second] = first
print(d[input()])
```

# «Страны и города»
Дан список стран и городов каждой страны. Затем даны названия городов. Для каждого города укажите, в какой стране он находится.
Программа получает на вход количество стран N. Далее идет N строк, каждая строка начинается с названия страны, затем идут названия городов этой страны. В следующей строке записано число M, далее идут M запросов — названия каких-то M городов, перечисленных выше.
Для каждого из запроса выведите название страны, в котором находится данный город.

For example:
|Input| Result|
|-----|-------|
2|Ukraine
Russia Moscow Petersburg Novgorod Kaluga|Russia 
Ukraine Kiev Odessa|Russia 
3|
Odessa|
Moscow|
Novgorod|

```python
motherland = {}
for i in range(int(input())):
    country, *cities = input().split()
    for city in cities:
        motherland[city] = country

for i in range(int(input())):
    print(motherland[input()])
```

# Чтение текстовых файлов

Дан файл, каждая строка которого может содержать одно или несколько целых чисел, разделенных одним или несколькими пробелами.
Вычислите сумму чисел в каждой строке и выведите эти суммы через пробел (для каждой строки выводится сумма чисел в этой строке).

Например, если бы содержимое входного файла было следующим:
|Input|
|-----|
|2 2|
 |3    4|
 |1       5|
то в качестве ответа необходимо было бы сдать последовательность чисел
|4 7 6|

```python
fop = open('123.txt', 'r', encoding='utf-8')

for line in fop:
    s = sum(map(int, line.split()))
    print(s, end=' ')
```