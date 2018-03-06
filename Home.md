Welcome to the mite-cli wiki!


- [ ] create some tests where possible
- [ ] start time entries with command line arguments like `mite new <note> <project> <service>`
- [ ] mite list `--user-id` for filtering for time entries by specific users
- [ ] mite list `--from <date> --to <date>`
- [ ] make it possible to leave out "project" and "service" if no one applies
- [ ] list user accounts
- [ ] list Projects (`mite projects`)
- [ ] search Projects (`mite projects -s`)
- [ ] list clients (`mite clients`)
- [ ] search clients (`mite clients -s`)
- [ ] list services (`mite services`)
- [ ] search services (`mite services -s`)
- [ ] auto-completion for "new"
- [ ] auto-completion for "list"
- [ ] csv export of results (`--format=<name>`)
- [ ] mite list alternative output format, f.e. JSON
- [ ] support (group_by)(https://mite.yo.lk/api/zeiten.html#list-grouped) parameter in `npm list`
- [ ] csv+grouping to generate csv for invoice tables: `npm list last_month --project 12334 --format=csv --billable=true --group_by=service` which generates a CSV
- [ ] `mite delete <entryId>` delete a specific entry
