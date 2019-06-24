# Done

From time to time there are some new features and fixed being added to the [develop](https://github.com/Ephigenia/mite-cli/tree/develop) branch. Check the commits on that branch for upcoming features.

Check the [releases](https://github.com/Ephigenia/mite-cli/releases) list or the [CHANGELOG](https://github.com/Ephigenia/mite-cli/blob/master/CHANGELOG.md) for version history.

# In Progress

You can also check the list of [Pull-Requests](https://github.com/Ephigenia/mite-cli/pulls) for features and fixed which are not merged and in progress.

# Roadmap to 1.0

	- [X] more example use cases from the real world	
- [x] create things
	- [x] project
	- [x] customer
- [ ] ability to update time entries:
	- [ ] mite amend --service_id --project_id --note
- [ ] refactoring
	- [x] unify same options in command definitions
	- [x] throw errors when in development mode
	- [x] missing argument/required refactoring
    - [ ] negatable flags `billable`
    - [ ] negatable flags `archvied`
    - [ ] negatable flags `tracking`
    - [ ] negatable flags `locked`
- [x] add snyk
- [x] normalize options with underscore to minus

# Ideas

Ideas for new features. Not ordered by priority. Features which are in development are linked to the Pull-Requests.

- [ ] documentation
	- [ ] add one or more animations that show mite-cli in action
- [ ] config in `.config/mite-cli` or `$XDG_CONFIG_HOME`
- [ ] use alternate config by `—-config <filename>`
- [ ] multi-client support with multiple API keys setup (or `--config?`)
- [ ] mite-list
	- [ ] filter by service <name>
	- [ ] filter by project <name>
	- [ ] optional colors for values above a specific value to highlight values which are very high an errerous?
- [ ] time zone support for localized date & times
- [ ] a column which shows a trimmed version of "note"
- [ ] account info
        - [ ] use currency from account info
        - [ ] use time zone from account info
- [ ] `--columns` completion when there are already columns mentioned
- [ ] find a way to limit table width to terminal width (current table library doesn’t have support for that), optional with `--width` option