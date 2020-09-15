An overview about the metrics provided out of the box. Not all metrics might be support on Fabric and Forge. Refer to the tables for more details.

# JVM Metrics

These are metrics directly provided by the jvm like used and total heap or various others.
Please not that some might depend on the used OS, GC or other parameters, which will not be listed here.

## Class Loader

| Metric        | Forge         | Fabric        |
| ------------- | ------------- | ------------- |
| jvm.classes.loaded | :heavy_check_mark: | :heavy_check_mark: |
| jvm.classes.unloaded | :heavy_check_mark: | :heavy_check_mark: |

## Memory

| Metric        | Forge         | Fabric        |
| ------------- | ------------- | ------------- |
| jvm.buffer.count | :heavy_check_mark: | :heavy_check_mark: |
| jvm.buffer.memory.used | :heavy_check_mark: | :heavy_check_mark: |
| jvm.buffer.total.capacity | :heavy_check_mark: | :heavy_check_mark: |
| jvm.memory.used | :heavy_check_mark: | :heavy_check_mark: |
| jvm.memory.committed | :heavy_check_mark: | :heavy_check_mark: |
| jvm.memory.max | :heavy_check_mark: | :heavy_check_mark: |

## GC

| Metric        | Forge         | Fabric        |
| ------------- | ------------- | ------------- |
| jvm.gc.max.data.size | :heavy_check_mark: | :heavy_check_mark: |
| jvm.gc.live.data.size | :heavy_check_mark: | :heavy_check_mark: |
| jvm.gc.memory.promoted | :heavy_check_mark: | :heavy_check_mark: |
| jvm.gc.memory.allocated | :heavy_check_mark: | :heavy_check_mark: |
| jvm.gc.concurrent.phase.time | :heavy_check_mark: | :heavy_check_mark: |
| jvm.gc.pause | :heavy_check_mark: | :heavy_check_mark: |

## Processor

| Metric        | Forge         | Fabric        |
| ------------- | ------------- | ------------- |
| system.cpu.count | :heavy_check_mark: | :heavy_check_mark: |
| system.load.average.1m | :heavy_check_mark: | :heavy_check_mark: |
| system.cpu.usage | :heavy_check_mark: | :heavy_check_mark: |
| process.cpu.usage | :heavy_check_mark: | :heavy_check_mark: |

## Threads

| Metric        | Forge         | Fabric        |
| ------------- | ------------- | ------------- |
| jvm.threads.peak | :heavy_check_mark: | :heavy_check_mark: |
| jvm.threads.daemon | :heavy_check_mark: | :heavy_check_mark: |
| jvm.threads.live | :heavy_check_mark: | :heavy_check_mark: |
| jvm.threads.states | :heavy_check_mark: | :heavy_check_mark: |