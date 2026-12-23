# Build the page for a host

Get a folder that any static host can serve, with or without a link to the product.

No host and no domain are chosen yet, and nothing publishes the site for you. A change on `main` or in
a pull request runs the check, and stops there.

## Do it

1. **Build.**

    ```sh
    make build
    ```

    The site is in `dist/`. The button is replaced by "Public preview coming later".

2. **Add the product's address, once people can open it.**

    ```sh
    PUBLIC_APP_URL=https://cap01.example make build
    ```

    The button now reads "Explore the web app". The address is written into the page, so changing it
    means building again. Anyone can read it: it is not a secret.

3. **Look at the result.**

    ```sh
    npm run start
    ```

    Open `http://localhost:4321`. This preview is for you, not for visitors.

4. **Give `dist/` to the host.** It holds plain files. The host needs no Node and no Astro.

## If the button does not appear

The address was refused, and the build did not complain. It must start with `https://`, contain no
user name or password, and not be `localhost` or `127.0.0.1`.
[Architecture](../concepts/architecture.md#why-it-refuses-instead-of-guessing) says why.

## Next

- [Test](test.md) covers what to check before you publish.
