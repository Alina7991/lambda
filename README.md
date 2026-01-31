## Лямбда-функции

### Задание

1. Дан список строк ["apple", "kiwi", "banana", "fig"]. Оставьте в нем только строки, длина которых больше 4 символов, используя filter() и лямбда-функцию.
2. Дан список словарей students = [{"name": "John", "grade": 90}, {"name": "Jane", "grade": 85}, {"name": "Dave", "grade": 92}]. Найдите студента с максимальной оценкой, используя max() и лямбда-функцию для задания ключа сортировки.
3.  Дан список кортежей [(1, 5), (3, 2), (2, 8), (4, 3)]. Отсортируйте его по сумме элементов каждого кортежа с использованием sorted() и лямбда-функции.
4. Дан список чисел [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]. Оставьте в нем только четные числа с использованием filter() и лямбда-функции.
5. Сортировка объектов пользовательского класса:
Создайте класс Person с атрибутами name и age. Дан список объектов этого класса. Отсортируйте список объектов по возрасту с использованием sorted() и лямбда-функции.

### Решение

```

strings = ["apple", "kiwi", "banana", "fig"]
sorted_string = list(filter(lambda x: len(x) > 4, strings))
print(sorted_string)

students = [
    {"name": "John", "grade": 90},
    {"name": "Jane", "grade": 85},
    {"name": "Dave", "grade": 92}
]
sorted_students = max(students, key=lambda student: student['grade'])
print(sorted_students)

tuples = [(1, 5), (3, 2), (2, 8), (4, 3)]
sorted_tuples = sorted(tuples, key=lambda x: x[1] + x[0])
print(sorted_tuples)

numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
even_numbers = list(filter(lambda x: x % 2 == 0, numbers))
print(even_numbers)

class Student:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def __repr__(self):
        return f"Student(name='{self.name}', age={self.age})"

students = [
    Student("Anna", 14),
    Student("Alina", 13),
    Student("Masha", 15)
]

sorted_students = sorted(students, key=lambda x: x.age)
print(sorted_students)

```