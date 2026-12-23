# cap01 website

The page that introduces cap01, an AI habit and growth coach in the making. It is one static
page, with no tracker and no script.

## Why it exists

You hear about cap01 before you can use it. You want to know what it is, what works today, and
what does not yet. A page that promises too much would lose you on the first visit.

So this one says it plainly: a first web preview keeps habits and a journal in your browser, and
AI coaching and the mobile app are still ahead. Until there is a public address to visit, it shows
"Public preview coming later" and no button.

The product itself lives in another repository.

## How it works

Astro turns one page into plain HTML. The only decision is made when it is built: is there a safe
address to send you to?

```text
PUBLIC_APP_URL
      │
      ▼
 a public HTTPS address?
      │
      ├─ yes ─▶ "Explore the web app"
      │
      └─ no ──▶ "Public preview
                 coming later"
```

## Try it

You need Node 24.

```sh
git clone https://github.com/jterrazz/cap01-website.git
cd cap01-website
make install
npm run dev
```

Open `http://localhost:4321`. The page says "A little more intentional."

## Find your way

| You want to                          | Read                                          |
| ------------------------------------ | --------------------------------------------- |
| Change a sentence or a colour        | [Develop](docs/guides/develop.md)             |
| Build it for a host                  | [Deploy](docs/guides/deploy.md)               |
| Know what the tests cover            | [Test](docs/guides/test.md)                   |
| Understand the page and its one rule | [Architecture](docs/concepts/architecture.md) |
| See every page                       | [The map](docs/README.md)                     |
