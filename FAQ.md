### How do I skip building the DLL immediately after an npm install?

Install the dependency with the `--ignore-scripts` flag. Here's an example:
```bash
yarn add some-dep --ignore-scripts
```

To always have the `--ignore-scripts` flag on, you can add this to your yarnrc.
```ignore
# Your .yarnrc file located in the root of the project or any directories above
--ignore-scripts true
```

To always have the `--ignore-scripts` flag on for specific commands:
```ignore
# Your .yarnrc file located in the root of the project or any directories above

# This will set the --ignore-scripts flag whenever running yarn add
--add.ignore-scripts true
```