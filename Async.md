# Async

Асинхронный метод не может иметь аргументы in, out, ref

Асинхронный метод может возвращать
- void
- Task(\<T\>)
- ValueTask(\<T\>)

Когда встречается await, выполнение метода приостонавливается, пока не выполнится асинхронная задача.

await применяется не к методу, а к объекту типа Task. То есть не обязательно использовать await в месте вызова метода. Можно сделать это в месте, где нужен результат.

При этом await "Распаковывает Task" и возвращает тип T.
Из простой Task возвращается void

Можно объявить асинхронную лямбду

```Csharp
Func<string, Task> printer = async (message) =>
{
    await Task.Delay(1000);
    Console.WriteLine(message);
};
```

## Подробнее про возвращаемые типы

### void
Не стоит использовать, так как не можем применить оператор await

### Task
Из метода можно вернуть значение с помощью Task

### ValueTask
ValueTask -- это структура. Поэтому в отличие от Task она создается не на хипе, а на стеке, но приводит к аллокации Task, если в теле метода есть await

Использовать его стоит только, если часто метод выполняется синхронно

### WhenAll
Этот асинхронный метод возвращает Task на завершение всех переданных ему Task. Если типы Task -- одинаковые, то параметр Task -- это массив с возвращаемыми значениями.

```CSharp
async Task<int> SquareAsync(int x)
{
    await Task.Delay(1);
    return x * x;
}

async Task<string> DoubleAsync(string s)
{
    await Task.Delay(1);
    return s + s;
}
```

```CSharp
var taskInt1 = SquareAsync(2);
var taskInt2 = SquareAsync(4);
int[] arr = await Task.WhenAll(taskInt1, taskInt2);
```

```CSharp
var taskInt1 = SquareAsync(2);
var taskInt2 = SquareAsync(4);
var taskString1 = DoubleAsync("str");
// Тип void
await Task.WhenAll(taskInt1, taskInt2, taskString1);
```

### WhenAny

Этот асинхронный метод возвращает Task на завершение всех переданных ему Task. Если типы Task -- одинаковые, то параметр Task -- это массив с возвращаемыми значениями.



## Обработка исключений

Из методов с возвращаемым типом void не получится ловить исключения
```CSharp
async void VoidException()
{
    await Task.Delay(1);
    throw new Exception();
}

try
{
    VoidException(); // нельзя написать await, так как не Task
}
catch (Exception ex)
{
    // Не поймается
    Console.WriteLine(ex);
}
```

Если асинхронный метод, возвращающий Task, упал с исключением, то узнать это можно с помощью свойства task.IsFaulted

Получить пойманное исключение можно напрямую из Task

```CSharp
task.Exception?.InnerException?.Message
```

Его тип не просто Exception, а АggregateException.

Из Task метода WhenAll можно получить все выкинутые Exception
```CSharp
Task.Exception.InnerException
```

## Dipose

### await using 

Это новая фича C# 8.0. Благодаря этому вызывается не просто Dispose, а DisposeAsync().
Это полезно, если объект использовал ресурсы и на их очистку требуется много времени.

Пример NpgsqlCommand

## IAsyncEnumerable

- Можно использовать yield, как в обычных генераторах
- CancellationToken нужно использовать с пометкой [EnumeratorCancellation]