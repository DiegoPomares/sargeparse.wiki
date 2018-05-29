# TODO list
## Features
- Documentation (Sphynx)
- Autocompletion
- Tests
- Callback system (with dispatch)
- Per argument _show_default_ for help message default True

## Fixes
- Fix envvar / config file merging (it's flaky ATM, so probably using set_defaults is the way to go)
- prevent mutex arguments from having different settings for 'group' and 'global'