# Allready Done (next release)

- [x] make it possible to leave out "project" and "service" if no one applies
- [x] `mite delete <entryId>` delete a specific entry

# Ideas coming up next

- [ ] validate "period" parameter in mite list against "today, yesterday, this_week, last_week, this_month, last_month, this_year, last_year"
- [ ] mite list shows user id/name of the user who created the time entry
- [ ] mite list `--user-id` for filtering for time entries by specific users
- [ ] mite list `--from <date> --to <date>`
- [ ] list user accounts
- [ ] list Projects (`mite projects`)
- [ ] search Projects (`mite projects -s`)
- [ ] list clients (`mite clients`)
- [ ] search clients (`mite clients -s`)
- [ ] list services (`mite services`)
- [ ] search services (`mite services -s`)

# Ideas (ordered by priority)

- [ ] mite list alternative output format, f.e. JSON
- [ ] csv export of results (`--format=<name>`)
- [ ] support (group_by)(https://mite.yo.lk/api/zeiten.html#list-grouped) parameter in `npm list`
- [ ] csv+grouping to generate csv for invoice tables: `npm list last_month --project 12334 --format=csv --billable=true --group_by=service` which generates a CSV
- [ ] use [autocomplete](https://github.com/mokkabonna/inquirer-autocomplete-prompt) for selecting services and projects to support search by entering keyboard
- [ ] create some tests where possible
- [ ] start time entries with command line arguments like `mite new <note> <project> <service>`
- [ ] auto-completion for "new"
- [ ] auto-completion for "list"