# Устройства, носители и хранение

**Статус:** частичная спецификация.

Иерархия: `disk → partition → filesystem → file`.

LBA адресует сектора; Object ID идентифицирует объект; namespace path представляет объект; Capability Handle используется субъектом для обращения.

Будущий Janus обнаруживает оборудование и передаёт VNU исходные сведения. Janus не создаёт объекты и не назначает Object ID. Для раннего PATA-эксперимента предусмотрен PCI enumeration, поиск IDE-контроллера и ATA `IDENTIFY DEVICE`.

Disk capabilities концептуально включают:
- `disk.info`
- `disk.read`
- `disk.write`
- `disk.format`
- `disk.ioctl`
- `disk.raw`

Partition capability ограничивает offset/length внутри диска и не является безусловной копией полномочий диска. Shell по умолчанию предполагается выдавать `disk.info` и `disk.read`, но не `disk.write`.

PATA — временная тестовая платформа, не архитектурное ограничение. В перспективе учитываются SATA, SAS и NVMe.
