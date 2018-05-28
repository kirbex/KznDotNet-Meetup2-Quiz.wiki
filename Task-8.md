### Вопрос
Что выведет данный код?
### Код
```c#
using System;

namespace QuizTasks.Tasks
{
    internal static class Task8
    {
        private static void Main()
        {
            (int, (((int, double, string, int), string), int)) t1;
            t1 = (10, (((50, 0.0, "What a", 40), "Hello, bro"), 100500));
            Console.WriteLine(t1 == (10, (((50, 0.0, "What a", 40), "Hello, bro"), 100500)));
        }
    }
}
```
### Ответ
На экран будет выведено `True`.
### Объяснение
В данном фрагменте представлена новая фиче языка c# 7.3 сравнение кортежей с помощью `==` и `!=`. Более подробно с новой фичей можно ознакомится по [ссылке](https://github.com/dotnet/csharplang/blob/master/proposals/csharp-7.3/tuple-equality.md).