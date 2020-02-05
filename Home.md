# Done

From time to time there are some new features and fixed being added to the [develop](https://github.com/Ephigenia/mite-cli/tree/develop) branch. Check the commits on that branch for upcoming features.

Check the [releases](https://github.com/Ephigenia/mite-cli/releases) list or the [CHANGELOG](https://github.com/Ephigenia/mite-cli/blob/master/CHANGELOG.md) for version history.

# In Progress

You can also check the list of [Pull-Requests](https://github.com/Ephigenia/mite-cli/pulls) for features and fixed which are not merged and in progress.

# Ideas

Ideas for new features. Not ordered by priority. Features which are in development are linked to the Pull-Requests.

- [ ] `mite new` supports using template variables like YYYY-MM-DD, PROJECT, SERVICE etc. to create templates for inputs
- [ ] `mite new` returns id of the created entry to be able to run `mite amend --editor` on it
- [ ] tui-interface
- [x] mite list -3days or similar for seeing last 3 days
- [x] mite list friday calculates the date of "Last friday"
- [ ] change date of single time entries ("move" them)
- [ ] notification when there’s a newer mite-cli available? (like `notes selfupdate`)
- [x] change the amount of time tracked on a entry
        `mite amend 123456 --duration 21871`
- [ ] documentation
	- [ ] add one or more animations that show mite-cli in action
- [ ] config in `.config/mite-cli` or `$XDG_CONFIG_HOME`
- [ ] use alternate config by `—-config <filename>`
- [ ] multi-client support with multiple API keys setup (or `--config?`)
- [x] mite-list
	- [x] ~filter by the service <name>~ not needed when using auto-commpletion
	- [x] ~filter by the project <name>~ not needed when using auto-commpletion
	- [x] optional colors for values above a specific value to highlight values which are very high an errerous?
- [ ] time zone support for localized date & times
- [x] mite list --from <string> --to <string> with more flexibility like " 3 days" "+3 months" and then calculate the according param (added in >1.3.0)
- [x] ~a column which shows a trimmed version of "note"~
- [ ] account info
        - [ ] use currency from account info
        - [ ] use time zone from account info
- [ ] `--columns` completion when there are already columns mentioned
- [ ] find a way to limit table width to terminal width (current table library doesn’t have support for that), optional with `--width` option
- [ ] show budget usage in project list as extra column (similar to "report->project" in mite cli"
- [ ] concept for budget "almost reached" or "reached" alerts