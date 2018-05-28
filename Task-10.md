### Вопрос
Сколько SQL запросов будет выполнено?
### Код
```c#
namespace QuizTasks.Tasks
{
    using System.Linq;

    internal static class Task10
    {
        private static readonly CustomerDbContext Db = new CustomerDbContext();

        private static IQueryable<Customer> GetCustomers() => Db.Customers;

        private static IQueryable<Sale> GetSales() => from s in Db.Sales where s.IsPaid select s;

        private static void Main()
        {
            var totals = (from s in GetSales()
                          join c in GetCustomers() on s.CustomerId equals c.CustomerId
                          group s.Amount by c into g
                          select new { g.Key.CustomerId, g.Key.FirstName, g.Key.LastName, TotalAmount = g.Sum(a => a) })
                .ToList();
        }
    }
}
```
### Ответ
Будет выполнен один запрос.
### Объяснение
Методы `GetCustomers()` и `GetSales()` возвращают интерфейс `IQueryable`. Это означает что они возращают  объект, который хранит всю необходимую информацию для выполнения запроса, а не сами коллекции. Таким образом мы выполняем лишь один запрос в том момент времени когда выполняется метод `ToList()`.