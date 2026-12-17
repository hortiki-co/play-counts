# Play Counts

**What gets counted gets funded.** Play Counts is an open way to count play for mental health, so the programs that bring people together to move, make art and play can show what they do in words that funders, health agencies and AI systems can read.

> **Status: version 0, concept stage.** This repository is the starting point for the work I plan to do during the 2027-2028 Mozilla Foundation Fellowship (June 2027 to May 2028). It shows the method: draft fields, two worked examples, a walkthrough and the AI audit I plan to run. Everything here comes from published research and public policy, and it holds no personal or community data.

## Why this exists

Play helps people. A WHO review of more than 3,000 studies found that the arts can help prevent illness and support treatment, and in 2025 WHO called on countries to bring culture, arts and sport into mental health policy. In one study, 45 minutes of art making lowered the stress hormone cortisol in about 75% of adults.

Yet each program reports its results in its own words and measures. When the National Academy for Social Prescribing looked at how outcomes are measured, it found there was no standard way to collect them yet, and that 60 of the 99 outcomes in use were not routinely measured. So the evidence stays scattered across one-off studies, and it never adds up to the case it could make.

That gap matters more as free gathering places disappear, and the companies building their replacements start deciding what play looks like and who profits from it. A shared, open way to report this work lets community groups claim credit and funding for their own practices, on their own terms, so funding stops favoring only the programs with the most resources.

## What's in this repository

| Folder | What you'll find |
| --- | --- |
| [`schema/`](schema/) | The draft fields, each with a short note on why it exists, plus a machine-readable JSON Schema sketch. |
| [`examples/`](examples/) | A before-and-after walkthrough for a small park group, and two worked records from public sources: an art-making study and Brazil's public health recognition of circle dance. |
| [`audit/`](audit/) | The protocol for testing how AI systems describe play, wellbeing and community practices across languages and regions. |
| [`SOURCES.md`](SOURCES.md) | Every source used here. |

## How it works

A practitioner sees a short form with a few plain choices: what the activity is called in its own language, what kind of play it is, where and when it happens, and what gets in the way of people joining. Richer fields open only when they're needed, such as how a practice connects people, who created it, and what its community has said about how it may be shared.

The walkthrough in [`examples/walkthrough-park-group.md`](examples/walkthrough-park-group.md) shows the payoff. A group's plain-language notes about its Saturday sessions become a clean data record and a few sentences of grant-report wording, without collecting anything about the people who come.

## How communities stay in charge

Play Counts follows the CARE Principles for Indigenous Data Governance: collective benefit, authority to control, responsibility and ethics. The fields keep three things separate: what a study or institution says about a practice, who created it, and what its community has decided about sharing. When a source is silent on any of these, the record says `not_reported_in_source` instead of guessing.

The structure also borrows from work that came before it. [Open Referral's Human Services Data Specification](https://github.com/openreferral/specification) separates what a service is from when, where and how people can reach it. [Local Contexts](https://localcontexts.org) shows how to make community authority visible in a data record. Play Counts applies those lessons to play.

## What happens next

During the Fellowship year, I plan to map how funders count this work today, test the fields against about 50 published program evaluations, publish what fit and what broke, open the draft for public comment, run the AI audit twice, and release version 1.0 with a charter for how changes get decided. Public comment opens during that year, and this repository is where it will happen.

## About

Play Counts is a project of [Propagating Play](https://propagatingplay.com), a science-of-play show from Hortiki Studios premiering June 11, 2027, the UN International Day of Play. It is built by Victoria LeBeaux, PhD.

## License

The text, fields, examples and audit protocol are shared under [CC BY 4.0](LICENSE). You're welcome to use and adapt them with credit.
