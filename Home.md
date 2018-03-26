# Done

- [x] make it possible to leave out "project" and "service" if no one applies
- [x] `mite delete <entryId>` delete a specific entry
- [x] mite list `--from <date> --to <date>`
- [x] mite list `--tracking=true|false`
- [x] mite list `--user-id` for filtering for time entries by specific users
- [x] list, filter, search & sort user accounts
- [x] list Projects (`mite projects`)
- [x] search Projects (`mite projects --search`)
- [x] list clients (`mite customers`)
- [x] search clients (`mite customers --search`)
- [x] list services (`mite services`)
- [x] search services (`mite services --search`)

# Already Done (branch "develop")

tbd

# Ideas coming up next

- [ ] mite list shows user id/name of the user who created the time entry

# Ideas (ordered by priority)

- [ ] mite list alternative output format, f.e. JSON
- [ ] csv export of results (`--format=<name>`)
- [ ] support (group_by)(https://mite.yo.lk/api/zeiten.html#list-grouped) parameter in `npm list`
- [ ] csv+grouping to generate csv for invoice tables: `npm list last_month --project 12334 --format=csv --billable=true --group_by=service` which generates a CSV
- [ ] use [autocomplete](https://github.com/mokkabonna/inquirer-autocomplete-prompt) for selecting services and projects to support search by entering keyboard
- [ ] create some tests where possible
- [ ] start time entries with command line arguments like `mite new <note> <project> <service>`
- [ ] auto-completion for "new"
- [ ] auto-completion for "list"
- [ ] multi-client api keys for accessing more than one client
