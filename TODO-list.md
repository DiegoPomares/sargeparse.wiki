## Features
- Documentation (Sphynx) + Github Pages
- Autocompletion
- Per argument _show_default_ for help message default True
- Combo groups (when different number of optional flags should provide the same total amount of args)

## Fixes
- prevent mutex arguments from having different settings for 'group' and 'global'

## Improvements
- The add only one dict per _Parser_ via _ArgumentParser.set_defaults()_. Instead of having defaults, callback ,and parser_label, add just one with the parser_label, and put everything in there.

## Revisit
- Make a class out of the __data_ ChainMap
- Tests
- Callback system (with dispatch)
- Change _defaults_ in definition by _extras_ and add the capability to read from different sources (each extra would be a dict). Alternatively, rename it to _default_values_, add _config_values_ and _envvar_values_. I'm not sure what's best.