# bitfocus.app

The public website for BitFocus: the update feed (`update.json`) and the help pages. The home server serves this
repository's `main` as https://bitfocus.app and fetches it every 15 minutes.

Download files and the apt and dnf repositories aren't in git; `make publish` in the BitFocus repo uploads them to
the server (`/downloads`, `/apt`, `/rpm`) and then changes `update.json` here and pushes it.

Everything in this repository is public.
