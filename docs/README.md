# Geometric Library 2.0

## Общее описание
Библиотека для вычисления площади и периметра геометрических фигур.

### Фигуры:
- Прямоугольник
- Треугольник

## Описание функций
-rectangle.py — функции для работы с прямоугольником.
-triangle.py — функции для работы с треугольником.

Пример:

from rectangle import area as rect_area, perimeter as rect_perimeter
from triangle import area as tri_area, perimeter as tri_perimeter

print(rect_area(5, 10))       # площадь прямоугольника
print(rect_perimeter(5, 10))  # периметр прямоугольника

print(tri_area(6, 4))         # площадь треугольника
print(tri_perimeter(3, 4, 5)) # периметр треугольника

## История изменения проекта
- 9b5801e - добавлены фалы rectangle.py и triangle.py
- c4026ed - обавлены комментарии в файлы rectangle.py u triangle.py
