# Kamal Cheat Sheet

*For Rails developers transitioning from Capistrano*

Kamal deploys your Rails application as Docker containers rather than running it directly on the server. Most day-to-day operations can be performed from your local machine without manually SSHing into production.

All commands should be run from the root of your Rails project. This guide assumes **Kamal 2.x**. If Kamal is installed through your Gemfile, use `bundle exec kamal` instead of `kamal`.

## 1. Deploying the application

| Command                    | Description                                 |
|----------------------------|---------------------------------------------|
| `kamal deploy`             | Build, push and deploy the application      |
| `kamal redeploy`           | Deploy without bootstrapping servers        |
| `kamal setup`              | Perform initial server setup and deployment |
| `kamal rollback <version>` | Roll back to a previous application version |
| `kamal app version`        | Show the running application version        |

For a normal deployment, simply run:

``` bash
kamal deploy
```

## 2. Rails console

Open an interactive Rails console inside the running application container:

``` bash
kamal app exec -i --reuse "bin/rails console"
```

The `--reuse` flag tells Kamal to use an existing running container rather than starting a new one.

## 3. Viewing application logs

``` bash
# View recent application logs
kamal app logs

# Tail logs in real time
kamal app logs -f

# View the last 200 lines
kamal app logs --lines 200

# View logs from the last hour
kamal app logs --since 1h

# Search logs for errors
kamal app logs --grep "ERROR"
```

Press `Ctrl+C` to stop following logs.

## 4. Viewing running containers

``` bash
# Show application container details
kamal app details

# Show application, proxy and accessory details
kamal details

# Show deployed application images
kamal app images

# Show application containers, including stopped ones
kamal app containers
```

If you're already SSH'd into the server, standard Docker commands also work:

``` bash
docker ps
docker ps -a
docker stats
docker images
```

## 5. Running commands inside a container

``` bash
# Open a bash shell in the running container
kamal app exec -i --reuse bash

# Run a Rails task on the primary server
kamal app exec -p --reuse "bin/rails db:migrate"

# Check database migration status
kamal app exec -p --reuse "bin/rails db:migrate:status"

# Run a Rails runner command
kamal app exec -p --reuse 'bin/rails runner "puts User.count"'
```

Useful flags:

| Flag      | Description                        |
|-----------|------------------------------------|
| `-i`      | Interactive session                |
| `--reuse` | Use the existing running container |
| `-p`      | Only execute on the primary server |
| `-d`      | Specify a deployment destination   |
| `-h`      | Target a specific host             |
| `-r`      | Target a specific role             |
| `-v`      | Verbose output for troubleshooting |

**Important:** Non-interactive commands can execute on multiple servers. Use `-p` for tasks that should only run once.

## 6. Targeting environments and roles

If the application has multiple deployment destinations configured:

``` bash
# Deploy to staging
kamal deploy -d staging

# Open a staging Rails console
kamal app exec -d staging -i --reuse "bin/rails console"

# Tail staging logs
kamal app logs -d staging -f

# Tail web server logs
kamal app logs -r web -f

# Tail background worker logs (if role is named worker)
kamal app logs -r worker -f
```

## 7. Troubleshooting and maintenance

| Command                         | Description                     |
|---------------------------------|---------------------------------|
| `kamal app boot`                | Reboot application containers   |
| `kamal proxy logs -f`           | Tail reverse proxy logs         |
| `kamal accessory details`       | Inspect managed accessories     |
| `kamal accessory logs redis -f` | Tail Redis logs, if configured  |
| `kamal audit`                   | View deployment history         |
| `kamal lock status`             | Check deployment lock           |
| `kamal lock release`            | Release a stuck deployment lock |
| `kamal app maintenance`         | Enable maintenance mode         |
| `kamal app live`                | Disable maintenance mode        |
| `kamal help`                    | List available commands         |
| `kamal app exec --help`         | View command-specific options   |

Only release a deployment lock after confirming another deployment isn't running.

## 8. Recommended shortcuts

Add these aliases to `config/deploy.yml` (some may already exist in newer Rails projects):

``` yaml
aliases:
  console: app exec -i --reuse "bin/rails console"
  shell: app exec -i --reuse "bash"
  logs: app logs -f
  ps: app details
  migrate: app exec -p --reuse "bin/rails db:migrate"
```

Developers can then use these much simpler commands:

``` bash
kamal deploy
kamal console
kamal shell
kamal logs
kamal ps
kamal migrate
```

Aliases also support deployment destinations, such as `kamal console -d staging`.

## 9. Capistrano vs. Kamal

| Capistrano / traditional deployment | Kamal                        |
|-------------------------------------|------------------------------|
| `cap production deploy`             | `kamal deploy`               |
| `cap production deploy:rollback`    | `kamal rollback <version>`   |
| `cap production deploy:restart`     | `kamal app boot`             |
| SSH into server                     | `kamal shell`                |
| `bundle exec rails c`               | `kamal console`              |
| `tail -f log/production.log`        | `kamal logs`                 |
| `ps aux`                            | `kamal app details`          |
| Release directories                 | Versioned Docker images      |
| `current` symlink                   | Active application container |
| Shared directories                  | Persistent Docker volumes    |
| Nginx reverse proxy                 | Kamal Proxy                  |
| Deployment hooks                    | `.kamal/hooks/`              |
| `config/deploy.rb`                  | `config/deploy.yml`          |

*The shorter Kamal commands above assume the recommended aliases have been configured.*

## 10. Important differences to remember

- **Containers are disposable.** Don't manually edit application code inside a running container. Changes will disappear when it is replaced.
- **Logs go to stdout/stderr.** Rails should be configured to log to standard output rather than relying on `log/production.log`.
- **Deploy committed code.** Standard Kamal builds use the committed Git revision.
- **Persistent files require volumes.** Don't rely on the container filesystem for uploaded files or other persistent data.
- **Rollbacks don't undo database migrations.** Keep migrations backward-compatible whenever possible.
- **Database migrations depend on your configuration.** Many Rails Docker entrypoints automatically run `db:prepare` during startup.
- **Check your environment.** Always confirm which destination you're targeting before running destructive Rails commands.
- **Avoid sharing `kamal config` output.** It can contain resolved secrets.

------------------------------------------------------------------------

**Official documentation:** [kamal-deploy.org](https://kamal-deploy.org/docs/installation/)

Destination names, worker roles, accessories and migration behavior are examples and may differ across services. Check command availability against your installed Kamal version.

Standardize the aliases in section 8 across Rails services and save this cheat sheet as `docs/kamal.md` in each repository so developers can use the same commands regardless of which service they're working on.
