# Play Counts V0 fields

Version 0, concept stage. These fields are a first draft, written to be tested against published programs during the 2027-2028 Fellowship year and changed in the open.

The form a practitioner sees stays short. The first five fields show by default. The rest open when someone needs them, so a small group can fill in a record in a few minutes and a researcher can still add depth.

When a source doesn't say something, the record says `not_reported_in_source`. A blank can be read as "none" or "open to all", and that guess is exactly how real barriers disappear from the data.

A machine-readable sketch of the same fields is in [`v0-fields.schema.json`](v0-fields.schema.json).

## Shown by default

### `record_id`
A unique id for the record, such as `playcounts-v0-example-001`.
**Why:** examples, test notes and audit results can point back to the same record across versions.

### `source`
The citation or link, and the kind of source: `published_study`, `program_evaluation`, `policy_or_framework`, `community_record` or `other`.
**Why:** a peer-reviewed trial, a national health policy and a group's own report are different kinds of evidence, and the record should say which one it is.

### `practice_name`
The name of the activity in its own language, with a language code, plus any other names it goes by.
**Why:** "Dança Circular" carries meaning that "group exercise" loses. Local names stay first, and translation is added, never swapped in.

### `modality`
One or more broad kinds of play: `movement_dance`, `visual_making_arts`, `music_sound`, `games_humor`, `nature_outdoor`, `social_gathering` or `other`. Choosing `other` opens `other_modality_detail`, where people describe the practice in their own words.
**Why:** a short list keeps records comparable, and the open option keeps practices that don't fit a Western category from being forced into one.

### `setting_and_access`
Where it happens (`clinical_or_research`, `community_space`, `public_outdoor`, `digital_or_hybrid`, `commercial_venue` or `other`), with two linked parts:
- `schedule`: days, times, session length and seasons.
- `access_and_barriers`: cost, permits or space rules, transit, caregiving, weather, safety.
**Why:** what a practice is and who can actually reach it are separate questions. Recording the barriers is how a funder sees that a free program still loses people to a permit rule or a heat wave.

## Opened when needed

### `wellbeing_and_connection`
The outcomes a source reports, whether a biomarker, a survey scale or a program's own observations, alongside what the practice means for people together: belonging, mutual care, joy, connection across generations. A free-text `connection_note` holds the source's own words.
**Why:** individual clinical measures are easy to count, so they tend to crowd out the shared meaning that brings people back each week. This field keeps both in view.

### `provenance`
Two parts: `originators`, the people or traditions a practice comes from, and `source_claim`, what the study or institution says about it.
**Why:** an institution describing a practice is different from the people who created it. Keeping them apart helps credit stay with its owners.

### `community_governance`
What a community has said about consent, sharing, commercial use and credit, following the CARE Principles (collective benefit, authority to control, responsibility, ethics). When nothing has been said, the value is `not_applicable_or_unspecified`.
**Why:** a data record can travel far from where it started. Saying plainly that terms are unspecified keeps the record from being read as permission.

### `fit_notes`
What fit the fields cleanly, and where the categories broke, missed something important or leaned toward clinical or Western framing.
**Why:** every place the fields break is evidence for the next draft. These notes are how the standard improves during the Fellowship year.
