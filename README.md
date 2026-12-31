# Purrallel on GitHub Actions

Runs a slow Playwright suite in sealed copies of your app side by side, on the machine you already pay for.

```yaml
- uses: kronkism/purrallel-action@v1
  with:
    run: playwright test
```

Put this where your workflow runs `npx playwright test` now. Behind `run:` stands what you would write behind `npx purrallel`, with all its options. It needs Linux, such as `ubuntu-latest`. What Purrallel does and which options it has is on [its own page](https://www.npmjs.com/package/purrallel).

## What it adds to npx

A memory. Each of GitHub's machines starts empty, so with `npx purrallel` every run is a first run: it does not know how long each test takes, and has to find out while it runs. This action keeps what a run learned, and the next one begins with it. `purrallel after` also finds its last good commit there.

It is kept in your own repository's cache, a few kB for each run, and goes nowhere else. GitHub removes what nobody used for 7 days. A step that says `run:` cannot use that cache, because GitHub opens it only to actions.

## Inputs

| Input     | What it says                                                 |
| --------- | ------------------------------------------------------------ |
| `run`     | The command, such as `playwright test --project=chromium`    |
| `folder`  | The folder where the tests run, if it is not the top one     |
| `version` | Another version of Purrallel than the one in the table below |

## Which version runs

| Tag  | Purrallel |
| ---- | --------- |
| `v1` | 0.13.0    |

Your runs do not change when npm gets a new version. `v1` moves only to a version that was tested together with this action. To rule out even that, write a commit of this repository in place of `v1`.

## Bugs and questions

https://github.com/kronkism/purrallel-issues/issues
