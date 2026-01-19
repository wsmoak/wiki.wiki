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

---

Note, the BMad Method Installer suggests adding an alias to ~/.zshrc:

`alias codex=\'CODEX_HOME="$PWD/.codex" codex\'`

https://github.com/wsmoak/BMAD-METHOD/blob/83641eee9db3e77fa1e9cc3a66230de80a758da8/tools/cli/installers/lib/ide/codex.js#L301-L306

This will make `codex` fail to start UNLESS there is a .codex subdirectory.

That's the reason I switched to using `direnv`.
