<!--
###############################################################################
#                                                                             #
# Copyright 2025-2026 Simon Brandt                                            #
#                                                                             #
# Licensed under the Apache License, Version 2.0 (the "License");             #
# you may not use this file except in compliance with the License.            #
# You may obtain a copy of the License at                                     #
#                                                                             #
#     http://www.apache.org/licenses/LICENSE-2.0                              #
#                                                                             #
# Unless required by applicable law or agreed to in writing, software         #
# distributed under the License is distributed on an "AS IS" BASIS,           #
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.    #
# See the License for the specific language governing permissions and         #
# limitations under the License.                                              #
#                                                                             #
###############################################################################
-->

### 9.2. Colors and styles

The Argparser employs [Select Graphic Rendition (SGR) ANSI escape sequence codes](https://en.wikipedia.org/wiki/ANSI_escape_code#Select_Graphic_Rendition_parameters "wikipedia.org &rightarrow; ANSI escape code &rightarrow; Select Graphic Rendition parameters") to set the appearance of help, usage, version, error, and warning messages. To this end, you can use an [`ARGPARSER_STYLE_FILE`](environment_variables/environment_variables.md#9446-argparser_style_file) or fall back to the Argparser's default colors and styles.

> [!NOTE]
> The five environment variables previously used for stylization, *viz.* [`ARGPARSER_HELP_STYLE`](environment_variables/environment_variables.md#9433-argparser_help_style), [`ARGPARSER_USAGE_STYLE`](environment_variables/environment_variables.md#9459-argparser_usage_style), [`ARGPARSER_VERSION_STYLE`](environment_variables/environment_variables.md#9469-argparser_version_style), [`ARGPARSER_ERROR_STYLE`](environment_variables/environment_variables.md#9424-argparser_error_style), and [`ARGPARSER_WARNING_STYLE`](environment_variables/environment_variables.md#9470-argparser_warning_style), are deprecated and will be removed in `v2.0.0`, in favor of the more fine-grained control the style file offers.

Since the escape codes are nonprintable, not all terminals or text editors may support them. Many terminals do, while *e.g.* [`less`](https://man7.org/linux/man-pages/man1/less.1.html "man7.org &rightarrow; man pages &rightarrow; less(1)") has a dedicated flag, `--raw-control-chars`.

When [`ARGPARSER_USE_STYLES`](environment_variables/environment_variables.md#9463-argparser_use_styles) is set to `"tty"`, the escape sequences are only included when `STDOUT`/`STDERR` is a terminal, keeping files plain ASCII for simpler parsing. Note that, when your arguments definition or help file includes non-ASCII characters (as is usual for almost any language other than English varieties), the output contains these characters as well. You can also entirely disable the style inclusion by setting [`ARGPARSER_USE_STYLES`](environment_variables/environment_variables.md#9463-argparser_use_styles) to `"never"`, or enable it selectively for files using `"file"` as argument. `"always"`, in turn, activates the styles for both terminals and files.

You can also enable or disable specifically colors, using [`ARGPARSER_USE_COLORS`](environment_variables/environment_variables.md#9460-argparser_use_colors). When set in the environment, on the command line, or in a configuration file, it allows overriding the informal [no-color standard](https://no-color.org/ "no-color.org")'s `NO_COLOR` environment variable and the [force-color standard](https://force-color.org/ "force-color.org")'s `FORCE_COLOR` environment variable. If given, and not set to the empty string, the former globally disables ANSI colorization in any software supporting the standard, including the Argparser, while the latter globally enabled it. [`ARGPARSER_USE_COLORS`](environment_variables/environment_variables.md#9460-argparser_use_colors) then disables `NO_COLOR`'s and `FORCE_COLOR`'s effect selectively for the Argparser, if desired, and turn the colors back on/off. If both `NO_COLOR` and `FORCE_COLOR` are given, `NO_COLOR` overrides `FORCE_COLOR`, which is the usual interpretation of the (formally unspecified) precedence of the two standards.

A number of colors, as well as text and frame styles, are available. You don't need to remember the SGR codes and Unicode codepoints/characters, they're only internally used and given here for reference of what to expect from the keywords for the colors and styles. Further note that the actual RGB/Hex color values will depend on the output device.

<!-- <table caption="Available colors and their SGR codes"> -->
*Tab. 7: Available colors and their SGR codes.*

| Color                                   | SGR code |
| --------------------------------------- | -------- |
| $\small\textsf{\color{black}black}$     | `30`     |
| $\small\textsf{\color{red}red}$         | `31`     |
| $\small\textsf{\color{green}green}$     | `32`     |
| $\small\textsf{\color{orange}yellow}$   | `33`     |
| $\small\textsf{\color{blue}blue}$       | `34`     |
| $\small\textsf{\color{magenta}magenta}$ | `35`     |
| $\small\textsf{\color{cyan}cyan}$       | `36`     |
| $\small\textsf{\color{lightgray}white}$ | `37`     |

<!-- <table caption="Available text styles and their SGR codes"> -->
*Tab. 8: Available text styles and their SGR codes.*

| Style         | SGR code |
| ------------- | -------- |
| `normal`      | `22`     |
| `bold`        | `1`      |
| `faint`       | `2`      |
| `italic`      | `3`      |
| `underline`   | `4`      |
| `double`      | `21`     |
| `overline`    | `53`     |
| `crossed-out` | `9`      |
| `blink`       | `5`      |
| `reverse`     | `7`      |

<!-- <table caption="Available frame styles"> -->
*Tab. 9: Available frame styles.*

| Style              | Property | Positions      |
| ------------------ | -------- | -------------- |
| `ASCII`            | stroke   | corners, lines |
| `angular`          | stroke   | corners        |
| `rounded`          | stroke   | corners        |
| `double`           | stroke   | corners, lines |
| `solid`            | stroke   | lines          |
| `double-dashed`    | stroke   | lines          |
| `triple-dashed`    | stroke   | lines          |
| `quadruple-dashed` | stroke   | lines          |
| `thin`             | weight   | corners, lines |
| `thick`            | weight   | corners, lines |
| `double`           | weight   | corners, lines |

Not all frame styles look good together. The following combinations should be the most important:

```text
                  ASCII          thin         thick   double
                           angular  rounded  angular
                  +----+   ┌────┐   ╭────╮   ┏━━━━┓   ╔════╗
solid             |    |   │    │   │    │   ┃    ┃   ║    ║
                  +----+   └────┘   ╰────╯   ┗━━━━┛   ╚════╝
                           ┌╌╌╌╌┐   ╭╌╌╌╌╮   ┏╍╍╍╍┓
double-dashed              ╎    ╎   ╎    ╎   ╏    ╏
                           └╌╌╌╌┘   ╰╌╌╌╌╯   ┗╍╍╍╍┛
                           ┌┄┄┄┄┐   ╭┄┄┄┄╮   ┏┅┅┅┅┓
triple-dashed              ┆    ┆   ┆    ┆   ┇    ┇
                           └┄┄┄┄┘   ╰┄┄┄┄╯   ┗┅┅┅┅┛
                           ┌┈┈┈┈┐   ╭┈┈┈┈╮   ┏┉┉┉┉┓
quadruple-dashed           ┊    ┊   ┊    ┊   ┋    ┋
                           └┈┈┈┈┘   ╰┈┈┈┈╯   ┗┉┉┉┉┛
```

While colors overwrite each other, some styles can be combined. For instance, the default value for error message captions is `"red,bold,reverse"`, meaning to colorize the message in red and to format it in bold font, using reverse video. Regarding frame styles, `"red,rounded"` is used for error message frames in the template [`styles.cfg`](../../resources/styles.cfg), setting the frame to be red and to use rounded corners (alongside the default `thin` line width and `solid` line style). Other useful combinations for text styles may include `"faint"` and `"italic"` or `"bold"` and `"underline"`. The order of giving the colors and styles in the style file or the environment variables' values does only matter if multiple colors are given, when the last one "wins". Else, the colors and text styles are simply composed (concatenated), whereas frame styles are only in part compatible (*e.g.*, there are no thick, rounded corners since Unicode lacks characters for them, so thin, rounded corners are used, instead).

There are a further 24 colors supported, *viz.*, bright and background colors (including bright background colors). By prefixing the color names with `bright_`, you obtain the bright foreground ANSI colors from the 90&ndash;97 range. By suffixing them with `_bg`, you obtain the background colors from the 40&ndash;47 range, and by using both the `bright_` prefix and the `_bg` suffix, you obtain the bright background colors from the 100&ndash;107 range. The suffix `_fg` is also supported (both with and without `bright_` prefix) and yields the normal foreground colors, just as without specifying a suffix.

Note that not all terminals support bright or background colors and may use substitute colors or ignore the escape sequences. Thus, the Argparser does not, and will never, use these extensions by default, only the eight classic ANSI foreground colors.

Currently, the following message keys are supported, for usage in the [`ARGPARSER_STYLE_FILE`](environment_variables/environment_variables.md#9446-argparser_style_file), with the default values as shown:

```ini
argument_group   = "cyan,bold,reverse"
choice_values    = "yellow"
default_text     = "italic"
default_values   = "cyan,italic"
deprecation_note = "red,bold"
description_text = "italic"
error_caption    = "red,bold,reverse"
error_frame      = "red,ASCII"
error_text       = "red"
help_caption     = "cyan,bold,reverse"
help_frame       = "cyan,ASCII"
help_text        = "normal"
help_usage       = "green,bold"
long_options     = "magenta,bold"
remark_text      = "italic"
script_name      = "bold"
short_options    = "green,bold"
usage_caption    = "green,bold,reverse"
usage_frame      = "green,ASCII"
value_names      = "blue"
version_caption  = "magenta,bold,reverse"
version_frame    = "magenta,ASCII"
version_text     = "normal"
warning_caption  = "yellow,bold,reverse"
warning_frame    = "yellow,ASCII"
warning_text     = "yellow"
```
<!-- </include> -->

[&#129092;&nbsp;9.1. Arguments definition](arguments_definition.md)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[9.3. Include directives&nbsp;&#129094;](include_directives.md)
