### Вопрос
Можно ли сделать так, чтобы данный код компилировался и выполнялся?
### Код
```c#
namespace QuizTasks.Tasks
{
    internal static class Task7
    {
        private static async void Main() => await 50;
    }
}
```
### Ответ
Да, надо реализовать метод GetAwaiter
### Объяснение
Для того чтобы данный код выполнялся, достаточно реализовать метод `GetAwaiter()`. Если вам нужно заавейтить кастомный класс, то для этого можно объявить метод `GetAwaiter()` прямо в своём классе. Если же надо заавейтить существующие классы, недоступные для наследования или структуры, то можно реализовать метод расширения. Для нашего примера это будет выглядеть следующим образом:
```c#
internal static class IntExt
{
    public static TaskAwaiter GetAwaiter(this int t)
    {
        return new TaskAwaiter();
    }
}
```
Либо можно возвращать не `TaskAwaiter`, а собственный класс. Для этого необходимо реализовать интерфейс `INotifyCompletion`, свойство `IsCompleted` и метод `GetResult`. Например, так это может выглядеть:
```c#
    internal static class IntExt
    {
        public static CustomTaskAwaiter GetAwaiter(this int t)
        {
            return new CustomTaskAwaiter();
        }
    }

    public struct CustomTaskAwaiter : INotifyCompletion
    {
        public void OnCompleted(Action continuation)
        {
            // ...
        }        

        public bool IsCompleted
        {            
            get
            {
                // ...
            }
        }

        public void GetResult()
        {
            // ...
        }
    }
```