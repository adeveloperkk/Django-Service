# Django-Service (Corevai)

Django project service setup instructions for running the **Corevai** project using **Gunicorn** + **systemd**.

This README contains step-by-step commands and the `systemd` unit file required to run your Django app as a service so it automatically starts on boot and can be managed with `systemctl`.

---

## Prerequisites

- A Linux server (Ubuntu/Debian or similar) with `systemd`.
- Your Django project located at `/home/adeveloperkk/Corevai`.
- A Python virtual environment inside the project at `/home/adeveloperkk/Corevai/envkk`.
- `gunicorn` installed in the virtual environment (instructions below).
- The system user that will run the service: `adeveloperkk` (adjust if different).

---

## Quick overview (what we'll do)

1. Activate virtualenv and install `gunicorn`.
2. Run Gunicorn manually to test.
3. Create a `systemd` unit file (`/etc/systemd/system/corevai.service`).
4. Reload systemd, start and enable the service.
5. Fix ownership/permissions for SQLite (if using SQLite).
6. Restart the service and check logs.

---

## Step-by-step instructions

### 1. Activate your virtual environment and install gunicorn

```bash
cd ~/Corevai
source envkk/bin/activate
pip install gunicorn
```

> Note: If `pip install` fails because your environment is managed by the OS, ensure you are inside the virtualenv (prompt will show `(envkk)`), or install into the virtualenv explicitly using the venv's pip: `/home/adeveloperkk/Corevai/envkk/bin/pip install gunicorn`.


### 2. Test running Gunicorn manually

From the project directory with the virtualenv activated run:

```bash
cd ~/Corevai
source envkk/bin/activate
gunicorn --workers 3 --bind 0.0.0.0:8000 corevai.wsgi:application
```

- Visit `http://SERVER_IP:8000/` to verify the app serves correctly.
- Press `Ctrl+C` to stop the test server.


### 3. Create the systemd service file

Create (as root) the file `/etc/systemd/system/corevai.service`:

```bash
sudo nano /etc/systemd/system/corevai.service
```

Paste the following contents into that file:

```ini
[Unit]
Description=Gunicorn service for Django project Corevai
After=network.target

[Service]
User=adeveloperkk
Group=www-data
WorkingDirectory=/home/adeveloperkk/Corevai
ExecStart=/home/adeveloperkk/Corevai/envkk/bin/gunicorn \
          --workers 3 \
          --bind 0.0.0.0:8000 \
          corevai.wsgi:application

Restart=always

[Install]
WantedBy=multi-user.target
```

Notes about fields:
- `User` — the Linux user account that will run Gunicorn (here: `adeveloperkk`).
- `Group` — typically `www-data` or another web group; this affects file permissions.
- `WorkingDirectory` — the root of your Django project.
- `ExecStart` — path to the virtualenv `gunicorn` binary and Gunicorn options.


### 4. Reload systemd and start the service

Run the following commands as root (or via `sudo`):

```bash
sudo systemctl daemon-reexec
sudo systemctl start corevai
sudo systemctl enable corevai
```

Check status:

```bash
sudo systemctl status corevai
```

View logs (follow):

```bash
sudo journalctl -u corevai -f
```


### 5. Give correct ownership & permissions (if using SQLite)

If your Django project uses SQLite (a `db.sqlite3` file), make sure the DB file and the project folder have write permissions for the service user/group. From the project folder run:

```bash
cd /home/adeveloperkk/Corevai
sudo chown adeveloperkk:www-data db.sqlite3
sudo chmod 664 db.sqlite3

# SQLite needs write access to the containing folder too
sudo chown adeveloperkk:www-data /home/adeveloperkk/Corevai
sudo chmod 775 /home/adeveloperkk/Corevai
```

**Important:** If you are using PostgreSQL, MySQL, or another external DB, you do **not** need to change sqlite file permissions — instead ensure your DB server/credentials are correct in `settings.py`.


### 6. Restart Gunicorn (systemd service)

After changing ownership/permissions or updating the unit file, restart the service:

```bash
sudo systemctl restart corevai
sudo systemctl status corevai
sudo journalctl -u corevai -f
```

---

## Useful `systemctl` commands

```bash
# Start service
sudo systemctl start corevai

# Stop service
sudo systemctl stop corevai

# Restart service
sudo systemctl restart corevai

# Enable at boot
sudo systemctl enable corevai

# Disable at boot
sudo systemctl disable corevai

# Check status
sudo systemctl status corevai

# Follow logs
sudo journalctl -u corevai -f

# Reload systemd after editing unit files
sudo systemctl daemon-reload  # or daemon-reexec
```

---

## Troubleshooting tips

- **`Permission denied`**: Make sure the `User` and `Group` in the unit file have permission to read project files and write to the SQLite file (or that DB credentials are correct for external DB).
- **Port in use**: If port `8000` is already taken, change `--bind 0.0.0.0:8000` to another port and update firewall rules accordingly.
- **Gunicorn not found in ExecStart**: Ensure the `ExecStart` path points to the virtualenv `gunicorn` binary: `/home/adeveloperkk/Corevai/envkk/bin/gunicorn`.
- **Changes to unit file not applied**: After editing `/etc/systemd/system/corevai.service` run `sudo systemctl daemon-reload` (or `daemon-reexec`) before restarting.


## Security & Production notes

- Binding Gunicorn directly to `0.0.0.0:8000` exposes the app on that port. In production consider placing a reverse proxy in front (nginx) and binding Gunicorn to a unix socket.
- Use a production-ready process manager configuration and set appropriate `TimeoutStartSec` / `TimeoutStopSec` if needed.

---

## Author / Maintainer

- Created for the Corevai Django project by `adeveloperkk`.

---

If you want, I can also provide an Nginx reverse-proxy example, a socket-based systemd service example, or convert this README into a downloadable `README.md` file.

