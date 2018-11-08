# Done

Things that have been done and are (maybe) merged with development which contains the next patch or major release.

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
- [x] amend/reword the currently running time entry (`mite amend`)
- [x] amend/reword in $EDITOR (`mite amend --editor`)
- [x] (group_by)(https://mite.yo.lk/api/zeiten.html#list-grouped) support for `mite list`
- [x] support for from-to of time entries, use `mite list --from YYYY-MM-DD --to YYYY-MM-DD`
- [x] mite list shows user id/name of the user who created the time entry f.e. use: `mite list --columns=id,date,note,user,user_id`
- [x] alternative output format: csv, use `mite list --format=csv` or `mite projects --format=csv`
- [x] csv export of results (`--format=<name>`)
- [x] csv+grouping to generate csv for invoice tables:  which generates a CSV

# Ideas coming up next

Ordered by possible priority. Some features need a more detailed description.

- create/start time entries with command line arguments  
  like `mite new <note> <project> <service>`
- close / unclose multiple filtered entries  
  Close all entries matching a query from a specific project: `mite close --project_id 2131 --search Fahrt`
  Close all entries when month is over of bill is created `mite close last_month`
- [autocompletion](https://github.com/mokkabonna/inquirer-autocomplete-prompt) for selecting services and projects to support search by entering keyboard
- multi-client support with multiple api keys setup  
  add cli argument for selecting which to access f.e. `--client <default|name>`
- alternative output format: csv + grouping for export in tables for billing.
  ```
  mite list last_month --project 12334 --format=csv --billable=true --group_by=service
  ```
  generates a csv output:
  ```
  service,description,amount,price,sum
  <service-name>,<notes.join(',')>,<duration>,<single-price>,<total-price>
  ```
