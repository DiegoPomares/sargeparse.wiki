## Features
- Documentation (Sphynx)
- Autocompletion
- Per argument _show_default_ for help message default True
- Combo groups (when different number of optional flags should provide the same total amount of args)

## Fixes
- prevent mutex arguments from having different settings for 'group' and 'global'

## Revisit
- Make a class out of the __data_ ChainMap
- Tests
- Callback system (with dispatch)
- Change _defaults_ in definition by _extras_ and add the capability to read from different sources