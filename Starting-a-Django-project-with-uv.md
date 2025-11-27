```bash
mkdir deleteme-django-example
cd deleteme-django-example
uv venv --prompt tutorial 
source .venv/bin/activate
uv init . 
rm hello.py
git add . && git commit -m "Initial commit of project initiated with uv (minus hello.py)"
uv add django
git add . && git commit -m "Add dependencies"
uv run django-admin startproject config .
git add . && git commit -m "Initial commit of generated Django project"
```

`uv init` also initializes a git repository and adds .gitignore, so you don't need to run `git init .` separately.

`uv venv` will use the directory name as the prompt by default which can get quite long and duplicative, so specify a shorter descriptive prompt.

Use `config` for the main directory that hold settings.py to avoid the mysite/mysite/settings.py structure from the tutorial.  This is the Django project configuration directory.

### Result
The generated project structure is
```
.
├── README.md
├── config
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── manage.py
├── pyproject.toml
└── uv.lock
```

### Adding Apps

By default new apps within a Django project will all be in the top directory.  Optionally, make an 'apps' directory to put them all inside to keep the project structure cleaner.

Strangely, `manage.py startapp polls` will *create* the polls directory, but `manage.py startapp polls apps` complains.  If you want to put the app somewhere else, you have to pre-create the directory. The correct incantation is:


```bash
mkdir -p apps/polls
uv run python manage.py startapp polls apps/polls
git add . && git commit -m "Add the generated Polls app to the Django project."
```

### Specific Versions

```
$ uv add django==6.0rc1
```

### References
- https://david.guillot.me/en/posts/tech/proposal-for-a-django-project-template/
- https://blog.pecar.me/uv-with-django
