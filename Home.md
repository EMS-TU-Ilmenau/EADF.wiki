## CI

We use travis to run some tests which check if code is nicely formatted, tests are passing and how much of the Code is run during the tests. Moreover we use codacy to check our code for bad style and low quality. Moreover readthedocs provides us with automatically triggered documentation builds.

### Further extensions

- We should test against several Python versions
- ...

## Coding Rules

- Use `black` as a formatter, see the make file.
- Write useful comments in your code. Don't be shy.
- Document the interfaces of your functions.
- Use `logging` for error and warning messages.
- Write tests at least for the interfaces of your functions.
- Create demos for more involved features.

## Branches

- We have a `master` branch that only contains release ready versions, like point releases, beta versions and release candidates.
- For the next major version, we create a new branch from the then latest master branch and continue development from there. As soon as there are new commits in this branch, we open a pull request that tracks the current development.
- In order to keep this `devV.R` branch relatively functioning, we should also use feature branches when we are developing new things. Then for each branch `awesomefeature` we file a pull request against the current `devV.R` branch. Then others can review and approve the changes, or request changes.

## Demos

In order to get new users on board quickly, we curate the demos section, where we display the indended use of some of the features.
