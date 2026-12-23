# Four files and one decision

The site is a single page of HTML and CSS. Knowing its four files, and the one choice made when it
is built, is knowing all of it.

## Follow the button

Near the end of the page, you see either a button to the product or the words "Public preview coming
later". `appLink(development, configured)` chooses, while the page is being built:

| The build                                              | What you see                                            |
| ------------------------------------------------------ | ------------------------------------------------------- |
| Development                                            | "Explore the local preview", to `http://localhost:4320` |
| Production, `PUBLIC_APP_URL` is a public HTTPS address | "Explore the web app", to that address                  |
| Production, anything else                              | "Public preview coming later", and no link              |

"Anything else" covers an empty value, plain HTTP, `localhost`, `127.0.0.1`, an address with a user
name or password in it, and text that is not an address.

## Why it refuses instead of guessing

A wrong link is worse than none. A developer's `localhost` address, published by mistake, opens
nothing on your machine, or something else entirely. So a doubtful value gives the honest sentence,
and the build still succeeds.

## The four files

| File                     | What it holds                                               |
| ------------------------ | ----------------------------------------------------------- |
| `src/pages/index.astro`  | The words: introduction, three principles, what works today |
| `src/layouts/site.astro` | The title, the description, and the "Skip to content" link  |
| `src/styles/site.css`    | Type, colours, spacing and the small-screen layout          |
| `src/domain/app-link.ts` | The rule above                                              |

## Where it stops

The page has no form, no tracker, no script and no server behind it. The menu uses plain links to
sections. The orbit in the opening is drawn in CSS, stays still and means nothing.

It does not hold accounts, habits or the mobile app. The page may say where the product is going, as
long as it says what is not there yet: today, that is AI coaching and the mobile companion.

## Next

- [Deploy](../guides/deploy.md) sets the address the button uses.
- [Test](../guides/test.md) shows how the rule is proved.
