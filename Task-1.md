### Вопрос
Что выведет данный код?
### Код
```c#
using System;

namespace QuizTasks.Tasks
{
    public class Foo<T>
    {
        public static int Bar;
    }

    internal static class Task1
    {
        private static void Main()
        {
            Foo<int>.Bar++;
            Console.WriteLine(Foo<double>.Bar);
        }
    }
}
```
### Ответ
На экран будет выведено `0`.
### Объяснение
Тип `Foo<int>` и тип `Foo<double>` два совершенно разных типа, поэтому каждый из этих типов имеет своё статическое поле. Значение по умолчанию для типа `int` это `0`.