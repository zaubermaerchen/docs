# Pipeline tools

In a conventional Unix pipeline, a pipe primarily carries data from one process
to another. Pipe-driven software also gives meaning to the flow itself. The
small, composable tools below make that flow observable and controllable without
needing to understand the contents of the data being transferred.

External conditions or signals can control flow, while flow and lifecycle
transitions can drive other behavior, such as hooks or notifications. The
presence, absence, and transitions of flow can themselves act as signals. Each
tool has a distinct role; they do not all provide every capability.

An electrical circuit is a useful mental image for this interaction between
flow and signals, rather than a strict model of Unix pipes.

| Tool | Role |
| --- | --- |
| [`khsier`](https://github.com/zaubermaerchen/khsier) | Observe flow and lifecycle transitions |
| [`pipewisp`](https://github.com/zaubermaerchen/pipewisp) | React to lifecycle transitions |
| [`dam`](https://github.com/zaubermaerchen/dam) | Hold flow until release conditions are satisfied |
| [`outage`](https://github.com/zaubermaerchen/outage) | Cut flow when a condition is triggered |
| [`sluice`](https://github.com/zaubermaerchen/sluice) | Switch flow between open and closed states |
| [`sigtap`](https://github.com/zaubermaerchen/sigtap) | Turn Unix signals into a JSONL stream |

The tools share a common command-line and lifecycle interface, described in the
[interface specification](interface-spec.md) (in Japanese). How far each tool
follows it is tracked in the [implementation status](implementation-status.md).
