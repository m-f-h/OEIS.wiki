More help and info about GitHub pages: (UNDER CONSTRUCTION -- Cleanup required!)

* We decided to move most general technical info, not specifically related to the OEIS GitHub pages,
to [the main GitHub pages repo wiki /m-f-h.github.io/wiki](/m-f-h/m-f-h.github.io/wiki).

* Also, **don't forget (again!!)** that true GitHub pages should be reserved for HTML pages, assets & code (`.py` & `.gp` files) which require to be displayed as a web page (e.g., with JavaScript) or downloaded "as is".
* For most other content, the wiki is the better option for many good reasons.

So, what about the files in the [/OEIS repo](/m-f-h/OEIS)?
- `.html` files will be published verbatim on [https://m-f-h.github.io/OEIS/](https://m-f-h.github.io/OEIS/).
- `.py` and `.gp` files are also published at the above URL, but won't be shown in the Table of Contents,
   nor displayed in the browser, but directly downloaded.
- `.md` files will by formatted to html through Jekyll, using [_layouts/default.html](https://github.com/m-f-h/OEIS/blob/main/_layouts/default.html)
- They **must not have ':'** in the filename. (else => Error: unknown scheme / protocol)
- They may have a **YAML header** (or not), which my have entries `title: ...`, `permalink: ...`, `mathjax: true`, or any other (standard or custom) entry.
  - These parameters are available in the templates such as `_layouts/default.html` as `page.title`, `page.permalink`, ...
  - If the YAML header has `permalink: /short/` or `permalink: name.html`, it makes the page available as `https://m-f-h.github.io/OEIS/short` 
    or `https://m-f-h.github.io/OEIS/name.html`, respectively.
  - If the header does not contain `title:...`,
    then `page.title` is inferred from the first "header line" (`# Title` or `## Subtitle`) in the body.
    (More precisely, the `# Title` is stripped of HTML such as links, italics and superscripts, which do work in `# Title`:
    - see for example [this page](/A035014/) which has "[A035014](...oeis.org/...) *et al.*: blah..." in its title.)
    - The reason is that they `htmlencode` the `{{page.title}}`.
    - For the same reason, you **can not use any HTML** (`<i>`, `<sup>`, ...) in `title: ...`.
      It would be shown verbatim in the `<h1>{{page.title}}</h1>`.
  - The standard layout prints `<h1>{{page.title}}</h1>` **in addition** to any `# Title` in the body.
  - Thus, if `title:...` is omitted in the header and `page.title` is inferred from `# Title` (or `## Subtitle`) in the body,
    this **title is printed twice!**
     NOTE TO MYSELF: **I must implement a `hide_title: true` option.**
     BUT, I don't know yet in which file (of the `minima` theme I use) the `{{page.title}}` appears.
    I have only made a local copy of `_layouts/default.html`, which has `{{ content }}`. The `{{page.title}}` must be somewhere inside that.
    Maybe some `page.html` or so...
  but it looks fine in the "Tables of Contents".
  - If `title: ...` is given in the header, it will be used in the pages' "Tables of Contents",
    **and** it will appear on the web page as an < H1 > title,
    possibly **in addition** to a title given `# Title` in the body. (So it looks weird if both are given.
    Rather use a different `## Subtitle` in the body, if `title:...` is given.
  - If `title:` isn't given, the `# ...` will be used in the website's "Table of Contents" (part of which is displayed on the bottom of each page).
  - If neither `title:...` not `#...` is given, the filename will be used as page title and in the Table of Contents
  - Don't use HTML (like < i >, < sup >, ...) in `title:...`, it will appear correctly in the table of contents,
    but "escaped" and visible verbatim on the web page.
    Better use `# Title with HTML` in the first line of the body. Also math typeset with $...$ (cf. below) in `# Title...` appears nicely,
    but only on pages that have MathJax enabled.

   
  - The YAML header can have `mathjax: true` in order to use $ ... $ and $$ ... $$ for math formatting.
    - This will work fine in `# Title`, but not(double-check!) in `title: ...`
    - for can't be used Such math is not nicely displayed in the `title:`
      (where HTML entities are "escaped", so < i >, < sup >, ... will be visible),
 

- The YAML header can have `mathjax: true` in order to use $ ... $ and $$ ... $$ for math formatting.
- This can't be used Such math is not nicely displayed in the `title:` (where HTML entities are "escaped", so < i >, < sup >, ... will be visible),
  but it looks fine in the "Tables of Contents".

