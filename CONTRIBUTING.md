# Contribution Guidelines

Thanks for helping improve this list.

## Suggesting a skill

Open an issue or a pull request with a link to the skill folder (the directory that holds `SKILL.md`) and one sentence on what it makes or improves. Include a screenshot or a link to example output if you have one.

A weekly job searches skills.sh and ClawHub. Check `data/candidates.json` first to see if a skill was already checked and why it was not listed. A maintainer can still add a skill that the automatic rules missed.

A skill fits this list when:

- Its main job is making or improving something people look at, such as UI, slides, diagrams, charts, images, logos, animation, video, 3D or design systems. Tool and library skills count when the output is the visual itself.
- It guides how the output looks rather than only operating an office app's documents through its API.
- It has real use. A GitHub skill needs at least 500 stars on its repository and 2,000 installs on skills.sh. A skill only on ClawHub needs at least 10,000 downloads.
- It is not a copy republished under another account. A repository can have at most 4 skills on the list.

Skills that work through a hosted service and need an account are listed, with a note on the entry.

## Editing the list

The lists between `<!-- LIST:START -->` and `<!-- LIST:END -->` are generated from [data/skills.json](data/skills.json), which holds every field for each entry. To add or change a skill, edit `data/skills.json` or open an issue instead of editing the generated part. Text outside those markers can be edited directly.

Star and install counts refresh weekly. Stars belong to the repository, and install counts come from each registry without being added across registries. Entries inside a section are ordered by a score from installs, installs in the last week, stars and how recently the skill changed. Write descriptions in English. Translations are generated.
