Latest docs for live_server https://pytest-django.readthedocs.io/en/latest/helpers.html#live-server say "using live_server or django_db_reset_sequences will also trigger transactional database access"

https://pytest-django.readthedocs.io/en/latest/helpers.html#transactional-db

https://github.com/pytest-dev/pytest-django/blob/main/pytest_django/fixtures.py

    lines 549-554
    NOTE: If the live server needs database access to handle a request
          your test will have to request database access.  Furthermore
          when the tests want to see data added by the live-server (or
          the other way around) transactional database access will be
          needed as data inside a transaction is not shared between
          the live server and test code.

https://github.com/pytest-dev/pytest-django/commit/263ca6d5affdb2af0693042e75a9af81b4497dac

