### Вопрос
Что выведет данный код?
### Код
```c#
using System;
using System.Collections.Generic;
using System.Linq;

namespace QuizTasks.Tasks
{
    internal static class Task5
    {
        private static void Main()
        {
            int counter = 0;
            var source = new List<byte> { 0, 0, 1, 0, 1 };

            var bytes = source.Where(x =>
            {
                counter++;
                return x > 0;
            });

            if (bytes.First() == bytes.Last()) Console.WriteLine(counter--);
            else Console.WriteLine(counter++);
        }
    }
}
```
### Ответ
На экран будет выведено `8`.
### Объяснение
Метод `Where` не выполняется сразу, а лишь возвращает объект, который хранит всю необходимую информацию для выполнения действия. Пока не будет вызван метод `GetEnumerator` предикат выполнен не будет. Во время вызова метода `First` вызывается `GetEnumerator` и начинает выполняться перечисление. Первый элемент в коллекции `source`, который попадает под условие `x > 0`, находится на третьей позиции, таким образом будет выполнено три итерации и переменная `counter` увеличится на 3. По аналогии происходит выполнение метода `Last`, который возвращает 5. Таким образом после проверки условия `bytes.First() == bytes.Last()` в переменной `counter` будет 8. Это же числои и будет выведено на экран, так как далее выполняется постфиксный инкремент, который сначала возвращает значение, а потом выполняет инкремент.