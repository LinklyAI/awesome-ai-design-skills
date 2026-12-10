# Contribution Guidelines

Thanks for helping improve this list.

## Suggesting a skill

Please suggest new skills by opening an issue, not a pull request. Include a link to the skill folder (the directory that holds `SKILL.md`) and one sentence on what it makes or improves, plus a screenshot or a link to example output if you have one. We go through the issues, review the suggested skills and add the ones that fit.

We search skills.sh and ClawHub every week, so check `data/candidates.json` first to see whether a skill was already checked and why it was not listed. We review every suggestion by hand and can add a skill that our rules missed.

A skill fits this list when:

- Its main job is making or improving something people look at, such as UI, slides, diagrams, charts, images, logos, animation, video, 3D or design systems. Tool and library skills count when the output is the visual itself.
- It guides how the output looks rather than only operating an office app's documents through its API.
- It has real use. A GitHub skill needs at least 500 stars on its repository and 2,000 installs on skills.sh. A skill only on ClawHub needs at least 10,000 downloads.
- It is not a copy republished under another account. A repository can have at most 4 skills on the list.

Skills that work through a hosted service and need an account are listed, with a note on the entry.

## Fixing a listed skill

Pull requests that fix a description or other details of a listed skill are welcome.

The tables between `<!-- LIST:START -->` and `<!-- LIST:END -->` are built from [data/skills.json](data/skills.json), which holds every field for each entry. To fix an entry, edit `data/skills.json` instead of the tables. Text outside those markers can be edited directly.

Star and install counts refresh weekly. Stars belong to the repository, and install counts come from each registry without being added across registries. Entries inside a section are ordered by popularity, which the README explains. Write descriptions in English; we translate them into the other languages.
