# Parallel

```cs
Parallel.For(0, 10, i => Console.WriteLine(i));
Parallel.ForEach(Enumerable.Range(0, 10), i => Console.WriteLine(i));
Parallel.Invoke(
    () => Console.WriteLine(1),
    () => Console.WriteLine(2),
    () => Console.WriteLine(3));

var options = new ParallelOptions
{
    CancellationToken = cancellationToken,
    MaxDegreeOfParallelism = 10,
};
```

## Примитивы синхронизации

### Lock 
Это Mutex

```cs
var lockKey = new object();
lock (lockKey)
{
    Console.WriteLine("Hello from locked code!");
}

object obj = new object();
bool lockTaken = false;
try
{
    Monitor.Enter(obj, ref lockTaken);
    Console.WriteLine("Hello from locked code!");
}
finally
{
if (lockTaken)
    Monitor.Exit(obj);
}
```

Делать lock можно только на ссылочных типах

У всех ссылочных типов есть свойство LockedThreadId. При lock туда устанавливается значение текущего потока, если оно сейчас равно null


### Семафор
Имеет внутри счетчик, ограничивающий число потоков, одновременно обращающихся к объекту

#### Semaphor
Этот класс является оберткой над объектом синхронизации ядра. Он может быть именованным и его могут видеть даже другие процессы

Не поддерживает асинхронное ожидание доступа

#### SemaphorSlim

Гораздо легче Semaphor. Прокручивает цикл, ожидая, что ресурс вот-вот освободится. Используется для работы внутри одного приложения

Можно использовать асинхронно и передавать CancellationToken в WaitOne и WaitOneAsync

## Потокобезопасные коллекции в .NET
```cs
using System.Collections.Concurrent;

ConcurrentDictonary<TKey, TValue>
ConcurrentBag<T>
ConcurrentQueue<T>
ConcurrentStack<T>
```