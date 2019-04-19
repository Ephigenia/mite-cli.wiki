# In Progress

Features / Fixes beeing in progress. Please check list of [Pull-Requests](https://github.com/Ephigenia/mite-cli/pulls) for feature beeing in progress and not listed here.

Features already being merged for the next release can be found in the "development" branch.

- [auto-completion for cli](https://github.com/Ephigenia/mite-cli/tree/feat-cli-autocomplete)

# Ideas

Ideas for new features. Not ordered by priority. Features which are in development are linked to the Pull-Requests.

- mite config
  - default output format defaults to `table`
  - highlighting rules (replacing the static JIRA and github highlighting)
- sort in the reversed direction, f.e. `mite --sort -id`
- sort using multiple fields, f.e. `mite projects --sort -hourly_rate,budget
- mite list output for piping into other commands
  - it should be possible to pipe the results of `mite list` into mite cli again for unlocking/archiving single entries like this: `mite list last_month --search="Fahrt" --columns id --format=??? | mite archive` which would archive all entries matching that query
- archive/unarchive
  - `mite project archive <id>`
  - `mite project unarchive <id>`
  - `mite customer archive <id>`
  - `mite customer unarchive <id>`
- lock/unlock time-entries
  - `mite lock/unlock <id|time-period>`
  - lock/unlock by time-frame f.e. `mite lock <time-frame>` just like `list`?
  - lock/unlock multiple filtered entries
  - lock all entries matching a query, f.e. `mite lock --project_id 2131 --search Fahrt`
- [autocompletion](https://github.com/mokkabonna/inquirer-autocomplete-prompt) for selecting services and projects to support search by entering keyboard
- multi-client support with multiple API keys setup  
- find a way to show tables using terminal width (current table library doesn’t have support for that), optional with `--width` option

# Done

Please check the development branch for features added for the next release and are in the testing phase. Also, check the [releases](https://github.com/Ephigenia/mite-cli/releases) list or the [CHANGELOG](https://github.com/Ephigenia/mite-cli/blob/master/CHANGELOG.md) for version history.