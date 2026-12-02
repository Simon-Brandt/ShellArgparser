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

#### 6.2.5. Argparser

<details open>

<summary>Contents of <code>test_argparser.sh</code></summary>

<!-- <include command="sed '3,28d;/shellcheck/d' ../parser_comparison/cli_example_medium/test_argparser.sh" lang="bash"> -->
```bash
#!/usr/bin/env bash

# Parse the arguments.
args=(
    "id       | subcommands | short_opts | long_opts | val_names   | defaults | choices | type | arg_no | arg_group            | help                                                            "
    "in_file  |             |            |           | source      |          |         | file | 1      | Positional arguments | the template HTML file to fill in                               "
    "out_file |             |            |           | destination |          |         | file | 1      | Positional arguments | the output HTML file                                            "
    "name     |             | -n         | --name    | NAME        |          |         | str  | 1      | Mandatory options    | the name of the homepage's owner                                "
    "age      |             | -a         | --age     | AGE         |          |         | uint | 1      | Mandatory options    | the current age of the homepage's owner                         "
    "role     |             | -r         | --role    | ROLE        |          | u,m,b   | char | 1      | Mandatory options    | the role of the homepage's owner (u: user, m: moderator, b: bot)"
    "verbose  |             | -v         | --verbose |             | false    |         | bool | 0      | Optional options     | output verbose information                                      "
    "exit     |             | -e         | --exit    |             | false    |         | bool | 0      | Optional options     | exit directly after parsing, for runtime assessment             "
)
source argparser -- "$@"

# Set the role to its long form.
case "${role}" in
    "u") role="User" ;;
    "m") role="Moderator" ;;
    "b") role="Bot" ;;
esac

# Possibly, exit prematurely.
[[ "${exit}" == true ]] && exit

# Run the HTML processor.
if [[ "$0" == */* ]]; then
    cd "${0%/*.sh}" || exit 1
fi
source process_html_template.sh
```
<!-- </include> -->

</details>

Example calls:

```bash
# Long options.
bash test_argparser.sh --verbose --name="A. R. G. Parser" --age=2 --role=b template.html argparser.html

# Short options.
bash test_argparser.sh -v -n "A. R. G. Parser" -a 2 -r b template.html argparser.html

# Leading positional arguments.
bash test_argparser.sh template.html argparser.html -v -n "A. R. G. Parser" -a 2 -r b

# Positional arguments delimiter "--".
bash test_argparser.sh --verbose --name="A. R. G. Parser" --age=2 --role=b -- template.html argparser.html

# Positional arguments delimiter "++".
bash test_argparser.sh -v -n "A. R. G. Parser" -- template.html argparser.html ++ -a 2 -r b

# Intermixed positional arguments.
bash test_argparser.sh --verbose --name="A. R. G. Parser" template.html --age=2 argparser.html --role=b

# Help, usage, and version messages.
bash test_argparser.sh --help
bash test_argparser.sh --usage
bash test_argparser.sh --version
```

[&#129092;&nbsp;6.2.4. docopts](docopts.md)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[6.3. Runtime comparison&nbsp;&#129094;](../runtime_comparison.md)
