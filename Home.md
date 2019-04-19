# In Progress

Features / Fixes beeing in progress. Please check list of [Pull-Requests](https://github.com/Ephigenia/mite-cli/pulls) for feature beeing in progress and not listed here.

Features already being merged for the next release can be found in the "development" branch.

# Ideas

Ideas for new features. Not ordered by priority. Features which are in development are linked to the Pull-Requests.

- mite config
  - default output format defaults to `table`
  - highlighting rules (replacing the static JIRA and github highlighting)
- sort in the reversed direction, f.e. `mite --sort -id`
- sort using multiple fields, f.e. `mite projects --sort -hourly_rate,budget
- archive/unarchive
  - `mite project archive <id>`
  - `mite project unarchive <id>`
  - `mite customer archive <id>`
  - `mite customer unarchive <id>`
- multi-client support with multiple API keys setup  
- find a way to show tables using terminal width (current table library doesn’t have support for that), optional with `--width` option

# Done

Please check the development branch for features added for the next release and are in the testing phase. Also, check the [releases](https://github.com/Ephigenia/mite-cli/releases) list or the [CHANGELOG](https://github.com/Ephigenia/mite-cli/blob/master/CHANGELOG.md) for version history.