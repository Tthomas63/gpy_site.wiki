## Docker Commands

### Logging

To view all currently running containers with docker run ```docker ps```.
This will return you a list of containers and info about them.

To view a specific container's logs, use ```docker logs -f <container-name>``` where `<container-name>` is the name of
the container you wish to view. IE: ```docker logs -f gpy_django``` to view django logs. The `-f` flag is for `follow`.

To view all logs outputs from the project currently ( *Good for debugging several containers* ) use
```docker-compsoe logs -f```. This will stream all logs from all active containers.

---

List of containers, description, and log use.

| Container Name | Description                                                                                      | Usage                      |
|----------------|--------------------------------------------------------------------------------------------------|----------------------------|
| gpy_django     | Django container. Logs show various debug/log outputs from django and various related processes. | docker logs -f gpy_django  |
| gpy_db         | Postgres database container. Not yet implemented.                                                | docker logs -f gpy_db      |

To stop streaming logs, press `control+c`.

### Other Commands

Other docker commands that you may find useful:

Use ```docker-compose <command>```. You may also use ```docker-compose <command> <container> <args/flags>```

| Command | Description                                                  | Suggested Usage            |
|---------|--------------------------------------------------------------|----------------------------|
| `up`    | Brings everything into an 'up' state. `-d` is for detatched. | ```docker-compose up -d``` |
| `start` | Starts all containers not running                            | ```docker-compose start``` |
| `stop`  | Stops all active containers                                  | ```docker-compose stop```  |

``docker exec -it <container-name> <program-name>``: Run an interactive terminal inside the container,
with the specified program. IE: ```docker exec -it gpy_django bash``` for a bash terminal inside the `django` container.

---
## Local Testing

To perform py tests locally, go inside of the `django` docker container with ``docker exec -it gpy_django bash``.
This will put you in an ```interactive ( -it )``` bash shell within the container.

Next run `py.test` to perform all tests, or if you know the name of the test you'd like to run,
```py.test -k <test-name>```.
The testing printout should revert back to the `django` container bash prompt. From here type `exit` to exit the container.

---

## Python Commands

These commands are all run through the django container by having bash execute `python`. To get into the django container with a bash prompt use ```docker exec -it gpy_django bash```.

To execute the command use ```python manage.py <command>``` with any appropriate flags or arguments.
To view parameters, arguments and flags for a command, type the command without them, but instead the --help flag.

| Command         | Description                                                                             | Usage                            |
|-----------------|-----------------------------------------------------------------------------------------|----------------------------------|
| createsuperuser | Interactive prompt to create superuser                                                  | `createsuperuser`                |
| migrate         | Run database migrations.                                                                | migrate main SteamUser           |
| makemigrations  | Generate database migrations from model changes                                         | makemigrations main Announcement |
| reset_db        | Resets the database. Re-run migrations after this.                                      | reset_db                         |
| collectstatic   | Collect all static files into the /static/ dir                                          | collectstatic --noinput          |
| shell           | Basic Python shell with access to the Django API                                        | shell                            |
| shell_plus      | Same as above, with all project models imported by default and some other nice features | shell_plus                       |

Migrate `--help`:
```Updates database schema. Manages both apps with migrations and those without.

positional arguments:
  app_label             App label of an application to synchronize the state.
  migration_name        Database state will be brought to the state after that
                        migration. Use the name "zero" to unapply all
                        migrations.

optional arguments:
  -h, --help            show this help message and exit
  --version             show program's version number and exit
  -v {0,1,2,3}, --verbosity {0,1,2,3}
                        Verbosity level; 0=minimal output, 1=normal output,
                        2=verbose output, 3=very verbose output
  --settings SETTINGS   The Python path to a settings module, e.g.
                        "myproject.settings.main". If this isn't provided, the
                        DJANGO_SETTINGS_MODULE environment variable will be
                        used.
  --pythonpath PYTHONPATH
                        A directory to add to the Python path, e.g.
                        "/home/djangoprojects/myproject".
  --traceback           Raise on CommandError exceptions
  --no-color            Don't colorize the command output.
  --noinput, --no-input
                        Tells Django to NOT prompt the user for input of any
                        kind.
  --database DATABASE   Nominates a database to synchronize. Defaults to the
                        "default" database.
  --fake                Mark migrations as run without actually running them.
  --fake-initial        Detect if tables already exist and fake-apply initial
                        migrations if so. Make sure that the current database
                        schema matches your initial migration before using
                        this flag. Django will only check for an existing
                        table name.
  --run-syncdb          Creates tables for apps without migrations.
```

---

makemigrations `--help`:
```Creates new migration(s) for apps.

positional arguments:
  app_label             Specify the app label(s) to create migrations for.

optional arguments:
  -h, --help            show this help message and exit
  --version             show program's version number and exit
  -v {0,1,2,3}, --verbosity {0,1,2,3}
                        Verbosity level; 0=minimal output, 1=normal output,
                        2=verbose output, 3=very verbose output
  --settings SETTINGS   The Python path to a settings module, e.g.
                        "myproject.settings.main". If this isn't provided, the
                        DJANGO_SETTINGS_MODULE environment variable will be
                        used.
  --pythonpath PYTHONPATH
                        A directory to add to the Python path, e.g.
                        "/home/djangoprojects/myproject".
  --traceback           Raise on CommandError exceptions
  --no-color            Don't colorize the command output.
  --dry-run             Just show what migrations would be made; don't
                        actually write them.
  --merge               Enable fixing of migration conflicts.
  --empty               Create an empty migration.
  --noinput, --no-input
                        Tells Django to NOT prompt the user for input of any
                        kind.
  -n NAME, --name NAME  Use this name for migration file(s).
  -e, --exit            Exit with error code 1 if no changes needing
                        migrations are found. Deprecated, use the --check
                        option instead.
  --check               Exit with a non-zero status if model changes are
                        missing migrations.
```


