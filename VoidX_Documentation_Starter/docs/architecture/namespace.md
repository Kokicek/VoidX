# Namespace и разрешение путей

**Статус:** концептуальная спецификация.

Namespace path — человекочитаемый путь в конкретном представлении, не идентичность объекта.

Примеры предполагаемого синтаксиса:

```text
root://system/devices/pata0/master
root://system/devices/pata0/master/part0
root://system/fs/root
root://system/fs/root/system/kernel/vnu
```

Песочницы могут иметь разные namespace views. Если capability отсутствует, объект отсутствует в представлении. Предполагаемое поведение path resolution — `ENOENT`, чтобы не раскрывать существование недоступных объектов.

Концептуальный `resolve`: разобрать путь → получить root namespace capability → lookup сегментов → проверить capability на переход → вернуть object handle и полномочия либо ошибку.

Синтаксис, aliases, rename, symlinks и атомарность операций ещё не определены.
