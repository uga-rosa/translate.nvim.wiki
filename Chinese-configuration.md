For Chinese users who use `translate-shell` to translate, some special characters may not be translated successfully.

You can define `hooks function` to handle them:

```
local replace_char = {
    ["u003d"] = "=",
    ["＃"] = "#",
}

require("translate").setup({
        default = {
            command = "translate_shell",
            output = "floating",
            parse_before = "trim",
            parse_after = "replace_symbols",
        },
        preset = {
            output = {
                split = {
                    min_size = 8,
                },
                floating = {
                    border = "single",
                },
            },
        },
        parse_after = {
            replace_symbols = {
                cmd = function(lines_tab)
                    -- replace some special symbols
                    for i, line in ipairs(lines_tab) do
                        for char, rep in pairs(replace_char) do
                            if line:match(char) then
                                lines_tab[i] = line:gsub(char, rep)
                            end
                        end
                    end
                    return lines_tab
                end,
            },
        },
    }
)
```