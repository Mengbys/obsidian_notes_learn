# Pattern Learn Notes

## Vim Pattern

### Basic

| symbol     | example     | functionality                           |
| ---------- | ----------- | --------------------------------------- |
| `*`        | `/a*`       | match zero or more times                |
| `+`        | `/a\+`      | match one or more times                 |
| `=` or `?` | `/a\=`      | match zero or one time                  |
| `()`       | `/\(ab\)*`  | to match a whole string                 |
| `\{,}`     | `/ab\{3,5}` | specify match times (3 to 5 times here) |
| `.`        | `/a.*`      | match any character                     |
| `\|`       | `/foo\|bar` | means or                                |
| `[]`       | `/[a-z]`    | range. a to z                           |
| `^`        | `/^apple`   | start position of a line                |
| `$`        | `/apple$`   | end position of a line                  |
| `<`        | `/\<apple`  | beginning of a word                     |
| `>`        | `/apple\>`  | end of a word                           |
| `%^`       | `/\%^apple` | beginning of a file                     |
| `%$`       | `/apple\%$` | end of a file                           |
| `\c`       | `\capple`   | ignore case                             |
| `\C`       | `\Capple`   | match case                              |

### More About `[]`

More examples:
`[0123456789abcdef]` Specify every character.
`[0-9a-zA-Z]` All numbers and all letters.
`[^abc]` Exclude character a, b and c.

Predefined ranges:
`\d` Digit, equal to `[0-9]`.
`\l` Lower letters, equal to `[a-z]`.
`\u` Upper letters, equal to `[A-Z]`.
`\w` Word characters, equal to `[0-9A-Za-z]_`

### Vim Substitute

| symbol      | example                    | functionality                          |
| ----------- | -------------------------- | -------------------------------------- |
| `\0`        | `:s/apple/\0pie/g`         | replace with the whole matched pattern |
| `\1`        | `:s/\(a\)pple/\1irplane/g` | replace with the first `()`            |
| `\2`        | `:s/\(a\)pp\(le\)/ab\2/g`  | replace with the second `()`           |
| `\3` ~ `\9` | `LUE`                      | replace with the x-th `()`             | 

### Vim Magic Feature

Use `\v` to type less backslash. For examples, `/\(ab\)*` is equivalent to `/\v(ab)*`, `/foo\|bar` is equivalent to `/\vfoo|bar`.  More information can be found in `:help magic`.

## Regular Expression in JSON

### Basic

| symbol     | example            | functionality                           |
| ---------- | ------------------ | --------------------------------------- |
| `*`        | `/a*`              | match zero or more times                |
| `+`        | `/a+`              | match one or more times                 |
| `?`        | `/a?`              | match zero or one time                  |
| `{,}`      | `/ab{3,5}`         | specify match times (3 to 5 times here) |
| `.`        | `/a.*`             | match any character                     |
| `vert_bar` | `/foo ver_bar bar` | means or                                |
| `[]`       | `/[a-z]`           | range a to z                           |
| `[^]`      | `/[^a-z]`          | range exclude                           | 
| `^`        | `/^apple`          | start position of a line                |
| `$`        | `/apple$`          | end position of a line                  |
| `\b`       | `\bapple\b`        | word boundary                           |

There are many difference compared with vim pattern. 

1. Regex pattern use less backslash `\`.
2. Regex pattern doesn't use `=` to match zero or one times.
3. Regex pattern use `\b` while vim pattern use `\<` `\>` to stand for word boundary.
4. Regex pattern doesn't have `\c` and `\C` to be case-insensitive or case-sensitive.

### Advanced Usage of Regex Pattern

| symbol  | example               | functionality                                       |
| ------- | --------------------- | --------------------------------------------------- |
| x(?=y)  | `/apple(?=pie)`       | match "apple" only if it is followed by "pie"       |
| x(?!y)  | `/apple(?!pie`        | match "apple" only if it is not followed by "pie"   |
| (?<=y)x | `/(?<=water)melon`    | match "melon" only if it is preceded by "water"     |
| (?<!y)x | `/(?<!water)melon`    | match "melon" only if it is not preceded by "water" |
| `\n`    | `/apple(,)\sorange\1` | same as [Vim Substitute](###vim-substitute)         | 

Refer from [Regular expressions - JavaScript | MDN (mozilla.org)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions).

## Glob Pattern

The glob command, short for global, originates in the earliest versions of Bell Labs' Unix. Glob pattern is usually used for matching filename. Typical usage in unix: `rm *.txt`.

| symbol   | example        | functionality                                       |
| -------- | -------------- | --------------------------------------------------- |
| `*`      | `Law*`         | matches any number of any characters including none |
| `?`      | `Law?`         | match any single characters                         |
| `[abc]`  | `[CB]at`       | same as regular expression                          |
| `[a-z]`  | `letter_[0-9]` | same as regular expression                          |
| `[!abc]` | `[!C]at`       | range exclude                                       |
| `.*`     | `.*.yaml`      | search for hidden file                              |

### Compare to Regular Expression

| common wildcard | equivalent regular expression |
| --------------- | ----------------------------- |
| `?`             | `.`                           |
| `*`             | `.*`                          |



