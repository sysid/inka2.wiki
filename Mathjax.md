Essentially, **inka2** simply converts `$...$` to `\(...\)` and `$$...$$` to `\[...\]` (where `...` is some *MathJax* expression).

If you want to use `$` not as a special symbol, but as a character, you must escape it: `\$`.

Make sure before and after `$$` is a newline.
