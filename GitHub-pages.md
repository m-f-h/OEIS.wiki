More help and info about GitHub pages: (UNDER CONSTRUCTION -- Cleanup required!)

* We decided to move most general technical info **not specifically related to the OEIS** GitHub pages,
to [our main GitHub pages repo wiki `/m-f-h.github.io/wiki`](/m-f-h/m-f-h.github.io/wiki).

* Also, **don't forget (again!!)** that true GitHub pages should be reserved for HTML pages, assets & code (`.py` & `.gp` files) which require to be displayed as a web page (e.g., with JavaScript) or downloaded "as is".
* For most other content, the wiki is the better option for many good reasons.

So, what about the files in the [/OEIS repo](/m-f-h/OEIS)?
- `.html` files will be published verbatim on [https://m-f-h.github.io/OEIS/](https://m-f-h.github.io/OEIS/).
- `.py` and `.gp` files are also published at the above URL, but won't be shown in the Table of Contents,
   nor displayed in the browser, but directly downloaded.
- `.md` files will by formatted to html through Jekyll, using [_layouts/default.html](https://github.com/m-f-h/OEIS/blob/main/_layouts/default.html)

### Format of `.md` files
- They **must not have ":"** in the filename. (else => Error: unknown scheme / protocol)
- They may have a **YAML header** (or not), which may have entries `title: ...`, `permalink: ...`, `mathjax: true`, or any other (standard or custom) entry.
  - the parameter given in any such entry will then be available as `page.title` etc.

  - If the YAML header has `permalink: /short/` or `permalink: name.html`,
    it makes the page available as `https://m-f-h.github.io/OEIS/short` or `https://m-f-h.github.io/OEIS/name.html`, respectively.

  - The YAML header can have `mathjax: true` in order to use $ ... $ and $$ ... $$ for math formatting **on that page**.
    - This works fine in `# Title`; it *can* be used in `title: ...`
    - In the "Tables of Content" (e.g., "archives", but also the "Other pages" list on bottom of each page),
     `page.title` is used. That's stripped of rich text/HTML formatting tags,
      but $ \LaTeX $ is preserved and rendered correctly [in the "Tables of Content"!] **only(!) on pages which have
     MathJax enabled**.

  - If the header does not contain `title:...`,
    then `page.title` is inferred from the first "header line" (`# Title` or `## Subtitle`) in the body.
    But the `# Title` is stripped of HTML such as links, italics and superscripts, which do work well in `# Title`:
    - see for example [this page](/A035014/) which has "[A035014](...oeis.org/...) *et al.*: blah..." in its title.)
    - The reason is that they `htmlencode` the `{{page.title}}`.
    - For the same reason, you **can not use any HTML** (`<i>`, `<sup>`, ...) in `title: ...`.
      It would be shown verbatim in the `<h1>{{page.title}}</h1>`.
  - The standard layout prints `<h1>{{page.title}}</h1>` **in addition** to any `# Title` in the body.
  - Thus, if `title:...` is omitted in the header and `page.title` is inferred from `# Title` (or `## Subtitle`) in the body,
    this **title is printed twice!** -- Once without the right text formatting, then with.
  - Use at least `## Subtitle` instead, so that it is formatted slightly different.

    NOTE TO MYSELF: **I must implement a `hide_title: true` option.**
     BUT, I don't know yet in which file (of the `minima` theme I use) the `{{page.title}}` appears.
    I have only made a local copy of `_layouts/default.html`, which has `{{ content }}`. The `{{page.title}}` must be somewhere inside that.
    Probably some `(_includes|_layouts)/page.html` in the original `Minimal` theme...

  - In the pages' "Tables of Contents", `{{page.title}}`` is used: no HTML but $...$ OK on the pages with MathJax enabled.

    possibly **in addition** to a title given `# Title` in the body. (So it looks weird if both are given.
  - If `title:` isn't given, the `# ...` will be used in the website's "Table of Contents" (part of which is displayed on the bottom of each page).
  - If neither `title:...` not `#...` is given, the filename will be used as page title and in the Table of Contents
  - Don't use HTML (like < i >, < sup >, ...) in `title:...`, it will appear correctly in the table of contents,
    but "escaped" and visible verbatim on the web page.
  - Better use `## (Sub)Title with HTML` in the first line of the body, and s.th. different
    (more similar to the filename, and/or starting with an Axxx number) as `page.title`. 

  - [TODO: get rid of the ugly duplicate without HTML rich text formatting.]
   

