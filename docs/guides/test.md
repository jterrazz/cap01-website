# Know what the tests prove

Two small suites cover the text of the page and the rule behind its button. The layout is up to you.

## Run them

```sh
make test
```

It builds the site first, because the browser test reads `dist/` and never builds it.

| Suite     | Finds                        | Proves                                                                   |
| --------- | ---------------------------- | ------------------------------------------------------------------------ |
| `website` | `specs/website/**/*.spec.ts` | The built page, opened in Chromium: its text, its head, a silent console |
| `unit`    | `src/**/__tests__/*.test.ts` | One module, in Node: the addresses the button accepts or refuses         |

The browser test starts its own preview on a free port, so it can run beside yours.

## When you change the words

`specs/website/landing/home.spec.ts` holds the whole outline of the page: each heading, link and
paragraph. Edit a sentence on the page and the test shows the difference. Read it, then change the
expected text to match.

The outline is that of a build with no product address, so it ends on "Public preview coming later".
`make test` empties `PUBLIC_APP_URL` for that reason: a value left in your terminal would change the
page.

## Which test to add

**Test the page, in a browser, by default.** That is what a visitor gets.

**Test a module alone only when a page cannot show the case.** There is one, `app-link`. It refuses a
script address, `localhost`, credentials and plain HTTP, and proving that with pages would take one
build for each.

`make check` then changes the code in small ways and checks that a module test notices. It does not
measure the browser test.

## What you check yourself

**The layout**, after a change to the styles: a narrow and a wide screen, the focus ring as you press
Tab, and the links of the menu.

**The button.** The rule is tested, but no test draws the button itself. To see it as a visitor would:

```sh
PUBLIC_APP_URL=https://cap01.example make build
npm run start
```

At `http://localhost:4321`, the end of the page shows "Explore the web app". `npm run dev` shows the
development one.

## Next

- [Architecture](../concepts/architecture.md) lists what the button's rule accepts.
- [Deploy](deploy.md) builds the page for real.
