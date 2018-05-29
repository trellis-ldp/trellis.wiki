
The easiest way to install Trellis is to use the pre-built installers described on the [project download page](https://www.trellisldp.org/download.html).

This page describes the steps for installing Trellis manually.

### Installing as a system service

To install Trellis as a [`systemd`](https://en.wikipedia.org/wiki/Systemd) service on linux,
follow the steps below. `systemd` is used by linux distributions such as CentOS/RHEL 7+ and Ubuntu 15+.

1. Move the unpacked Trellis directory to a location such as `/opt/trellis`.
   If you choose a different location, please update the `./etc/trellis.service` script.

2. Edit the `./etc/environment` file as desired (optional).

3. Edit the `./etc/config.yml` file as desired (optional).

4. Create a trellis user:

```bash
$ sudo useradd -r trellis -s /sbin/nologin
```

5. Create data directories. A different location can be used, but then please update
   the `./etc/config.yml` file.

```bash
$ sudo mkdir /var/lib/trellis
$ sudo chown trellis.trellis /var/lib/trellis
```

6. Install the systemd file:

```bash
$ sudo ln -s /opt/trellis/etc/trellis.service /etc/systemd/system/trellis.service
```

7. Reload systemd to see the changes

```bash
$ sudo systemctl daemon-reload
```

8. Start the trellis service

```bash
$ sudo systemctl start trellis
```

### Running from the command line

For testing, it may be desirable to run Trellis directly from the command line. After unpacking either the [ZIP or TAR archive](https://www.trellisldp.org/download.html) and adjusting the [configuration file](https://github.com/trellis-ldp/trellis/wiki/Configuration-Guide) in `./etc/config.yml`, run the following command:

```
$ ./bin/trellis server ./etc/config.yml
```

On Windows systems, use the `./bin/trellis.bat` executable.

### Check that Trellis is running

To check that trellis is running, check the URL: `http://localhost:8080`

Application health checks are available at `http://localhost:8081/healthcheck`