# Done

From time to time there are some new features and fixed being added to the [develop](https://github.com/Ephigenia/mite-cli/tree/develop) branch. Check the commits on that branch for upcoming features.

Check the [releases](https://github.com/Ephigenia/mite-cli/releases) list or the [CHANGELOG](https://github.com/Ephigenia/mite-cli/blob/master/CHANGELOG.md) for version history.

# In Progress

You can also check the list of [Pull-Requests](https://github.com/Ephigenia/mite-cli/pulls) for features and fixed which are not merged and in progress.

# Ideas

Ideas for new features. Not ordered by priority. Features which are in development are linked to the Pull-Requests.

- read currency Code from account
- add currency as extra column
- mite config
  - highlighting rules (replacing the static JIRA and github highlighting)
- sort in the reversed direction, f.e. `mite --sort-direction asc|desc`, entries list of the API methods provide a `direction` parameter for sorting in another direction though sorting could also be done on the client side …
- add client side sorting
    - sort by multiple fields
    - define reverse order with „-„ in front of attribute
- multi-client support with multiple API keys setup  
- find a way to show tables using terminal width (current table library doesn’t have support for that), optional with `--width` option