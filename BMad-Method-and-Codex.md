Install the BMad Method and choose Codex.

Choose to install it to your project directory (not your home directory)

Note that it says you MUST set `CODEX_HOME` to `/path/to/project/.codex` for it to work.

`brew install direnv`

In `~/bin/.envrc` which will get copied into each project (or you can just commit it):
```
export CODEX_HOME=$PWD/.codex
```

In `~/bin/codex_home` (which is on your path)
```
#!/bin/bash

cp ~/bin/.envrc .
direnv allow
```


