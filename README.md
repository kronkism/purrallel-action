# Purrallel on GitHub Actions

- **What it does:** it runs a slow Playwright suite in sealed copies of your app side by side, on the machine you already pay for, and between runs it keeps what it learned, such as how long each test takes, in your own repository's cache.
- **What it costs:** nothing, except for `purrallel after` and `purrallel prove`, which name the merge that broke a test or a proof on `main`: on a private repository they, and the history below, need [a key](https://buy.polar.sh/polar_cl_Z9xPly9TV70hYzLe0zV08SmmAZCvGzOLBRfuM0rWQmQ), at $29 a month or $290 a year, with the first 14 days free.
- **What it sends:** nothing to anybody but GitHub, except that on a private repository, a command with your key sends it and the repository's name to Polar, which sells the keys, once a week.
- **What it saves:** 70 of [Uptime Kuma](https://github.com/louislam/uptime-kuma)'s 72 tests took 5.2 to 6.9 minutes as they are and 3.4 to 4.5 in copies, 30 to 35% less on each of five 2-core machines of GitHub, in first runs, which know nothing yet.

```yaml
- uses: kronkism/purrallel-action@v1
  with:
    run: playwright test
```

Put this where your workflow runs `npx playwright test` now. Behind `run:` stands what you would write behind `npx purrallel`, with all its options. It needs Linux, such as `ubuntu-latest`. What Purrallel does and which options it has is on [its own page](https://www.npmjs.com/package/purrallel).

## What it adds to npx

A memory. Each of GitHub's machines starts empty, so with `npx purrallel` every run is a first run: it does not know how long each test takes, and has to find out while it runs. This action keeps what a run learned, and the next one begins with it. `purrallel after` and `purrallel prove` also find their last good commit there, and Lean finds the proofs that it has checked already.

It is kept in your own repository's cache and goes nowhere else. A run adds a few kB. When Lean has checked something new, its `.lake` folder is added as well: 101 MB for Batteries, a library of 210 files. GitHub removes what nobody used for 7 days, and the longest unused first when a repository has more than 10 GB. A step that says `run:` cannot use that cache, because GitHub opens it only to actions.

## The comment on a pull request

When `purrallel after` or `purrallel prove` names the merge that broke something, this action lets them say so on its pull request, in one comment. For that, the job needs these lines. Without them the run ends the same, and the log says what is missing.

```yaml
permissions:
  contents: read
  pull-requests: write
```

## A history of your runs

Every run in copies and every run of `after` can add a line about itself to your own repository, on the branch `purrallel-history`: its commit, its minutes and its red tests. Once a week, a note in one issue says what your browser tests cost and why they were red. The job needs these lines for it. Without them the run ends the same, and the log says what is missing.

```yaml
permissions:
  contents: write
  issues: write
```

On a private repository, this needs the key, also for runs in copies. They run without one as before, and write nothing. What a line holds is on [Purrallel's page](https://www.npmjs.com/package/purrallel), under "See a month of your tests".

## Inputs

| Input     | What it says                                                                             |
| --------- | ---------------------------------------------------------------------------------------- |
| `run`     | The command, such as `playwright test --project=chromium` or `prove lake build`          |
| `folder`  | The folder where the command runs, if it is not the top one                              |
| `key`     | The key that `after`, `prove` and the history need on a private repository               |
| `token`   | What writes the comment and the history, if not the job's own token. `""` writes neither |
| `version` | Another version of Purrallel than the one in the table below                             |

Keep the key as a secret and hand it over as `key: ${{ secrets.PURRALLEL_KEY }}`. The first run prints an id that belongs behind it. More on both is on [Purrallel's page](https://www.npmjs.com/package/purrallel), under Licence.

## Which version runs

| Tag  | Purrallel |
| ---- | --------- |
| `v1` | 0.17.0    |

Your runs do not change when npm gets a new version. `v1` moves only to a version that was tested together with this action. To rule out even that, write a commit of this repository in place of `v1`.

## Bugs and questions

https://github.com/kronkism/purrallel-issues/issues
