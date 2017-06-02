### How do I skip building the DLL immediately after an npm install?

Install the dependency with the `--ignore-scripts` flag. Here's an example:
```bash
npm install some-dep --ignore-scripts
```