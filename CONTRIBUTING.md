# How we work

This is the way every KI TECH project runs. It is short on purpose. If a project needs something extra, its own README says so.

## The whole thing in one picture

```mermaid
flowchart LR
    A([Bug, idea or<br>client request]) --> B[Issue]
    B --> C[Board:<br>Ready]
    C --> D[Branch]
    D --> E[Pull request]
    E --> F{Checks green<br>+ one teammate<br>says yes}
    F -- yes --> G[main]
    F -- no --> D
    G --> H([Online])
```

## If you don't write code

You never need git. Three things cover it:

1. **Tell us something.** Open the project, press **Issues → New issue**, and pick a form: *Report a bug*, *Ask for a change*, *The client asked for something*, or *We need to decide*. Short answers and a screenshot are enough.
2. **See where things are.** Open the project's **board**. Each card is one piece of work, and its column says how far along it is.
3. **Answer questions.** If a card is waiting on you, you'll get an email from GitHub with a link. Reply in the comment box.

## If you write code

1. **Pick a card** from *Ready* on the board, put your name on it, and move it to *In progress*.
2. **Make a branch** from `main`. Name it after the issue: `fix/42-reserve-list-order` or `feat/57-paul-login`.
3. **Keep it small.** One issue, one pull request. Small ones get reviewed the same day.
4. **Open a pull request** and write `Closes #42` in it, so the card moves by itself. Add a screenshot or a short recording for anything you can see.
5. **Wait for green checks and one teammate's yes.** Then *Squash and merge* and delete the branch.
6. **Never push straight to `main`.** `main` is what's online, or about to be. GitHub won't stop you on our plan, so this one is on each of us.

## The board

| Column | Means |
|---|---|
| **Backlog** | New, or not started yet. Nobody is working on it. |
| **Ready** | Clear enough to start. Has a priority. |
| **In progress** | Someone's name is on it and they are working on it now. |
| **In review** | A pull request is open and waiting for a teammate. |
| **Done** | Merged. For bugs: checked on a real phone or the live site. |

One person should have no more than two cards *In progress*. Finish before you start.

## Labels

| Label | Use it when |
|---|---|
| `bug` | Something is broken or looks wrong. |
| `change` | A new feature, or a change to how something works. |
| `task` | Work that is neither: setup, clean-up, releases, accounts. |
| `decision` | We can't go on until the team answers a question. |
| `from-client` | The client asked for it, or we need something from them. |
| `P1 must` | Has to be done before launch. |
| `P2 should` | Important, but launch can happen without it. |
| `P3 nice` | Only if there is time. |
| `blocked` | Waiting on someone or something. Say who or what in a comment. |
| `needs-info` | Can't start: details are missing. |
| `area: …` | Which part of the project. Each project has its own short list. |

## Decisions

Product rules get decided in a `decision` issue, not in a chat that scrolls away.

1. Open *We need to decide* and write the question and the options.
2. Talk it through in the comments (or on a call, then write down what was said).
3. Whoever closes it writes the answer as the last comment, starting with **Decided:**.
4. The project's spec is updated in the same week. The spec is what we build from.

## Rules that don't bend

- **No secrets in git.** Keys, tokens and passwords live in `.env.local` on your machine and in the hosting settings. If one slips into a commit, tell the team at once and replace the key. Deleting the commit is not enough.
- **No real customer data in code, tests, screenshots or issues.** Use invented names.
- **Client details stay in private repositories.** Nothing about a client goes in a public one.
- **The spec changes with the code.** If a pull request changes a rule or a screen, it changes the spec too.
- **Say what you did, plainly.** A commit or pull request title is one ordinary sentence: "Reserve list now fills in sign-up order".
