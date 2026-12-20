# resume-keyword-check

A single HTML file that looks over resume text and reports a few simple things: word count, lines with numbers, action verbs, whether the usual sections are there, and which common keywords for a chosen field appear.

It is a plain checklist. It does not imitate any real applicant tracking system, and the score is only a rough guide to what to look at again.

## Use

Open `index.html` in a browser, pick a field, paste your resume text, press Check. There is no server, no build step and no network request: the text stays in the page.

## What it checks

- Length, with 300 to 850 words counted as comfortable
- Lines that contain figures such as percentages, dollar amounts or counts
- Distinct action verbs (built, reduced, migrated and so on)
- Presence of experience, skills and education sections, and a GitHub or LinkedIn address
- Keywords for five fields: software, machine learning, frontend, data and infrastructure, domain expert

The keyword lists are short and opinionated. Edit the `TRACKS` object near the bottom of `index.html` to fit your own field.

## Limits

Keyword matching is literal, so "Postgres" will not count as "postgresql". Add the spellings you use. Only list skills you really have.

## License

MIT
