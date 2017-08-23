Red Star ships with a Custom Commands plugin that allows users to create their own commands that output text, and change based on the input. The Custom Commands mini-language is documented here.
## Tag Information
Tags are snippets that perform actions. They follow this syntax: `<tag:arg1;arg2;arg3>` and can be nested indefinitely.
### Input Tags
- `args`
  - Syntax: `<args:(number or *)>`
  - Description: The `args` tag replaces itself with the input of the command's user. Use a number for a specific word, or `*` for all words.
- `username`
  - Syntax: `<username>`
  - Description: The `username` tag replaces itself with the command user's raw name.
- `usernick`
  - Syntax: `<usernick>`
  - Description: The `usernick` tag replaces itself with the command user's nickname, or raw name if they don't have one.
- `usermention`
  - Syntax: `<usermention>`
  - Description: The `usermention` tag replaces itself with a @mention of the command's user.
- `authorname`
  - Syntax: `<authorname>`
  - Description: The `authorname` tag replaces itself with the raw name of the command's author.
- `authornick`
  - Syntax: `<authornick>`
  - Description: The `authornick` tag replaces itself with the nickname of the command's author, or raw name if they don't have one.
### Control Flow Tags
- `if`
  - Syntax: `<if:condition;true;false>`
  - Description: The `if` tag checks if `condition` is true. If it is, it replaces itself with the `true` argument; otherwise it replaces itself with the `false` argument.
- `not`
  - Syntax: `<not:condition>`
  - Description: The `not` tag inverts the truthiness of `condition`; if `condition` is `true` it replaces itself with `false`, and vice versa.
- `isempty`
  - Syntax: `<isempty:arg>`
  - Description: The `isempty` tag replaces itself with `true` if `arg` is blank and `false` otherwise.
- `equals`
  - Syntax: `<equals:arg1;arg2;...>`
  - Description: The `equals` tag replaces itself with `true` if all its arguments are the same and `false` otherwise.
- `hasrole`
  - Syntax: `<hasrole:role>`
  - Description: The `hasrole` tag replaces itself with `true` if the command's user has the role specified and `false` if they do not.
- `random`
  - Syntax: `<random:arg1;arg2;...>`
  - Description: The `random` tag replaces itself with one of its arguments, chosen randomly.
### Text transforming tags
- `upper`
  - Syntax: `<upper:text>`
  - Description: The `upper` tag replaces itself with an `ALL-CAPS` version of `text`.
- `lower`
  - Syntax: `<lower:text>`
  - Description: The `lower` tag replaces itself with a `no-caps` version of `text`.
- `rot13`
  - Syntax: `<rot13:text>`
  - Description: The `rot13` tag replaces itself with a version of `text` that has all of its letters rotated 13 places in the alphabet.
### Miscellaneous tags
- `delcall`
  - Syntax: `<delcall>`
  - Description: Including `delcall` in a Custom Command causes the bot to delete the invoking command.
- `embed`
  - Syntax: `<embed:argument=value;...>`
  - Description: Generates an embed message when the custom command is called, using the arguments presented.
  - Arguments: must be presented in the `argument=value` format, separated by `=` signs. If required, those can be escaped like `\=`. Accepts a number of reserved arguments, such as:
    - `!title=<string>`: sets the embed title, accepts any string.
    - `!colour/!color=<hexadecimal>`: sets the embed colour, accepts any hexadecimal colour. FF0000 is the default.
    - `!url=<url>`: sets the url for the title to lead to.
    - `!thumbnail=<url>`: sets the thumbnail image (upper right corner). Requires a valid http(s) link to an image.
    - `!image=<url>`: sets the embed image (bottom). Requires a valid http(s) link to an image.
    - `!desc/!description=<string>`: sets the embed description. Description can handle hidden links in `[text](link)` format.
    - `<name>=<value>(=<inline>)`: any other arguments add a field to the embed, with corresponding name and text value. Inline can be true or false. Name can be up to 256 symbols, Value can be up to 1024 symbols.
- `noembed`
  - Syntax `<noembed:url>`
  - Description: replaces itself with the url encased in `<>` for compatibility purposes.