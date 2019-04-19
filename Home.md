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
- [x] create/start time entries with command line arguments  
  like `mite new <note> <project> <service>`

# in progress

- [auto-completion for cli](https://github.com/Ephigenia/mite-cli/tree/feat-cli-autocomplete)

# Ideas coming up next

Ordered by possible priority. Some features need a more detailed description.

- nite config default output format
- mite project archive <id>
- mite project unarchive <id>
- mite customer archive <id>
- mite customer unarchive <id>

- ability to sort in the reversed direction, either with "-<column-name>" or "--sort-reversed" … though the "-"-notation would have more flexibility in it
- find a way to show tables using terminal width (current table library doesn’t have support for that), optional with `--width` option
- lock/unlock single entry f.e. `mite lock/unlock <id>`
- lock/unlock by time-frame f.e. `mite lock <time-frame>` just like `list`?
- lock/unlock multiple filtered entries  
  lock all entries matching a query from a specific project: `mite lock --project_id 2131 --search Fahrt`
  lock all entries when a month is over of bill is created `mite lock last_month`
- [autocompletion](https://github.com/mokkabonna/inquirer-autocomplete-prompt) for selecting services and projects to support search by entering keyboard
- config option which makes the highlight of specific parts of notes configurable, like the JIRA or github key highlighting
- multi-client support with multiple API keys setup  