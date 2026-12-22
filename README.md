# Carl-bot Documentation

This is the documentation for Carl-bot (https://carl.gg).

This is still a work in progress, and is constantly updated, in-case you find something incorrect/missing,
feel free to raise a Pull request as per Contributing Guidelines below.

# Support
If you don't find the information you're looking for, please inform the [support server.](https://discord.gg/S2ZkBTnd8X)


It is hosted on https://docs.carl.gg.

## How to run the documentation locally

- Clone the repository on your system.
- Install docsify-cli `npm i docsify-cli -g`
- Then do `docsify serve ./docs` to host the documentation on `https://localhost:3000`

## AI assistants

Docsify builds each page in the browser, so AI assistants and other tools that fetch pages without running JavaScript see an empty page. They can still read the docs because GitHub Pages serves every page's markdown as-is (for example https://docs.carl.gg/roles.md).

`docs/llms.txt` ([llmstxt.org](https://llmstxt.org) format) points those tools to each page and explains the docsify syntax they'll see. When you add, rename or remove a page, update its line in `docs/llms.txt` as well as `_sidebar.md`.

## Contributing Guidelines

- You can fork this repository, and make changes and raise a pull-request.
- All pull requests must be raised to the `dev` branch. 
- Once your contribution has been reviewed, it will be merged to the `dev` branch.
- Periodically, the `dev` branch will be merged to `master` branch, and your changes will be auto-deployed. 
- All changes must be only factually corrective or additive to about the usage of bot. Stylistic changes won't be considered unless they are critical to the functioning of the documentation. 
- you can also raise a github issue for correction to the documention.
