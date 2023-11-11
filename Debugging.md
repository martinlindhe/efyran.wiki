## Debugging

To begin, type `/debug`

This will toggle the display of debug messages on the current toon.

This value defaults to false and is not remembered across sessions.

If you want to permanently enable debugging, you need to add a per-character setting:

```lua
return {
    debug = true, -- enable debug logging for this peer

    ...[snip]...
}
```
