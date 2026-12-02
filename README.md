# Context Fit

**English** · [简体中文](README.zh-CN.md)

“Run B improved” makes sense to the people who attended your lab meeting. A poster reader needs to know what changed and compared with what. A labmate repeating the experiment needs the configuration name. Context Fit is a Codex skill for turning the same source material into writing that each reader can use, while keeping the facts and their limits intact.

[Quick start](#quick-start) · [Worked example](#one-experiment-four-destinations) · [More scenarios](#more-scenarios) · [Prompt guide](#writing-a-prompt) · [Troubleshooting](#troubleshooting) · [Research notes](references/methods.md)

## Quick start

### 1. Install the skill

In a Codex chat with the built-in skill installer, send this request:

```text
Use $skill-installer to install https://github.com/WHY1023/context-fit.
The skill is at the repository root (path .). Use context-fit as the installation name.
```

On macOS or Linux, you can also run the bundled installer from a terminal with Python 3. Choose either installation method. The command resolves the skills directory from your Codex settings, including a custom `CODEX_HOME`.

```sh
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo WHY1023/context-fit --path . --name context-fit
```

### 2. Try a first request

After installation, open a new Codex chat and paste the whole example. The numbers are illustrative.

```text
Use $context-fit to write one standalone caption for a graduate research poster.
Our methods section calls flow_wx the “dual-source model.” It uses ridership history
and weather. flow_only uses ridership history alone. On the same validation set,
with one random seed, mean absolute error was 12.4 and 13.1 passenger trips,
respectively. Visitors will see the caption without the methods section.
```

One suitable caption:

> On the same validation set, the dual-source model using ridership history and weather had a mean absolute error of 12.4 passenger trips, compared with 13.1 using ridership history alone (one random seed).

The reader can identify both inputs and the comparison from the caption. The single-seed qualification stays with the result. To try a different destination, ask for a two-line reproduction note using both configuration names.

## One experiment, four destinations

Suppose your lab can afford one more round of experiments. Your advisor is deciding between repeating the comparison above with a new random seed and testing a longer forecast horizon. Here is how the same evidence can serve four readers.

| Destination | Ready-to-use wording |
| --- | --- |
| Lab meeting slide title | Adding weather reduced average ridership error by 0.7 passenger trips in this validation run |
| Email asking an advisor for a decision | With the same seed, adding weather reduced validation error from 13.1 to 12.4 passenger trips. I’d use our remaining round to repeat the comparison with a new seed. Would you prioritize that check or test a longer forecast horizon? |
| Ablation paragraph in a paper | On the same validation set and with the same random seed, removing weather from the dual-source model increased mean absolute error from 12.4 to 13.1 passenger trips. |
| Handoff to the student reproducing the result | Use `flow_wx` for the dual-source model and `flow_only` for the history-only model. Reuse the validation split and random seed from the original run. The corresponding mean absolute errors were 12.4 and 13.1 passenger trips. |

The slide leads with the observed difference. The email leaves the decision with the advisor. The paper uses the name readers learned in the methods section. The handoff preserves the identifiers someone can search for.

## More scenarios

| Situation and source material | What the reader sees |
| --- | --- |
| **Cross-disciplinary reading group.** The paper uses a participant-level split. Every record from a participant belongs to one partition. A visitor asks what that evaluates. | “We want to know how well the method works for a new participant. We keep each person’s records together, so nobody in the test set appeared in training.” |
| **Teaching assistant announcement.** Assignment 2 is due on the course platform by Friday at 18:00. Students who plan to present also need a one-page figure. | “Please submit Assignment 2 on the course platform by 18:00 on Friday. If you plan to present in class, please also prepare a one-page figure.” |
| **Lab onboarding and lookup.** The manual says to register a sample on the booking page and use its assigned ID when submitting it. | For a first submission: “Register your sample on the booking page, then use the assigned ID when you submit it.” For a returning labmate asking when IDs are assigned: “You get the sample ID after registration.” |
| **Reviewing an existing poster.** A draft caption says “Group 2 did better.” The experiment and values are those in the quick start. | “Group 2” requires the missing methods section, and “better” leaves the metric unclear. Replace the caption with the comparison in the quick start. In a table headed “Mean absolute error (passenger trips),” a row label such as “History + weather” is enough. |

## Writing a prompt

Give the skill the source and the place where the answer will appear. Add the reader’s question when it changes what to include. A paragraph beside a figure, the advisor’s previous email, or the existing name of a method often supplies enough context.

```text
Use $context-fit to turn [source material] into [destination and format].
The reader already knows [relevant background] and needs to [understand or do what].
Preserve [specific names, conditions, or identifiers]. Write in [language].
Source: [paste the material or point to files in the workspace]
```

For several versions, name each destination and provide the original source once. For a review, include the draft *and* its location. For a direct edit, specify the file or passage to change. You can give instructions in one language and request the deliverable in another.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| Codex cannot find `$context-fit` | Open a fresh chat after installation and check the spelling. The installed folder should be named `context-fit` and contain `SKILL.md` directly inside it. |
| The installer reports that the destination already exists | Check the existing skill in a new chat. The installer leaves that copy in place. |
| A draft repeats internal run names or guesses what they mean | Supply the methods paragraph or the configuration mapping. If the mapping is unknown, ask for the sentences that can be written from the confirmed facts. |
| Different audiences receive nearly identical summaries | Say what each reader must do next. “Choose the next experiment” and “repeat this run” give the skill different reasons to select details. |

## Further reading

- [Skill instructions](SKILL.md) explain how the skill selects evidence, resolves names, and reviews a draft in place.
- [Research and project notes](references/methods.md) connect those choices to QMSum, sentence decontextualization, audience studies, elaborative simplification, and the Diátaxis documentation framework.
