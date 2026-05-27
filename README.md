# Alto Grapher releases

Public DMG hosting for the [Alto Grapher](https://github.com/jf1991999/alto-graphsvg)
desktop app. Source code lives in the (private) `alto-graphsvg` repo;
this repo exists only because GitHub's 100 MB file-size limit on git
push means the 192 MB DMG can't live in the source repo, but GitHub
release assets aren't subject to that limit.

Sparkle auto-update feed: `https://beta.alto.guru/static/altographer/appcast.xml`.
The appcast points back to the release assets in *this* repo.

## Per-release process

Handled by `desktop/build_release.sh` in the source repo — see that file.
