# Whiplash

An agent skill for the moment a second attempt starts to look like the first. Give the agent one precise adjustment, credit what it got right, and check whether the next take actually improves the result.

![Fletcher saying “Not quite my tempo” in Whiplash](assets/not-quite-my-tempo.gif)

![Andrew pushing to keep up at the drum kit as Fletcher counts faster](assets/andrew-double-time.gif)

*Whiplash* (2014). [Not quite my tempo on Tenor](https://tenor.com/view/whiplash-not-my-tempo-jk-simmons-gif-9593874262333532084) · [Double-time swing scene on Clip.Cafe](https://clip.cafe/whiplash-2014/double-time-swing/).

## Install

To make Whiplash available across projects, copy the [skill file](skills/whiplash/SKILL.md) into your personal skills directory.

```sh
git clone https://github.com/jassMarok/whiplash-skill.git
mkdir -p ~/.agents/skills/whiplash
cp -i whiplash-skill/skills/whiplash/SKILL.md ~/.agents/skills/whiplash/
```

## Try it

```text
$whiplash The form still submits twice on a fast double-click. Take another pass.
```

For example, an agent coaching a teammate might say

> The single click saves once. Keep that. Now hold the first request open and double-click. How many requests leave the browser?

When the agent owns the task, it runs that check itself. Each take preserves what worked and tests one adjustment against the same finish line. If the miss repeats, the agent isolates the cause. Once the full task passes, rehearsal is over.
