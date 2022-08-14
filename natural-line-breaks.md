keep natural line breaks

Adding `parse_before = "trim"` guarantees a natural line break:

```
require("translate").setup({
    default = {
        command = "translate_shell",
        output = "floating",
        parse_before = "trim",
    },
})
```
