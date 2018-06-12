## Features
- Documentation (Sphynx) + Github Pages
- Autocompletion
- -h/--help show short help, _help_ command shows a manpage

## Fixes
- prevent mutex arguments from having different settings for 'group' and 'global'
- validate default value is a _list_ whenever _nargs_ is one of int, '*', '+', sargeparse.remainder

## Improvements
- 

## Revisit
- More Tests
- Add extra arguments (just envvar/config/default and **NO CLI**) as regular arguments, while using names=sargeparse.suppress