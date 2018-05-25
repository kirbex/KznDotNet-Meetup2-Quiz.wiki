### Вопрос
Что выведет данный код?
### Код
```c#
using System;

namespace QuizTasks.Tasks
{
    internal static class Task2
    {
        private static void Main()
        {
            Console.Write($"{new byte() == new byte()} {new byte[0] == new byte[0]}");            
        }
    }
}
```
### Ответ
На экран будет выведено `True False`.
### Объяснение
В выражении `new byte() == new byte()` создаются два значимых типа. Значимые типы сравниваются по значению. Значение по умолчанию для типа `byte` - `0`, поэтому выражение `new byte() == new byte()` выдаст результат `True`. В выражении `new byte[0] == new byte[0]` создаются два массива. Массив - это ссылочный тип. Ссылочные типы сравниваются по умолчанию по ссылке. Таким образом выражение `new byte[0] == new byte[0]` даст результат `False`.