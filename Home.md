# Done

From time to time there are some new features and fixed being added to the [develop](https://github.com/Ephigenia/mite-cli/tree/develop) branch. Check the commits on that branch for upcoming features.

Check the [releases](https://github.com/Ephigenia/mite-cli/releases) list or the [CHANGELOG](https://github.com/Ephigenia/mite-cli/blob/master/CHANGELOG.md) for version history.

# In Progress

You can also check the list of [Pull-Requests](https://github.com/Ephigenia/mite-cli/pulls) for features and fixed which are not merged and in progress.

# Ideas

Ideas for new features. Not ordered by priority. Features which are in development are linked to the Pull-Requests.

- ~~add snyk~~
- config in `.config/mite-cli` or `$XDG_CONFIG_HOME`
- use alternate config by `—-config <filename>`
- ~~normalize options with underscore to minus~~
- documentation
	- add one or more animations that show mite-cli in action
	- example for entry templates
	- more example use cases from the real world
- create things
	- project
	- user
	- customer
- mite-list
	- filter by service <name>
	- filter by project <name>
- ability to update time entries:
	- mite amend --service_id --project_id --note
- time zone support for localized date & times
- a column which shows a trimmed version of "note"
- refactoring
	- ~unify same options in command definitions~
	- ~throw errors when in development mode~
	- ~missing argument/required refactoring~
- account info
        - use currency from account info
        - use time zone from account info
- multi-client support with multiple API keys setup  
- `--columns` completion when there are already columns mentioned
- find a way to limit table width to terminal width (current table library doesn’t have support for that), optional with `--width` option