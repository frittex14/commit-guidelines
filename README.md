# commit-guidelines

An opinionated AI skill for generating commit messages. Conventional Commits
format. Why over what. Cuts noise while preserving intent and reasoning.

## Rules

- Subject line states area of effect. Short and simple.
- Body used only for non-obvious changes. Never restates the diff.
- Cuts noise. Only states required information. No filler words.
- Technically precise. No vague descriptions.
- States reasoning behind message choices.

## Origin

This project was originally inspired by [caveman-commit][1], however, it
produced inaccurate results and rarely actually matched the spec. Through a long
process of trial and error, this project manages to almost always generate a
message that is true to the spec, rarely needing re-prompting.

[1]: https://github.com/JuliusBrussee/caveman/tree/main/skills/caveman-commit

## License

See [LICENSE](./LICENSE)
