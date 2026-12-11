![MISP — Intelligence Sharing](themes/assets/misp-logo.svg)

# MISP Training Materials

**Learn MISP. Share intelligence. Build stronger communities.**

Open training materials for analysts, administrators, developers, and trainers.
Explore threat intelligence and OSINT, practise with MISP, or adapt the LaTeX
sources for your own workshops.

[Browse the slides](#slide-catalog) · [Try an exercise](#exercises-and-sample-data) · [Watch a recording](#training-videos) · [Build your own deck](#build-and-customize)

## Start here

For **MISP 3.0**, start with the [CIRCL training materials](https://circl.lu/doc/misp/training-materials/).
They include classroom slides, trainer notes and printable cheat sheets for the current interface.
The courses below also include versioned walkthroughs for MISP 2.5 installations.

| You want to… | Start with… |
| --- | --- |
| Learn the basics | [Short introduction](https://www.misp-project.org/misp-training/0-intro-shorter.pdf) and [Using the System on MISP 3.0](https://circl.lu/doc/misp/training-materials/#training-using-the-system) |
| Prepare a workshop | [Exercises](exercises/), [sample events](training-support/sample-events/README.md), and [trainer checklist](https://www.misp-project.org/misp-training/usage.pdf) |
| Read the complete training | [Download the combined PDF](https://www.misp-project.org/misp-training/misp-training.pdf) |
| Create or adapt slides | [MISP theme and template](themes/README.md) |

## Teach with MISP 3.0

| Topic | What to use with a 3.0 class |
| --- | --- |
| Introduction and sharing | The [short introduction](0-intro-shorter/README.md) and [information-sharing introduction](0-misp-introduction-to-information-sharing/README.md) teach why to share and how to define an audience. Pair them with CIRCL's [Synchronization and Sharing](https://circl.lu/doc/misp/training-materials/#training-synchronization-sharing) for the current screens. |
| Analyst workflow | Use [Using the System](https://circl.lu/doc/misp/training-materials/#training-using-the-system) for the rebuilt event page. Extend it with [Pivot Explorer](https://circl.lu/doc/misp/training-materials/#training-pivot-explorer), [Value Intelligence](https://circl.lu/doc/misp/training-materials/#training-value-intelligence) and [Analyst Profiles](https://circl.lu/doc/misp/training-materials/#training-analyst-profiles). The [usage course](1-misp-usage/README.md) identifies which screenshots and lab steps were verified on 2.5. |
| Administration | Use the [3.0 navigation guide](https://circl.lu/doc/misp/general-layout/#administration), the [administration course's version notes](2-misp-administration/README.md#teach-on-misp-30) and the [2.5 to 3.0 upgrade guide](https://circl.lu/doc/misp/upgrade-2-5-to-3-0/). |
| Data and standards | Use the [standards deck](4-misp-standard/README.md) for exchange formats and the [data model overview](a.11.a-misp-data-model-overview/README.md) for events, attributes and objects. CIRCL's [Data Model](https://circl.lu/doc/misp/training-materials/#training-data-model) covers the 3.0 entities and value-centric analysis. |
| Tags, galaxies and templates | Teach classification and reusable structures with CIRCL's [Taxonomy](https://circl.lu/doc/misp/taxonomy/), [Threat Actor Knowledge Base](https://circl.lu/doc/misp/training-materials/#training-threat-actor-knowledge-base) and [MISP Objects](https://circl.lu/doc/misp/misp-objects/) material. In 3.0 these resources are grouped under **Data models**. |
| Integrations and modules | Use [Integrating MISP](1.2-misp-integration/README.md) and the [module contribution exercise](a.14-ai-assisted-misp-modules/README.md) for integration contracts and mapping. Pair them with CIRCL's [API Advanced](https://circl.lu/doc/misp/training-materials/#training-api-advanced) and [Curation and Enrichment](https://circl.lu/doc/misp/training-materials/#training-curation-enrichment). |
| Dashboards | Use CIRCL's [Dashboards](https://circl.lu/doc/misp/training-materials/#training-dashboards) for the 3.0 layout and examples. The catalog's dashboard and widget development decks document their 2.5 reference instance. |
| Operational practice | Pair [MISP best practices](a.4-best-practices/README.md) with CIRCL's [Correlation](https://circl.lu/doc/misp/training-materials/#training-correlation) and [Retention and Data Archiving](https://circl.lu/doc/misp/training-materials/#training-retention-data-archiving). |

See the [MISP 3.0.0 release notes](https://github.com/MISP/MISP/releases/tag/v3.0.0) for changes to the interface, value storage, API and synchronization.

## Slide catalog

Choose a topic below. Each deck includes a PDF for reading and LaTeX sources
for adaptation. Folder prefixes are retained in the source links so you can
find the same material in your checkout.

### MISP fundamentals

| Topic | Slides | LaTeX source |
| --- | --- | --- |
| Sharing information with MISP — short introduction | [PDF](https://www.misp-project.org/misp-training/0-intro-shorter.pdf) | [Source, languages and editable diagrams](0-intro-shorter/README.md) |
| Introduction to cybersecurity information sharing | [PDF](https://www.misp-project.org/misp-training/0-misp-introduction-to-information-sharing.pdf) | [Source, Dutch edition and editable diagrams](0-misp-introduction-to-information-sharing/README.md) |
| Using MISP | [PDF](https://www.misp-project.org/misp-training/1-misp-usage.pdf) | [Source, lab and MISP 2.5 screenshots](1-misp-usage/README.md) |
| Administration | [PDF](https://www.misp-project.org/misp-training/2-misp-administration.pdf) | [Source, lab and MISP 2.5 screenshots](2-misp-administration/README.md) |
| The MISP standard | [PDF](https://www.misp-project.org/misp-training/4-misp-standard.pdf) | [Source](4-misp-standard/) |
| MISP best practices | [PDF](https://www.misp-project.org/misp-training/a.4-best-practices.pdf) | [Source](a.4-best-practices/) |

### Integration and enrichment

| Topic | Slides | LaTeX source |
| --- | --- | --- |
| Integrating MISP with other tools | [PDF](https://www.misp-project.org/misp-training/1.2-misp-integration.pdf) | [Source](1.2-misp-integration/) |
| mail2misp | [PDF](https://www.misp-project.org/misp-training/1.2.1-misp-integration-mail2misp.pdf) | [Source](1.2.1-misp-integration-mail2misp/) |
| Taxonomies and tagging (MISP 2.5) | [PDF](https://www.misp-project.org/misp-training/3-misp-taxonomy-tagging.pdf) | [Source](3-misp-taxonomy-tagging/) |
| MISP modules | [PDF](https://www.misp-project.org/misp-training/3.1-misp-modules.pdf) | [Source](3.1-misp-modules/) |
| MISP Galaxy (2.5) | [PDF](https://www.misp-project.org/misp-training/3.2-misp-galaxy.pdf) | [Source](3.2-misp-galaxy/) |
| Object templates (MISP 2.5) | [PDF](https://www.misp-project.org/misp-training/3.3-misp-object-template.pdf) | [Source](3.3-misp-object-template/) |
| Integrated dashboard (MISP 2.5) | [PDF](https://www.misp-project.org/misp-training/6.0-misp-dashboard.pdf) | [Source](6.0-misp-dashboard/) |
| PyMISP with MISP 2.5 | [PDF](https://www.misp-project.org/misp-training/a.2-pymisp.pdf) | [Source and workshop](a.2-pymisp/README.md) |
| Feeds | [PDF](https://www.misp-project.org/misp-training/a.3-misp-feed.pdf) | [Source](a.3-misp-feed/) |
| Decaying indicators | [PDF](https://www.misp-project.org/misp-training/a.5-decaying-indicators.pdf) | [Source](a.5-decaying-indicators/) |
| Decaying indicators — short version | [PDF](https://www.misp-project.org/misp-training/a.5-bis-decaying-indicators-light-version.pdf) | [Source](a.5-bis-decaying-indicators-light-version/) |
| MISP for digital forensics | [PDF](https://www.misp-project.org/misp-training/a.6-forensic.pdf) | [Source](a.6-forensic/) |

### Development and automation

| Topic | Slides | LaTeX source |
| --- | --- | --- |
| Contributing to MISP | [PDF](https://www.misp-project.org/misp-training/a.0-contributing.pdf) | [Source](a.0-contributing/) |
| Introduction to MISP development | [PDF](https://www.misp-project.org/misp-training/a.1-devintro.pdf) | [Source](a.1-devintro/) |
| REST API (MISP 2.5) | [PDF](https://www.misp-project.org/misp-training/a.7-rest-API.pdf) | [Source](a.7-rest-API/) |
| Core development — hands-on | [PDF](https://www.misp-project.org/misp-training/a.8-dev-hands-on.pdf) | [Source](a.8-dev-hands-on/) |
| Developing a restSearch export module | [PDF](https://www.misp-project.org/misp-training/a.9-restsearch-dev.pdf) | [Source](a.9-restsearch-dev/) |
| Galaxy 2.0 | [PDF](https://www.misp-project.org/misp-training/a.10-galaxy-2.0.pdf) | [Source](a.10-galaxy-2.0/) |
| The MISP data model | [PDF](https://www.misp-project.org/misp-training/a.11-misp-data-model.pdf) | [Source](a.11-misp-data-model/) |
| MISP data model — short overview | [PDF](complementary/other-slides/a.11.a-misp-data-model-overview.pdf) | [Source, TikZ diagrams and review](a.11.a-misp-data-model-overview/README.md) |
| MISP workflows | [PDF](https://www.misp-project.org/misp-training/a.12-misp-workflows.pdf) | [Source](a.12-misp-workflows/) |
| MISP workflows — short version | [PDF](https://www.misp-project.org/misp-training/a.12-misp-workflows-short.pdf) | [Source](a.12-misp-workflows-short/) |
| MISP and STIX | [PDF](https://www.misp-project.org/misp-training/a.13-misp-stix.pdf) | [Source](a.13-misp-stix/) |
| Contributing modules with an AI agent | [PDF](https://www.misp-project.org/misp-training/a.14-ai-assisted-misp-modules.pdf) | [Source](a.14-ai-assisted-misp-modules/) |
| Building dashboard widgets (MISP 2.5) | [PDF](https://www.misp-project.org/misp-training/a.a-widget-dev.pdf) | [Source](a.a-widget-dev/) |
| Command-line tools | [PDF](https://www.misp-project.org/misp-training/a.b-cli.pdf) | [Source](a.b-cli/) |
| Deployment | [PDF](https://www.misp-project.org/misp-training/a.c-deployment.pdf) | [Source](a.c-deployment/) |
| Automation | [PDF](https://www.misp-project.org/misp-training/b.6-automation.pdf) | [Source](b.6-automation/) |

### Threat intelligence practice

| Topic | Slides | LaTeX source |
| --- | --- | --- |
| Best practices in threat intelligence | [PDF](https://www.misp-project.org/misp-training/b.1-best-practices-in-threat-intelligence.pdf) | [Source](b.1-best-practices-in-threat-intelligence/) |
| Turning data into actionable intelligence | [PDF](https://www.misp-project.org/misp-training/b.2-turning-data-into-actionable-intelligence.pdf) | [Source](b.2-turning-data-into-actionable-intelligence/) |
| Turning data into actionable intelligence — training | [PDF](https://www.misp-project.org/misp-training/b.5-turning-data-into-actionable-intelligence-training.pdf) | [Source](b.5-turning-data-into-actionable-intelligence-training/) |

### Quick references

| Resource | Read | Source |
| --- | --- | --- |
| Complete training collection | [PDF](https://www.misp-project.org/misp-training/misp-training.pdf) | [Build script](build.sh) |
| Training cheat sheet | [PDF](https://www.misp-project.org/misp-training/cheatsheet.pdf) | [LaTeX](cheatsheets/) |
| Trainer feature checklist | [PDF](https://www.misp-project.org/misp-training/usage.pdf) | [LaTeX](training-support/checklist/) |
| Data model overview | [PDF](complementary/other-slides/a.11.a-misp-data-model-overview.pdf) | [LaTeX and TikZ](a.11.a-misp-data-model-overview/README.md) |
| MISP Ten Pillars | [PDF](<complementary/other-slides/MISP 10 Pillars.pdf>) | — |

More presentations are available in [events](events/), [MUG](MUG/), and
[complementary materials](complementary/).

## Archived training

The [training archive](archive/README.md) preserves retired courses and supporting
materials for historical reference. They are **outside the standard training**,
excluded from the default build and combined PDF, and may describe obsolete
interfaces or integrations. Start with the archived [Viper integration course](archive/slide-decks/1.1-misp-viper-integration/README.md).

## Exercises and sample data

Bring the training into a MISP instance with practical scenarios and example
events. [Pre-built training VMs](https://vm.misp-project.org/) are available for
workshops.

| Material | What you can practise |
| --- | --- |
| [Exercise collection](exercises/) | Investigations, information sharing, and analysis |
| [Human-operated ransomware exercise](exercises/hor-pivot-exercice/readme.md) | Pivoting between events and assessing attribution |
| [Movie exercise](exercises/movie-exercise/) · [PDF](https://www.misp-project.org/misp-training/x.13-exercise-movie.pdf) | Exploring relationships through a fictional scenario |
| [Sample events](training-support/sample-events/README.md) | Graphs, timelines, YARA tracking, and indicator decay |
| [Common Exercise Format](exercises/common-exercise-format-cexf/README.md) | Structuring reusable exercises, injects, and scoring |

## Documentation

- [MISP Book](https://github.com/MISP/misp-book/) - [PDF](https://www.circl.lu/doc/misp/book.pdf) [ePub](https://www.circl.lu/doc/misp/book.epub) [Kindle mobi](https://www.circl.lu/doc/misp/book.mobi) [HTML](https://www.circl.lu/doc/misp/)
- [Best Practices in Threat Intelligence](https://github.com/MISP/best-practices-in-threat-intelligence) [PDF](https://www.misp-project.org/best-practices-in-threat-intelligence.pdf) [HTML](https://www.misp-project.org/best-practices-in-threat-intelligence.html)
- [MISP Galaxy (HTML)](https://www.misp-project.org/galaxy.html) - [PDF](https://www.misp-project.org/galaxy.pdf)
- [MISP Galaxy dedicated website](https://www.misp-galaxy.org/)
- [MISP Taxonomies (HTML)](https://www.misp-project.org/taxonomies.html) - [PDF](https://www.misp-project.org/taxonomies.pdf)
- [MISP Objects template (HTML)](https://www.misp-project.org/objects.html) - [PDF](https://www.misp-project.org/objects.pdf)
- [Guidelines to setting up an information sharing community such as an ISAC or ISAO](https://github.com/MISP/misp-compliance/blob/master/setting-up-ISACs/guidelines_to_set-up_an_ISAC.md) - [PDF](https://www.x-isac.org/assets/images/guidelines_to_set-up_an_ISAC.pdf)
- [Official MISP Install Guides](https://misp.github.io/MISP/)

## Training videos

Recorded sessions pair the slides with demonstrations in a live MISP instance.
Dates identify the recordings; older sessions may show earlier interfaces.

- [MISP Workflow](https://www.youtube.com/watch?v=OyLE2g4zii0) - 16th December 2022
- [MISP Best Practices for encoding threat intelligence (3 hours - online)](https://www.youtube.com/watch?v=JIeiwzY7Fvs) - 15th December 2022
- [MISP Training Administration and Deployment of MISP software](https://youtu.be/sIHTRIwF-Mk) - 14th September 2022
- [MISP Training Threat Intelligence Introduction for Analysts and Security Professional](https://youtu.be/sb36MMRTtLM) - 13th September 2022
- [Fundamentals MISP given FIRSTdotOrg 2021 Virtual Symposium African and Arab regions](https://www.youtube.com/watch?v=00jq7Gbqdz8) - 18th December 2021
- [MISP General Usage Training - Part 1 of 2](https://www.youtube.com/watch?v=-NuODyh1YJE)
- [MISP General Usage Training - Part 2 of 2](https://www.youtube.com/watch?v=LlKnh5b0bgw)
- [MISP Training Usage - Training given the 2nd March 2021 - 2h50 min](https://cra.circl.lu/videos/MISP-Usage-Training-20210302.mp4)
- [MISP Training Administration and Building Communities- Training given the 3rd March 2021 - 2h56min](https://cra.circl.lu/videos/MISP-Administration-and-Building-Communities-20210303.mp4)
- [MISP Training Module 1 - An Introduction to Cybersecurity Information Sharing](https://www.youtube.com/watch?v=aM7czPsQyaI)
- [MISP Training Module 2 - General usage of MISP](https://www.youtube.com/watch?v=Jqp8CVHtNVk)
- [MISP covid-19 sharing community - introduction](https://peertube.opencloud.lu/videos/watch/4f7acd4c-a909-4315-87aa-38ba95cceaf2)

### Passive DNS and MISP

- [Farsight Passive DNS and MISP - Part I](https://vimeo.com/561877178/ac09629591)
- [Farsight Passive DNS and MISP - Part II](https://vimeo.com/561903295/8af1d6692b)
- [Farsight Passive DNS and MISP - Part III](https://vimeo.com/561908216/764a2e19e4)

### Short demonstrations

Short recordings for demonstrations and self-paced practice:

- [MISP Event graph demo](https://www.youtube.com/watch?v=NYvKLwoBYwc&t=8s)
- [MISP Tutorial - Enabling Feeds](https://www.youtube.com/watch?v=k3l-CtOgQro)

## Build and customize

All Beamer decks use the **MISP 2.0 visual identity**, with a shared logo,
palette, and reusable template. Start with the [theme guide](themes/README.md)
to build a single deck, add a partner logo, or create a presentation.

For the complete publication workflow, run from the repository root:

```sh
bash build.sh
```

The script writes individual PDFs and notes handouts under `output/` and creates
`misp-training.pdf`. It also regenerates tracked publication files.
See the [build validation report](themes/validation.md) for verified coverage
and known errors in historical material.

### Prerequisites

Use a recent TeX Live installation with Beamer, TikZ, Fira Sans, and Fira Mono.
The [theme guide](themes/README.md#repository-wide-builds) lists the additional
TeX packages, font maps, and `minted` requirements used by the full collection.
The publication script also uses `pdfunite` and `exiftool`.

Put `themes/` first in `TEXINPUTS` when compiling manually; `build.sh` does this
automatically. To select XeLaTeX in TeXShop, place an engine hint in the
source header:

```tex
% !TEX TS-program = xelatex
% !TEX encoding = UTF-8 Unicode
```

The [FiraMath font releases](https://github.com/firamath/firamath/releases) are
also available for decks that use them.

## Contribute

Improvements to explanations, examples, translations, and workshop materials
are welcome. Edit the relevant LaTeX sources, build the affected deck, and open
a pull request describing the change. See the [contributing slides](a.0-contributing/)
for more about working with the MISP community.

## License, attribution, and funding

Training materials are dual-licensed under **GNU Affero General Public License
3.0 or later** and **Creative Commons Attribution-ShareAlike 4.0 International**.
Choose the license that fits your use case and retain attribution when reusing
the materials. Theme code and visual assets also carry their own notices; see
[the theme guide](themes/README.md#assets-and-attribution).

The training materials are supported and co-financed by
[CIRCL — Computer Incident Response Center Luxembourg](https://www.circl.lu/)
and by the **Connecting Europe Facility (CEF)** under CEF-TC-2016-3 — Cyber
Security, through *Improving MISP as building blocks for next-generation
information sharing*.

![Connecting Europe Facility funding](https://www.misp-project.org/assets/images/en_cef.png)
![CIRCL](https://www.circl.lu/assets/images/logo.png)

### Contributors

In alphabetical order:

- [Steve Clement](https://github.com/SteveClement)
- [Alexandre Dulaunoy](https://github.com/adulau)
- [Andras Iklody](https://github.com/iglocska)
- [Sami Mokaddem](https://github.com/mokaddem)
- [Sascha Rommelfangen](https://github.com/rommelfs)
- [Christian Studer](https://github.com/chrisr3d)
- [Raphaël Vinot](https://github.com/rafiot)
- [Gerard Wagener](https://github.com/haegardev)
