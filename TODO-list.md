## Features
- Documentation (Sphynx) + Github Pages
- Autocompletion
- Global _show_default_value_ for argument's help message. default False
  - Involves applying _type()_ to the default value
- Combo groups (when different number of optional flags should provide the same total amount of args)

## Fixes
- prevent mutex arguments from having different settings for 'group' and 'global'

## Improvements
-

## Revisit
- More Tests
- ~Change _defaults_ in definition by _extras_ and add the capability to read from different sources (each extra would be a dict). Alternatively, rename it to _default_values_, add _config_values_ and _envvar_values_. I'm not sure what's best.~ Add them as regular arguments, while using names=sargeparse.suppress