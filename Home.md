# Welcome to the GitSandbox wiki!

I am **very** excited to be here because
* I am
* well, I just am

Puffy the Puffer image using Markdown image syntax `![Cat](wiki/images/puffball.jpg)` (note the need to 'know' the `wiki\` prefix for actual raw links to content). This shows as broken in Preview (WTF?) but works.

![Cat](wiki/images/puffball.jpg)

If you're excited now, have a look at [Page 2](Page2) or even [one-subdir-deep page](OneSubdirPage)!
Or *even* [two-subdir-deep page](TwoSubdirPage). (Notice I just give the have-to-be-unique page names as links and somehow it 'flattens' the directory structure internally. These pages are actually in `Pages\OneSubdirPage.md` and `Pages\Subdir\TwoSubdirPage.md`.)

We can use the 'real' links to access the *source* of the [one-subdir-deep page](wiki/Pages/OneSubdirPage.md), as we need to when using the `![Cat](wiki/images/puffball.jpg)` image link for the cat earlier (even though this shows as broken in Preview; WTF?), 
How about looking at some [repo source](../blob/master/README.htm)?

Use a MediaWiki format link `[[images/puffball.jpg|alt=Puffy]]` to access the Puffy JPEG (note now *without* the `wiki/` prefix to the relative URL!).
[[images/puffball.jpg|alt=Puffy]]

Use an `img` tag to access the Puffy JPEG directly: `<img src="wiki/images/puffball.jpg" width="40%" alt="missing" />`.

<img src="wiki/images/puffball.jpg" width="40%" alt="missing" />

Include definition list via raw embedded HTML `<dl>` tags.

<dl>
<dt>A</dt>
<dd>Summat</dd>
<dt>B</dt>
<dd>Summat else</dd>
</dl>
