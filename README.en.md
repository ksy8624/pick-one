# pick-one: pick one for me

[한국어](README.md) | English

An AI skill for when you can't decide: what to eat, whether to buy it, where to go this weekend. It narrows things down with short, direct questions, ranks up to four options, and you pick one. It was made for Claude and can also be used in ChatGPT and Gemini.

The repository has two versions with the same rules:

| Skill | Language |
|---|---|
| [`pick-one-en`](skills/pick-one-en/SKILL.md) | English |
| [`pick-one`](skills/pick-one/SKILL.md) | Korean |

## How it works

An example, not a real recommendation:

```
You      /pick-one-en late-night food
Claude   Fried chicken or ramen: which would you order right now?   → Ramen
         Is more than $20 OK for the food?                          → Keep it under $20
         Spicy or not spicy?                                        → Spicy

         1st  Spicy miso ramen
         2nd  Kimchi stew
         3rd  Beef pho with chili
         4th  Hot and sour soup

         Which one do you want?                                     → 1st
```

- **Food:** asks about allergies and foods you can't eat, and looks for places if you want delivery or to eat out.
- **Shopping:** checks prices, and recommends "wait" or "don't buy" when that's the better choice.
- **Activities and trips:** works from your dates, your company and your budget.
- **Nothing fits?** Start over from the type or the conditions.
- **After you pick:** shows your choices step by step in a table, gives you links to tap right away, such as a map, a delivery app or the official page, and stops there.

## Install in Claude Code

Enter these two commands one after the other. They install both versions.

```
/plugin marketplace add ksy8624/pick-one
```

```
/plugin install pick-one@pick-one
```

To use it without the plugin, copy the `skills/pick-one-en` folder into `~/.claude/skills/`.

## Use it

```
/pick-one-en what should I have for dinner
/pick-one-en should I buy wireless earbuds
/pick-one-en where should I go this weekend
```

If you installed the plugin, it may appear as `/pick-one:pick-one-en`. Just saying "I can't decide what to eat" may also start it.

## Use it in ChatGPT and Gemini

The skill is plain-text instructions, so other AI apps can use it too. All you need is [SKILL.md](skills/pick-one-en/SKILL.md). These steps come from the guides linked below, checked on December 25, 2026. We haven't run the skill in these apps ourselves.

| Where | How |
|---|---|
| Gemini app (personal accounts, 18+, free plan included) | On the web: Customize > Skills > Create > Upload, then choose `SKILL.md` |
| ChatGPT Business, Enterprise, Edu | Plugins > Plugin Directory > Skills > Add > Upload from your computer |
| ChatGPT Free, Plus and others | Create a project, add `SKILL.md` to its files, and set the instructions to "Follow SKILL.md" |

Then say something like "Use the pick-one-en skill to choose my dinner."

- Questions may appear as numbered text instead of buttons.
- Finding places and prices needs web search.

Guides: [OpenAI on skills](https://help.openai.com/en/articles/20001066-skills-in-chatgpt), [Google on skills](https://support.google.com/gemini/answer/17094296), [ChatGPT projects method (third-party)](https://creatorskills.co/blog/how-to-install-chatgpt-skills)

## Good to know

- Finding places and prices needs a web or places search tool. Check delivery and current prices yourself before you order. Expected prices don't include delivery or shipping fees.
- It doesn't order, pay or book for you.
- It doesn't make medical, investment or legal decisions for you.
- If you have an allergy, always check the ingredients with the restaurant.

## License

[MIT](LICENSE)
