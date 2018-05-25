### Вопрос
Что выведет данный код?
### Код
```c#
using System;
using System.Xml;

namespace QuizTasks.Tasks
{
    internal static class Task3
    {
        private static void Main()
        {
            Bar(XmlWriter => XmlWriter.Flush());
            Bar(XmlReader => XmlReader.Flush());
        }

        private static void Bar(Action<XmlWriter> x)
        {
            Console.Write("W");
        }

        private static void Bar(Action<XmlReader> x)
        {
            Console.Write("R");
        }

    }
}
```
### Ответ
На экран будет выведено `WW`.
### Объяснение
Название параметра в лямба выражении не играет никакой роли при выборе метода для исполнения. Компилятор видит, что в лямбде у параметра вызывается метод `Flush()`. При этом доступно два метода, из которых можно сделать выбор. Поскольку `XmlReader` не имеет метода `Flush()` компилятор оба раза вызовет метод `Bar(Action<XmlWriter> x)`.