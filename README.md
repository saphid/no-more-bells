# No More Bells

An agent skill for catching the creative choices that make unrelated GPT-6.3 Astra demos look and sound alike.

**Keep the whale if the brief calls for a whale.** Question why it’s made of stars, floating over a mirror ocean, accompanied by a rising bell arpeggio.

## Use it

```sh
npx skills add saphid/no-more-bells --skill no-more-bells
```

Or copy [the skill folder](skills/no-more-bells) into your agent’s skills directory. No skill support? Paste [SKILL.md](skills/no-more-bells/SKILL.md) into your conversation. This is a set of creative editing instructions, not an automatic media filter.

- **Before building:** “Use no-more-bells on this underwater exploration game. Give me three directions that differ in silhouette, camera and sound. Keep the deep-sea setting.”
- **Review only:** “Use no-more-bells to audit this recording. Give me timestamps and alternatives. Don’t edit anything.”
- **Make changes:** “Use no-more-bells to revise the opening and pickup sounds. Keep the controls, timing and accessibility cues intact. Show me what changed.”

## Help improve the list

[Suggest a pattern](https://github.com/saphid/no-more-bells/issues/new?template=pattern.md) · [Comment on reports](https://github.com/saphid/no-more-bells/issues) · [Edit the skill](https://github.com/saphid/no-more-bells/edit/main/skills/no-more-bells/SKILL.md)

One example is enough to start a discussion. For a recurring pattern, two unrelated builds are better. Link originals with timestamps, note what the prompt required if known, and suggest a replacement. Counterexamples and better wording are welcome. Fork and open a pull request for direct changes.

## Where this came from

The starting list came from sampling frames from 41 X uploads and examining spectra from 20 audio mixes, discovered through [Flowith’s Astra collection](https://github.com/flowith-ai/awesome-gpt-6.3-astra). The sample targeted suspected similarities, not prevalence. Uploads can include edits, reposts, prompted subjects and outside audio. These are review prompts, not a model detector.
