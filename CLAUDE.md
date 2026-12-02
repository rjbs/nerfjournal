# NerfJournal

## Writing

Everything written for NerfJournal's site, NerfCore's doc comments
included, follows imprint's style guide, which every Semiotic Systems site
shares:

@../semiotic-imprint/STYLE.md

## NerfLearning

The learning curriculum in `doc/web/docs/learning/` is a sub-project called
**NerfLearning**.  The user may refer to it by that name.  It is one section
of NerfJournal's site.

The site is built by Zensical from `doc/web/mkdocs.yml`: `doc/web/build.sh`
builds it in Docker, and `doc/web/build.sh serve` previews it.  The theme,
the Markdown settings, the shared style rules, the build, and the deploy
come from imprint, in `../semiotic-imprint`, which every Semiotic Systems
site shares; its README says what a site may and may not set itself.  A
change to how the sites look or are built belongs there, not here.

The site's API reference is written from NerfCore's doc comments by DocC
and `bin/docc-reference`, which `doc/web/prepare` runs before every build.
Its pages are not committed.  A new public top-level declaration in NerfCore
must be added to the API reference section of the `nav`, or `prepare`
fails.

A comment on a public declaration in NerfCore is a `///` doc comment, and
names another declaration in the module as a DocC link, like
``` ``CivilDate`` ``` or ``` ``TodoEnding/day`` ```.  DocC's warnings are
errors in `prepare`, so a link that doesn't resolve fails the build.

When writing unit content:

- The reader knows Perl and Rust well. Compare Swift to Rust when it is more
  apt than a Perl comparison; use whichever language makes the concept clearest.
- When mentioning a Swift standard library type, protocol, or language feature
  for the first time, link to its official documentation on
  `developer.apple.com` if a stable URL exists.
