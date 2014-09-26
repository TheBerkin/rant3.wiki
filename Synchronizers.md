Synchronizers are state objects used to manipulate how blocks select items. They are created using the [`sync`](sync) function. Among their many uses are synchronizing selections between several blocks, causing blocks to select different items each time, and forcing items to be selected in order.

When `sync` is called, the resulting synchronizer will be applied to the next block encountered in the pattern. If the next block is a repeater, it will be applied to every iteration. 

After a synchronizer is used, it will persist until the pattern finishes executing. This means that if `sync` is called twice with the same ID, it will reuse the same synchronizer instead of creating a new one each time. This is imperative to their functionality.