# Lab 2 - Linux Administration and Deploying a Web App to EC2

I deployed a small web app to an EC2 instance with a script.
systemd runs the app, and it comes back by itself after a reboot.

## Deployment steps

`scripts/deploy-web.sh` does these steps in order:

1. Installs python3 with dnf.
2. Creates the service user `acs730web` if it does not exist.
3. Creates `/opt/acs730-web` and writes `index.html` into it.
4. Changes the owner of `/opt/acs730-web` to `acs730web`.
5. Copies `acs730-web.service` to `/etc/systemd/system/` and runs `systemctl daemon-reload`.
6. Enables and restarts the `acs730-web` service.
7. Checks the page with `curl http://localhost/`.

The script is safe to run more than once. The `if ! id -u` check skips `useradd` when the user already exists.

## systemctl start vs enable

`systemctl start` runs the service now, but `systemctl enable` makes it start automatically at every boot.

## Security group rules

- SSH (port 22) is allowed only from my workstation's IP with /32. SSH is admin access, so only one host should reach it.
- HTTP (port 80) is open to 0.0.0.0/0. The web page is for everyone, so the whole internet needs to reach it.

Least privilege means each port is open only to the people who need it.

## Users

- `acs730admin` is my own admin user with sudo. My actions are linked to me, not to the shared `ec2-user`.
- The app runs as `acs730web`. This user has no sudo, no home and no login shell.
- The app does not run as root. If someone finds a bug in the web server, they only get a user with very few rights.
- Port 80 normally needs root. `AmbientCapabilities=CAP_NET_BIND_SERVICE` gives the app only this one right.

## Evidence

- `evidence/security-group-rules.json` - the security group rules
- `evidence/service-before-reboot.txt` - the service before the reboot
- `evidence/service-after-reboot.txt` - the service after the reboot
- `evidence/http-after-reboot.txt` - the web page after the reboot

## Troubleshooting

- SSH to the web server hung. The workstation got a new IP after the lab session restarted, but the security group still had the old IP. I added a rule for the new IP and removed the old one.
- `sudo -n true` failed for `acs730admin` with "a password is required". The `wheel` group needed a password for sudo on this AMI. I added `/etc/sudoers.d/90-wheel-nopasswd` with `%wheel ALL=(ALL) NOPASSWD: ALL` and checked it with `sudo visudo -c`.

## Experiments

### Experiment 1: start without enable

Prediction: After `systemctl disable` and a reboot, the service will not start, so curl will fail.

Result: <what you saw>

Explanation: `disable` removes the service from the boot process. The service was still running before the reboot, but after the reboot nothing started it. `systemctl status` showed the service as disabled and inactive. I ran `systemctl enable` again after the test.

### Experiment 2: drop the capability

Prediction: Without `AmbientCapabilities`, the service will fail with a permission error, because a normal user cannot use port 80.

Result: <what you saw>

Explanation: Ports below 1024 normally need root. This is why web servers used to start as root. The capability gives only the right to use a low port, so the app does not need root. I put the line back after the test.
