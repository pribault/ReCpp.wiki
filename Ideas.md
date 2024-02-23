This page lists improvement ideas for an undefined future version.
Don't hesitate to submit new ideas.

| Task | Description |
| --- | --- |
| Improve SchedulableQueue | Switch to a lock free data structure |
| Resilience to allocation failures  | ReCpp uses shared pointers to hide implementations and allow classes to be copyable. There is currently no strategy in case of allocation failures, one should be defined in order to forward the allocation failure exception |
