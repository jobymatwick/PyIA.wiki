Sections: [**Configuration**](#configuration) - [Environment
Variables](#environment-variables), [Config File](#config-file), [Securing
Credentials](#securing-credentials); [**Usage**](#usage) - [VPN
Connection](#vpn-connection), [Connection Status](#connection-status), [Listing
Regions](#listing-regions);

---

## Configuration
Configuration options can be set via CLI flags, environment variables, or a
config file. Options set via CLI flags override those set with environment
variables and the config file, and environment variables override only the
config file.

A table of the available configuration options is shown below.

| Option Name            | Flag | Description                                                                                       | Default | Required |
|------------------------|------|---------------------------------------------------------------------------------------------------|---------|----------|
| `config`               | `-c` | Path to config file                                                                               | None    | False    |
| `username`             | `-u` | PIA username                                                                                      | None    | **True** |
| `password`             | `-p` | PIA password                                                                                      | None    | **True** |
| `region`               | `-r` | Server region ID                                                                                  | None    | **True** |
| `port_forward`         | `-P` | Enable port forwarding for the VPN connection                                                     | False   | False    |
| `port_forward_command` | `-q` | Command to run if the forwarded port changes. `{{PORT}}` will be replaced with the forwarded port | None    | False    |
| `log_level`            | `-L` | Application log level (critical, error, warning, info, or debug)                                  | `info`  | False    |

### Environment Variables
Environment variable names are composed of the option name from above in all
capitals prepended by `PYIA_`. For example, to set the username option, the
variable `PYIA_USERNAME` must be set.

### Config File
The config file should be in yaml format. Each of the option names in the table
above are used as keys. Only the configuration options you would like to set are
required in the file, omitted options will take on the default value. A sample
config file can be found
[here](https://github.com/jobymatwick/PyIA/blob/main/config-template.yml).

### Securing Credentials
While there are command line flags for the PIA username and password, it is
recommended that these be set via environment variables or a config file with
proper permissions (ie. `chmod 600 config.yml`). This so that your credentials
are not visible in the list of processes while the application runs.

## Usage
The app is run by running `pyia.py` with the Python interpreter. If installed in
a venv, the Python binary from the venv's `bin/` directory should be used (i.e.
`./bin/python3 pyia.py`)

### VPN Connection
Running the app with no arguments or some of those listed in the table above is
how the VPN connection is started and maintained. If the connection is
successfully started or refreshed, the app will return a exit code of `0`,
otherwise, a non-zero exit code will be returned.

### Connection Status
The status of the VPN connection can be checked with the `-s` or `--status`
flags. This will tell you whether or not the VPN connection is active and
working, and the time since the connection was last refreshed. Useful to make
sure the app is successfully being run on a
[timer](https://https://github.com/jobymatwick/PyIA/wiki/Setup#periodic-scheduling).

### Listing Regions
A list of PIA server regions including their names, IDs, and whether or not they
support port forwarding can be found with the `-l` or `--list-regions` flag.
