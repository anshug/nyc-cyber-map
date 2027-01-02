![NYC Cyber Map: security communities, conferences and companies in the New York City area, with an illustration of the Brooklyn Bridge and the Manhattan skyline. By Anshu Gupta, with the Tejas, G-CISO and Fixin Security logos.](assets/banner.jpg)

# NYC Cyber Map

[![License: CC BY 4.0](https://img.shields.io/badge/license-CC%20BY%204.0-blue)](LICENSE) [![GitHub stars](https://img.shields.io/github/stars/anshug/nyc-cyber-map)](https://github.com/anshug/nyc-cyber-map/stargazers)

**{{COUNT}} cybersecurity and privacy communities in the New York City area, with their officers, links and last known activity, plus {{CONFS}} local conferences, {{COMPANIES}} product companies and {{SERVICES}} service providers.** For anyone looking for a local chapter, a meetup, a speaking slot, a vendor or an employer.

**[Website](https://anshug.github.io/nyc-cyber-map/)** | [Communities, with search and filters](https://anshug.github.io/nyc-cyber-map/communities/) | [Conferences](https://anshug.github.io/nyc-cyber-map/conferences/) | [Companies](https://anshug.github.io/nyc-cyber-map/companies/) | [Service providers](https://anshug.github.io/nyc-cyber-map/service-providers/) | [Calendar file (.ics)](https://anshug.github.io/nyc-cyber-map/conferences-2027.ics) | [Add or correct an entry](#add-or-correct-an-entry)

If the list helps you, please star the repo. It helps other security people find it.

Curated by [Anshu Gupta](https://www.linkedin.com/in/fromanshu/), founder of [Tejas Cyber Network](https://www.tejascybernetwork.com).

Checked {{CHECKED}}.

## How status is decided

| Status | Meaning | Count |
|---|---|---|
| Active | A dated event in the last four months | {{ACTIVE}} |
| Quiet | The last dated event found was four to twelve months ago | {{QUIET}} |
| Unconfirmed | No dated event could be found in public, or the last one was one to two years ago | {{UNCONFIRMED}} |
| Dormant | No event found for two years or more | {{DORMANT}} |

Each last event links to its source, under **Details**. Status counts back from the checked date above and describes public evidence, not the quality of a community.

## Communities

Select **About** under a name for what the community does, when it meets and who can join, and **Details** for its last event and any notes. Officers are as listed by each community. **†** means the community's site gives no LinkedIn link, so the profile was matched by name and role from a web search. A name with no link means no confident match was found.

{{MD_COMMUNITIES}}

## Conferences in the New York City area

{{MD_CONFERENCES}}

HOPE and Summercon are the long-running hacker conferences here. BSides Connecticut, in Fairfield, usually runs in late September. SANS runs a [training week in Manhattan](https://www.sans.org/cyber-security-training-events/new-york-city-2027) on August 9-14, 2027.

For events elsewhere, see [Global Cybersecurity Conferences 2027](https://github.com/anshug/global-cybersecurity-conferences).

## Companies with headquarters in the New York City area

[Search and filter them on the website](https://anshug.github.io/nyc-cyber-map/companies/). Each source is the company's own site or an SEC filing. "Published address" means the page gives a local address but does not call it a headquarters. Companies known to have been acquired are left out. The list is not complete, so please [suggest one that is missing](https://github.com/anshug/nyc-cyber-map/issues/new/choose).

{{MD_COMPANIES}}

## Service providers with headquarters in the New York City area

Anshu Gupta, who curates this list, also runs Fixin Security. It is not included here.

{{MD_SERVICES}}

## Other city maps

[Bay Area Cyber Map](https://github.com/anshug/bay-area-cyber-map) | [Washington DC Cyber Map](https://github.com/anshug/washington-dc-cyber-map) | [Boston Cyber Map](https://github.com/anshug/boston-cyber-map)

## Use the data

- [communities.csv](communities.csv): one row per community
- [officers.csv](officers.csv): one row per officer, with the page the name came from
- [conferences.csv](conferences.csv): one row per conference
- [companies.csv](companies.csv) and [service-providers.csv](service-providers.csv): one row per company, with the headquarters source
- [service-provider-founders.csv](service-provider-founders.csv): one row per founder, with the page the name came from
- [conferences-2027.ics](https://anshug.github.io/nyc-cyber-map/conferences-2027.ics): import into Google Calendar, Outlook or Apple Calendar

## Add or correct an entry

[Open an issue](https://github.com/anshug/nyc-cyber-map/issues/new/choose) with the community or company name, the change and a public link that supports it. See [CONTRIBUTING.md](CONTRIBUTING.md) for what can be listed. For a pull request, edit the CSV files and run `python3 build.py`, which rebuilds this README, the web pages and the calendar file.

Listed as an officer and want your entry changed or removed? Open an issue and it will be updated.

## Things to know

- The New York City area means the New York-Newark-Jersey City metro area: the five boroughs, Long Island, Westchester and nearby New York counties, and northern and central New Jersey. Connecticut is not included.
- A last event can be a partner event, such as a joint conference. Its name or the notes say so.
- Boards change, often in January. Check the community's own page before you contact someone.
- Dates and venues change. Confirm on the official site before you travel.
- A listing is not an endorsement.
- Some past event dates come from [SecurityCalendar.com](https://securitycalendar.com/new-york-ny.html), and each one links to it.

## License

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You can use, share and adapt the list, including commercially, with attribution. For example: "NYC Cyber Map by [Anshu Gupta](https://www.linkedin.com/in/fromanshu/), licensed under CC BY 4.0", with a link to the license and a note if you changed it.

Copyright 2026 [Anshu Gupta](https://www.linkedin.com/in/fromanshu/). Provided as is, without warranty of any kind.
