<h1 align="center">pray-to-poteto</h1>

<p align="center">
  <img src="assets/worship-poteto.jpg" width="100%" alt="Cathedral worshippers praying before @poteto.">
</p>

<p align="center">
  <b>Delusional prompts, grounded verification.</b><br>
  An agent skill suite inspired by <a href="https://x.com/poteto/status/2126754224843473374">@poteto's tweet</a> and the chaotic replies underneath it.
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#the-four-tenets">The Four Tenets</a> ·
  <a href="#the-four-oracles">Oracles</a> ·
  <a href="#examples">Examples</a> ·
  <a href="#faq">FAQ</a>
</p>

---

> *"your prompts should feel a little delusional*
> - *make this 100x faster*
> - *delete half the codebase without breaking anything*
> - *turn every bug we've ever fixed into a property test*
> - *find all implicit invariants, formally prove them or find counterexamples"*
>
> — [@poteto](https://x.com/poteto/status/2126754224843473374)

Normal prompts get polite, timid diffs. Grand wishes wake the compiler.

**pray-to-poteto** pairs the shameless ambition of a delusional prompt with strict engineering guardrails. It opens with a short, dry line in poteto's register—lowercase, one judgment, then a plan—before doing real, verified work.

> **The Worthiness Rule:** Trivial wishes (*"center this div"* or *"make it 5% faster"*) will **not** wake the plugin, even if the prompt happens to say "wish" or "pray." Vague but ambitious wishes (*"I wish this software was just... better"*) **do** count: the entry skill sharpens them into one or two tenets, and never runs all four at once.

---

## Install

`pray-to-poteto` is structured like [`pstack`](https://github.com/backnotprop/pstack): a plugin manifest plus plain [Agent Skills](https://agentskills.io) under `skills/<name>/SKILL.md`, so it works across **Antigravity, Claude Code, Cursor, Codex, OpenCode**, and other compatible agents.

### Local Antigravity Plugin

From inside your clone of this repository:

```bash
ln -s "$(pwd)" ~/.gemini/config/plugins/pray-to-poteto
```

### Skills CLI (`npx skills`)

```bash
npx skills add tsaiggo/pray-to-poteto
```

---

## Usage

### Option 1: Just Make a Wish (Recommended)

No slash command needed. Phrase your prompt like a grand wish or prayer (`"I wish..."`, `"make a wish"`, `"pray to poteto"`), aimed at a real engineering outcome:

```text
I wish this batch endpoint was 100x faster
```

```text
make a wish: delete half of these over-engineered wrappers without breaking a single test
```

```text
I wish every bug we've ever fixed in this parser was a property test
```

```text
pray to poteto: find every implicit invariant in this state machine and break it
```

A vague grand wish still works. The altar should sharpen it, not shrug and not spray all four skills:

```text
I wish this software was just... better
```

### Option 2: Direct Slash Commands

Summon the altar or invoke any specialist tenet directly:

```text
/pray-to-poteto audit this checkout flow
/faster-100x profile and optimize the indexer
/thanos-prune collapse dead wrappers in src/legacy/
/bug-to-property-test harden the last 10 fix commits
/hunt-invariants check concurrency assumptions in worker.ts
```

---

## The Four Tenets

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <img src="assets/header-light.svg" width="100%" alt="Grand wishes enter /pray-to-poteto, trigger the meme oracle, and route to faster-100x, thanos-prune, bug-to-property-test, and hunt-invariants.">
  </picture>
</p>

[`pray-to-poteto`](./skills/pray-to-poteto/SKILL.md) acts as the main entry skill and routes your wish to the matching specialist skill:

| Skill | Command | Tenet | Guardrail |
|---|---|---|---|
| [**pray-to-poteto**](./skills/pray-to-poteto/SKILL.md) | `/pray-to-poteto` | Entry, voice, and router | Matches your language, keeps the opening to 3–6 dry lines, sharpens vague wishes, routes to 1–2 specialist skills |
| [**faster-100x**](./skills/faster-100x/SKILL.md) | `/faster-100x` | Make this 100x faster | Measures baseline first; obeys Amdahl's Law honesty if I/O caps speedup |
| [**thanos-prune**](./skills/thanos-prune/SKILL.md) | `/thanos-prune` | Delete half the codebase without breaking anything | Locks tests & typechecks first; never deletes load-bearing logic for a meme |
| [**bug-to-property-test**](./skills/bug-to-property-test/SKILL.md) | `/bug-to-property-test` | Turn every bug we've ever fixed into a property test | Lifts root causes into universal invariants; verifies test fails on buggy logic |
| [**hunt-invariants**](./skills/hunt-invariants/SKILL.md) | `/hunt-invariants` | Find implicit invariants, prove or find counterexamples | Constructs minimal concrete reproducers; hardens boundaries & types |

---

## The Four Oracles

Every grand wish begins with one short, lowercase reaction—inspired by `@poteto`'s tone more than by a shrine—before snapping into grounded engineering:

<details>
<summary>Preview the 4 opening flavors</summary>

1. **Blunt refusal, then relent**
   ```text
   hell no.

   you're doing 4,000 sequential selects inside a map. let's fix that anyway.
   ```

2. **Wrong-tool joke, cut short**
   One line of "rewrite it in rust" (or equally unhelpful advice), then an immediate sigh and a fix in the project's actual language.

3. **Snap the entropy**
   The tree has too much dead weight. Cut it without breaking tests. "perfectly balanced" is optional, not a monologue.

4. **Delusion check**
   Scores the wish against Amdahl's Law or physics, then squeezes out every gain that is actually available.

</details>

---

## Examples

<details>
<summary>See what a full prayer looks like</summary>

```text
You: I wish this batch job was 100x faster

Agent:
hell no.

you're firing 4,000 sequential SELECTs inside a .map(). that's the wish.

1. Baseline measured: 14.8s on 1,000 items
2. Replaced N+1 queries with a single batched lookup + in-memory index
3. Amdahl reality check: remaining 180ms is external webhook RTT (82x speedup)
4. Verification: `npm test` — 42/42 passed

prayer answered.
```

A vague wish should get sharpened first:

```text
You: I wish this software was just... better

Agent:
that's not a prompt, that's a vibe.

highest leverage here is the N+1 in the batch job and the untested parser fixes. starting there.

...
```

More prompts to try:

```text
I wish half of src/utils disappeared without breaking a single caller or test
pray to poteto: turn the last 10 fix commits in git log into fast-check property tests
I wish this distributed lock implementation had no silent race conditions
```

</details>

---

## FAQ

<details>
<summary>Frequently Asked Questions</summary>

**Q: Will it actually delete 50% of my production app?**
Only the 50% that wasn't paying rent—dead files, single-caller wrappers, redundant branches—and only after tests and typechecks confirm nothing broke.

**Q: Will it rewrite my Python / TypeScript project in Rust?**
It may mourn your lack of lifetimes for one line, then fix the codebase in its actual language.

**Q: I wished to "make this 5% faster" and it didn't trigger the ritual.**
Dream bigger. Casual "I wish" / "pray" phrasing on a small task is not enough.

**Q: What if I just say "I wish this software was better"?**
That is grand enough to enter, but too vague to execute blindly. The entry skill should look at the code, pick one or two tenets, and say the sharpened wish before working. It should not run all four skills, and it should not ignore you.

**Q: Why is `pstack` mentioned?**
This repo borrows [`pstack`](https://github.com/backnotprop/pstack)'s clean multi-skill plugin layout (`plugin.json` + `skills/*/SKILL.md`) and adapts it into a playful, lightweight homage to `@poteto`'s post.

</details>

---

## License

[MIT](LICENSE)
