**My own to-do notes**

These operators might be worth adding to the main library:

* Operator `replaceIf`, which would take value + predicate. It could handle async predicate separately, implement spreading internally, and provide the platform for `appendIf` + `prependIf` without having to add them.

P.S. I had to revert async callback, because `map` returns Promise, which `spread` cannot handle, and I cannot use `wait` there, because it throws in sync pipeline.

Perhaps it would be a good idea to add sync `wait` to just pass-through.

