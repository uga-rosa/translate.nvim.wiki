This is definitely the most convenient plugin I've ever used on neovim, I use translate-shell for translation.

It is very powerful, as described in the README, it can get translation results in many ways.

For me, there is no problem with [#5](https://github.com/uga-rosa/translate.nvim/issues/5) when translating between English and Chinese.

Here we mainly explain how to get translation in VISUAL mode.

The default is to split multiple lines according to the end-of-sentence symbol. It supports all modes, if your native language ending symbol is not provided to the plugin, it will cause inaccurate multi-line splitting, if so, you can file an issue or pr. 

If you want to translate all the results into one line，You can configure it like this:

```
local options = {
    default = {
        command = "translate_shell",
        output = "floating",
        parse_before = "trim",
        parse_after = "oneline",
    },
    preset = {
        output = {
            split = {
                min_size = 8
            }
        }
    }
}

require("translate").setup(options)
```

If you want to display all translation results in line number and indentation before translation (currently it is not for floating)，You can set it like below，This is also my configuration:

```
local options = {
    default = {
        command = "translate_shell",
        output = "floating",
        parse_after = "no_handle",
        parse_before = "trim",
    },
    preset = {
        output = {
            split = {
                min_size = 8
            }
        }
    }
}

require("translate").setup(options)
```
