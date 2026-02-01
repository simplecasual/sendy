# Quick reference
This is the unofficial Sendy docker repository.

<a href="https://sendy.co/?ref=Hcurv" title=""><img src="https://sendy.co/images/banners/728x90_var2.jpg" alt="Check out Sendy, a self hosted newsletter app that lets you send emails 100x cheaper via Amazon SES." width="728" height="90"/></a>

* Maintained by: [simplecasual/sendy](https://github.com/simplecasual/sendy)

* Where to get help: [the Sendy Troubleshooting & Support Guide](https://sendy.co/troubleshooting), [the Sendy Community Forums](https://sendy.co/forum)

* License Required: [Purchasing details](https://sendy.co/?ref=Hcurv)


# Quick reference (cont.)
* Where to file docker-related issues: [https://github.com/simplecasual/sendy/issues](https://github.com/simplecasual/sendy/issues)

* Where to file application issues: see [the Sendy Troubleshooting & Support Guide](https://sendy.co/troubleshooting)

# What is Sendy?
Sendy is a self-hosted email newsletter application that lets you send trackable emails via [Amazon Simple Email Service (SES)](http://aws.amazon.com/ses/). This makes it possible for you to send authenticated bulk emails at an insanely low price without sacrificing deliverability.

For more information and related downloads for Sendy Server and other products, please visit [Sendy.co](https://sendy.co/?ref=Hcurv).

<a href="https://sendy.co/?ref=Hcurv" title=""><img src="https://sendy.co/images/banners/125x125_var2.jpg" alt="Check out Sendy, a self hosted newsletter app that lets you send emails 100x cheaper via Amazon SES." width="125" height="125"/></a>

# Stack

| Component | Version |
|-----------|---------|
| Sendy | 6.1.3 |
| PHP | 8.3 (Apache) |
| MySQL | 8.0 |
| HAProxy | 2.1 (Alpine) |

# How to use this image
Starting a Sendy instance is simple.

## Pull from GHCR
Images are published to GitHub Container Registry (GHCR).

```console
$ docker pull ghcr.io/simplecasual/sendy:latest
# or pinned:
$ docker pull ghcr.io/simplecasual/sendy:v6.1.3
```

If the package is private, authenticate first:

```console
$ docker login ghcr.io
```

```console
$ docker run -d \
  --name sendy \
  -e SENDY_FQDN=campaigns.example.com \
  -e MYSQL_HOST=db_sendy \
  -e MYSQL_PASSWORD=db_password \
  ghcr.io/simplecasual/sendy:latest
```
... where `sendy` is the name you want to assign to your container, `campaigns.example.com` is your FQDN of Sendy server, `db_sendy` is your database server instance, and `db_password` is the database user's password.

## Environment Variables
### `SENDY_PROTOCOL` (Optional)
HTTP protocol used in Sendy APP_PATH (`http` or `https`). Default: `http`
### `SENDY_FQDN` (required)
The fully qualified domain name of your Sendy installation. This must match the FQDN associated with your license. You can [purchase a license here](https://sendy.co/?ref=Hcurv).
### `MYSQL_HOST` (required)
The MySQL server hosting your Sendy database.
### `MYSQL_DATABASE` (optional)
The Sendy database name. Default: `sendy`.
### `MYSQL_USER` (optional)
Database user. Default: `sendy`.
### `MYSQL_PASSWORD` (required)
Database user's password. Not recommended for sensitive data! (see: Docker Secrets)
### `SENDY_DB_PORT` (optional)
Database port. Default: `3306`.

## Docker Secrets
As an alternative to passing sensitive information via environment variables, `_FILE` may be appended to the previously listed environment variables, causing the initialization script to load the values for those variables from files present in the container. In particular, this can be used to load passwords from Docker secrets stored in /run/secrets/\<secret_name> files.

For example:

```console
$ docker run -d --name sendy -e MYSQL_PASSWORD_FILE=/run/secrets/db_password ghcr.io/simplecasual/sendy:latest
```

## Using `Dockerfile`
Pretty minimalistic `Dockerfile` as everything you need is already bundled. Just provide environment variables or environment file.

```dockerfile
FROM php:8.3-apache

# ... additional apache/php configurations here ...
# e.g. copy your SSL Certificate and apache configurations if not using a load balancer.
```

### Build
```console
$ docker build -t sendy:latest --target sendy -f ./Dockerfile .
```

### Build with XDEBUG
```console
$ docker build -t sendy:debug-latest --target debug -f ./Dockerfile .
```

### Start a Sendy instance
The following starts an instance specifying an environment file.

```console
$ docker run -d --name sendy --env-file sendy.env -p 80:80 ghcr.io/simplecasual/sendy:latest
```

### Sample environment file
```ini
SENDY_PROTOCOL=https
SENDY_FQDN=campaigns.example.com
MYSQL_HOST=db_sendy
MYSQL_DATABASE=sendy
MYSQL_USER=sendy
MYSQL_PASSWORD_FILE=/run/secrets/db_password
```

## Using Docker Compose
Starts an HAProxy load balancer instance for SSL termination, a Sendy instance and a MySQL database instance with mounted volume for persisted data between restarts. Also uses Docker Secrets to avoid exposing sensitive data via 'inspect'. These commands use Docker Compose v2 (`docker compose`); if your install still uses v1, replace with `docker-compose`.

```yaml
# Volumes for persisted data.
volumes:
  data_sendy:
    labels:
      co.sendy.description: "Data volume for Sendy Database."

# Secret files so they're not exposed via 'docker inspect'
secrets:
  db_password:
    file: secrets/db_password
  db_root_password:
    file: secrets/db_root_password

services:
  # Database: MySQL
  db_sendy:
    hostname: db_sendy
    container_name: db_sendy
    image: mysql:8.0
    env_file:
      - sendy.env
    environment:
      MYSQL_ROOT_PASSWORD_FILE: /run/secrets/db_root_password
    secrets:
      - db_root_password
      - db_password
    volumes:
      - data_sendy:/var/lib/mysql

  # WebApp: Apache2+PHP+Sendy
  sendy:
    hostname: sendy
    container_name: sendy
    depends_on:
      - db_sendy
    image: ghcr.io/simplecasual/sendy:latest
    # Optional: build locally instead of pulling from GHCR
    # build:
    #   context: .
    #   # Uncomment to enable XDEBUG build
    #   # target: debug
    env_file:
      - sendy.env
    secrets:
      - db_password
    ports:
      - 8080:80

  # Load Balancer: HAProxy
  load-balancer:
    hostname: lb_sendy
    container_name: lb_sendy
    image: lb_sendy
    build:
      context: .
      dockerfile: haproxy/Dockerfile
    env_file:
      - sendy.env
    ports:
      - 80:80
      - 443:443
```

### Start the services
```console
$ docker compose up -d
```
### Stop the services
```console
$ docker compose down
```

## Setup

1. Create secret files:
    ```console
    $ echo "your_db_password" > secrets/db_password
    $ echo "your_root_password" > secrets/db_root_password
    ```

2. Create your environment file from the example:
    ```console
    $ cp sendy.env.example sendy.env
    ```

3. Edit `sendy.env` and set `SENDY_FQDN` to match your Sendy license domain.

4. Start services:
    ```console
    $ docker compose up -d
    ```

# Crontab Support
Crontab is installed and configured with the following jobs.

## Scheduled Campaigns
Schedule your marketing campaigns to send at specific times in the future. This job executes every 5 minutes to determine if any campaigns should be started.

## Autoresponders
Set up autoresponders to incoming emails. This job executes every 1 minute to determine if any emails require an autoresponse.

## Import Lists
Import list of contacts in CSV files. This job executes every 1 minute to determine if any Import List jobs have been created and initiate CSV file import if needed.

# Shoutouts
## Brad Touesnard
Please read Brad Touesnard's article [How to Create Your Own SSL Certificate Authority for Local HTTPS Development](https://deliciousbrains.com/ssl-certificate-authority-for-local-https-development/) which inspired the `generateSSLCerticate.sh` script used in this project.

# License

Please [see license](https://raw.githubusercontent.com/bubbajames-docker/sendy/master/LICENSE) in repository

As with all Docker images, these likely also contain other software that may be under other licenses (such as Bash, etc from the base distribution, along with any direct or indirect dependencies of the primary software being contained).

As for any pre-built image usage, it is the image user's responsibility to ensure that any use of this image complies with any relevant licenses for all software contained within.
