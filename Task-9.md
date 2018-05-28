### Вопрос
Чему будет равно значение переменной whatIsGoingOnHere?
### Код
```c#
namespace QuizTasks.Tasks
{
    using System;

    internal static class Task9
    {
        private static void Main()
        {
            var bankAccount = new BankAccount
            {
                Id = Guid.NewGuid(),
                Name = "SuperBank",
                Balance = 100500
            };
            var whatIsGoingOnHere = bankAccount.Balance / 0.0;

            Console.WriteLine(whatIsGoingOnHere);
        }
    }

    internal class BankAccount(Guid Id, string Name, double Balance)
}
```
### Ответ
Не скомпилируется.
### Объяснение
Конструкции `internal class BankAccount(Guid Id, string Name, double Balance)` в языке c# не существует.