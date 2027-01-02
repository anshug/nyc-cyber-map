# Contributing to the NYC Cyber Map

Additions and corrections are welcome. The easiest way is to [open an issue](https://github.com/anshug/nyc-cyber-map/issues/new/choose) and fill in the short form.

## What can be listed

- **Communities:** cybersecurity or privacy groups that meet in the New York City area.
- **Conferences:** cybersecurity events held in the New York City area.
- **Product companies and service providers:** cybersecurity companies whose own website or SEC filings show a headquarters in the New York City area. Companies known to have been acquired are left out.

The New York City area means the New York-Newark-Jersey City metro area: the five boroughs, Long Island, Westchester and nearby New York counties, and northern and central New Jersey. Connecticut is not included.

Every entry needs a public link that supports it.

## Pull requests

1. Edit the CSV files, not the README or the web pages. Those are generated.
2. Run `python3 build.py`. It needs Python 3.12 or newer and rebuilds the README, the web pages, the calendar file and the sitemap.
3. Commit the CSV changes and the rebuilt files together.

Officer names and LinkedIn links must come from the community's own site or the person's public profile. Officers can ask for their entry to be changed or removed at any time.

By contributing, you agree that your contribution is licensed under [CC BY 4.0](LICENSE).
