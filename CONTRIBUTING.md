# Contributing to Songbounce Open Tools

A small reproducible example is often the most useful contribution. A label the checker misses or a tempo that disagrees with a template is a good place to start.

## Open an issue

Choose the [lyric checker](https://github.com/ai-song-generator/lyric-structure-tools/issues/new/choose) or the [prompt catalog](https://github.com/ai-song-generator/ai-music-prompt-templates/issues/new/choose). Include the version, input, expected result and actual result. Use a few original, invented lines. Remove account details, file paths and private lyrics. For security concerns, [report privately](https://github.com/ai-song-generator/.github/blob/main/SECURITY.md).

## Pick a task

Start with a [lyric task](https://github.com/ai-song-generator/lyric-structure-tools/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22) or a [catalog task](https://github.com/ai-song-generator/ai-music-prompt-templates/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22). Check the latest comments before starting. A short note on how you plan to test an idea helps others avoid duplicate work.

[@songbounce](https://github.com/songbounce) reviews issues and pull requests. A maintainer may request a smaller example, ask for a regression test or explain why a proposal would change existing behavior. Release notes describe changes that reach users. Account and payment questions go to [private support](https://songbounce.com/contact).

## Send a change

1. Fork the project and create a branch from its latest `main`. Use your own Git identity. Keep changes focused on one problem.
2. Add a small test or document how to check your change. Keep examples original and describe musical characteristics in your own words. Use only material you have permission to share under the project's license.
3. Run the checks below in the project directory. Review the rendered Markdown, including any link to a draft. Opening an example must leave generation up to the reader.
4. Explain what changed, why and how you tested it in the pull request. Automated checks run before merge. Follow our [code of conduct](https://github.com/ai-song-generator/.github/blob/main/CODE_OF_CONDUCT.md).

### Lyric Structure Tools

Run `python3 -m unittest discover -s tests -v` and `python3 lyric_check.py examples/sample_lyrics.txt --strict`. Keep the checker offline and usable with the Python standard library. For language-specific behavior, include an example and describe the limitation.

### AI Music Prompt Templates

Edit the source data and regenerate examples with `python3 catalog.py --write`. Run `python3 catalog.py` and the test suite described in the [catalog contribution guide](https://github.com/ai-song-generator/ai-music-prompt-templates/blob/main/CONTRIBUTING.md). Keep existing IDs stable. Check the tempo, arrangement and vocal setting together.
