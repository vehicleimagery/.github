# Contributing

Bug reports, corrections and small improvements are welcome in every Vehicle Imagery repository.

## Before you open an issue

1. Update to the latest version and try again.
2. Look through the open issues of the repository.
3. If the picture itself is wrong, for example the wrong trim or a missing paint color, use the [contact form](https://vehicleimagery.com/contact). The images are not part of these repositories, so nobody can fix them with a pull request.

## A useful bug report

- the version of the package and of the platform it runs on (Node.js, n8n, Strapi and so on)
- the request that fails: brand, model, year, variant, trim, view and options
- the full answer, including `code`, `alternatives` and `errornotes`
- what you expected instead

**Never paste an API key.** Signed image links also belong to your account, so remove everything after the question mark.

## Sending a change

1. Fork the repository and create a branch.
2. Keep the change small. One pull request, one topic.
3. Add or adjust a test when behavior changes. Tests must run without an API key.
4. Run the tests and the linter of the repository.
5. Describe in the pull request what changes for the people who use the package.

For anything larger, open an issue first. It saves you work if we cannot take the change.

## License

The repositories are under the license named in their `LICENSE` file, and contributions are published under the same license. The license covers the code. Car images follow the [image license](https://vehicleimagery.com/license).
