# Change the page and see it

Run the page on your machine, edit it, and pass the check. It takes a few minutes.

## Do it

1. **Install.** You need Node 24.

    ```sh
    make install
    npx playwright install chromium
    ```

    The second line gets the browser the tests use. You need it once.

2. **Start the page.**

    ```sh
    npm run dev
    ```

    It is at `http://localhost:4321` and reloads as you save. Its button leads to the product at
    `http://localhost:4320`, if you run that too.

3. **Edit.**

    | To change                                      | Open                     |
    | ---------------------------------------------- | ------------------------ |
    | The words                                      | `src/pages/index.astro`  |
    | The title or description a search engine shows | `src/layouts/site.astro` |
    | The look                                       | `src/styles/site.css`    |

    Keep the system font, the calm neutral colours and the main title at 24px. Alignment, space and
    contrast show what matters here, not size.

4. **Check it.**

    ```sh
    make fix
    make check
    ```

    `make fix` repairs what a machine can. `make check` runs the quality rules, every test, and then
    breaks the code on purpose to see whether a test notices.

Changed the words? The test holds the whole text of the page and now fails. That is expected:
[Test](test.md#when-you-change-the-words) says what to do.

## One file configures every tool

`studio.config.ts` says this is a `website` built with `astro`, tested with `@jterrazz/test`. The
settings of the other tools follow from it. `oxlint.config.ts`, `oxfmt.config.ts`,
`vitest.config.ts` and `tsconfig.json` are one-line files that `make fix` writes, and the check
refuses an edit to them. An exception goes in `studio.config.ts`, with its reason. There is none
today.

A build goes to `dist/`, and temporary files to `.artifacts/` and `.astro/`. None is committed.

## If it goes wrong

| You see                                             | It means                                                  | Do this                                                       |
| --------------------------------------------------- | --------------------------------------------------------- | ------------------------------------------------------------- |
| The command returns at once and the page still runs | An AI agent started it, so Astro put it in the background | `npx astro dev stop`, or `npx astro preview stop` for a build |
| You do not know whether one is running              |                                                           | `npx astro dev status`                                        |

## Next

- [Test](test.md) explains what a passing check proves.
- [Architecture](../concepts/architecture.md) explains the button.
