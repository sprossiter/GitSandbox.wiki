# Welcome to the GitSandbox wiki!

I am **very** excited to be here because
* I am
* well, I just am

Puffy the Puffer image using Markdown image syntax `![Cat](wiki/images/puffball.jpg)` (note the need to 'know' the `wiki\` prefix for actual raw links to content). This shows as broken in Preview (WTF?) but works.

![Cat](wiki/images/puffball.jpg)

If you're excited now, have a look at [Page 2](Page2) or even [one-subdir-deep page](OneSubdirPage)!
Or *even* [two-subdir-deep page](TwoSubdirPage). (Notice I just give the have-to-be-unique page names as links and somehow it 'flattens' the directory structure internally. These pages are actually in `Pages\OneSubdirPage.md` and `Pages\Subdir\TwoSubdirPage.md`.)

What happens when we link to [a page with a duplicate name in different directories](DuplicateNamePage) (`DuplicateNamePage`)? Well, we get to one of them (the one in `Pages/DuplicateNamePage.md`) and, even more curiously, the Pages sidebar has two links but both go to this one (not the other one in `Pages\SubPages\DuplicateNamePage.md`)! That other one is still 'really' there (clone the Wiki repo to see!), but if we access [its source](wiki/Pages/SubPages/DuplicateNamePage.md) via `wiki/Pages/SubPages/DuplicateNamePage.md` we actually get the source of the other one! Double WTF.


We can use the 'real' links to access the *source* of the [one-subdir-deep page](wiki/Pages/OneSubdirPage.md) (via `wiki/Pages/OneSubdirPage.md`) and the [two-subdir-deep page](wiki/Pages/SubPages/TwoSubdirPage.md) (via `wiki/Pages/SubPages/TwoSubdirPage.md`).

How about looking at some [repo source](../blob/master/README.htm) via a `../blob/master/README.htm` link?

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

**NB**: Although we're generally using Markdown links, the behaviour is tied to the underlying [Gollum](https://github.com/gollum) behaviour (Gollum is what the GitHub wikis use), and [the documentation of its tags](https://github.com/gollum/gollum/wiki#tags) makes some sense of the above, even though the end result is a world of WTF.

Let's try a non-relative link to that cat image:

![Cat](/images/puffball.jpg)
