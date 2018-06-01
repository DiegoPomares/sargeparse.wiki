## Features
- Documentation (Sphynx)
- Autocompletion
- Tests
- Callback system (with dispatch)
- Per argument _show_default_ for help message default True
- Combo groups (when different number of optional flags should provide the same total amount of args)

## Fixes
- prevent mutex arguments from having different settings for 'group' and 'global'

## Improvements
- Make a class out of the __data_ ChainMap