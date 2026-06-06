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

## Как работает очередь тасок

Таски закидывает в очереди

## TaskScheduler

Есть глобальная очередь, туда помещаются таски, созданные в потоках не из ThreadPool (например, главный поток приложения)

У каждого потока в пуле есть local queue. Когда задача, работающая в пуле, создает другую задачу, она помещается в локальную очередь потока

Если у какого-то потока из пула заканчиваются таски, он пытается украсть таску из других очередей или из глобальной очереди

В начале приложения есть сколько то дежурных потоков в спящем состоянии. Когда появляется задача TaskScheduler будит один из потоков, и он начинают запрашивать новые таски.

Если все дежурные таски заполнены, то постепенно создаются новые.

Алгоритм выбора таски потоком
1. Поток освободился (закончил предыдущую работу).
2. Он обращается к глобальной очереди пула потоков и забирает оттуда первую задачу (по принципу FIFO).
3. Если глобальная очередь пуста, он проверяет свою локальную очередь.
4. Если и там пусто, он пытается «украсть» задачу из локальной очереди другого потока (Work Stealing).
5. Поток выполняет задачу. После завершения процесс повторяется.

Если задач нет, то поток переходит в спящий режим.

Если спустя KeepAlive времени (обычно 15-20 секунд) поток не проснулся, то он уничтожается

## Как вообще работает task

```cs
// 1. Код до await
Console.WriteLine("Шаг 1");

// 2. Сам await
await Task.Delay(500);

// 3. Код после await
Console.WriteLine("Шаг 2");
```

Этот код конвертируется в 
```cs
// 1. Выполняем то, что идет ДО await
Console.WriteLine("Шаг 1");

// Получаем объект ожидания (awaiter) для нашей задачи
var awaiter = Task.Delay(500).GetAwaiter();

// 2. Передаем в awaiter «задачу» (колбэк) с тем кодом, который идет ПОСЛЕ await
awaiter.OnCompleted(() => 
{
    // 3. Этот код выполнится только тогда, когда Delay завершится
    Console.WriteLine("Шаг 2");
});
```
*На самом деле нет, это очень упрощенная схема*

Сначала выполняется код до await на потоке A

Дошли до await - закидываем в очередь тасок Task.Delay(500) c коллбеком на completed

Далее таска выполнится на потоке B, увидит, что у нее есть код OnCompleted. На том же потоке будет выполнен этот делегат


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

## TaskCompletionSource
Класс, позволяющий самостоятельно управлять Task.

1. (Try)SetResult
2. (Try)SetCancelled
3. (Try)SetException

Каждый из этих методов переводит созданный Task в соответствующее состояние. Если Task уже находится в конченом состоянии (даже если в таком же), то выбрасывается исключение

Соответсвующий метод с Try не выбрасывает исключений, если операция невозможна, а просто возвращает false

## Обработка исключений

Если асинхронный метод упал с исключением, то тогда оно будет положено в объект Task, а потом, при вызове await на этот Task, будет выброшено снова.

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

## Dispose

### await using 

Это новая фича C# 8.0. Благодаря этому вызывается не просто Dispose, а DisposeAsync().
Это полезно, если объект использовал ресурсы и на их очистку требуется много времени.

Пример NpgsqlCommand

## IAsyncEnumerable

- Можно использовать yield, как в обычных генераторах
- CancellationToken нужно использовать с пометкой [EnumeratorCancellation]

# Cancellations tokens

Вся работа механизма CancellationToken строится на трех типах
- CancellationToken
- CancellationTokenSource
- CancellationTokenRegistration

## CancellationToken

Это значимый тип. С помощью него можно проверить 

1. не запрошена ли отмена операции
```cs
token.IsCancellationRequested; // property
```
2. Зарегистрировать действие, которое будет выполнено при отмене (паттерн наблюдатель)
```cs
CancellationTokenRegistration cancellationRegistration = cancellationToken.
    Register(() => tcs.SetCanceled(cancellationToken));
```

То есть непосредственно его нельзя отменить

## CancellationTokenSource

Объекты этого типа отвечают отмену ассоциированного с ними CancellationToken

```cs
using var source = new CancellationTokenSource();
// do sth
source.Cancel();
```

## CancellationTokenRegistration
Это подписка на действие, которое будет выполнено при отмене CancelltaionToken

## OperationCancelledException
Это исключение, которое нужно выбросить при отмене CancellationToken.
```cs
public async Task DoWorkAsync(CancellationToken token)
{
    for (int i = 0; i < 100; i++)
    {
        token.ThrowIfCancellationRequested(); 

        // Do some work
        await Task.Delay(100); 
    }
}
```

Если выбросить его из асинхронного метода, то Task будет в состоянии Cancelled