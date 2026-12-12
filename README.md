# fauxmo on carrot

Lets Alexa turn the screen attached to `carrot` on and off.

[fauxmo](https://github.com/n8henrie/fauxmo) pretends to be a Belkin WeMo smart
plug on the local network. Alexa finds it with "Alexa, discover devices" and
then treats it like any other switch. Here a single device called **fire** runs
`wlr-randr` to switch carrot's HDMI output, so "Alexa, turn off fire" blanks the
screen and "Alexa, turn on fire" brings it back.

This repo is an Ansible playbook that installs and configures all of that on
`carrot`. Nothing needs setting up by hand on the host.

## Layout

| Path | Purpose |
| --- | --- |
| `playbook.yml` | The playbook. All settings, including the device list, are in its `vars`. |
| `inventory.ini` | Inventory: the `fauxmo` group containing `carrot`, logged in as `steve`. |
| `ansible.cfg` | Points Ansible at `inventory.ini`. |
| `templates/config.json.j2` | fauxmo config, generated from `fauxmo_devices`. |
| `templates/fauxmo.service.j2` | systemd unit that runs fauxmo as `steve`. |
| `files/fauxmo-display` | Helper script that switches or reports on a Wayland output. |

## Deploying

Needs Ansible on your machine and SSH access to `carrot` with sudo.

    ansible-playbook playbook.yml --check --diff   # preview the changes
    ansible-playbook playbook.yml                  # apply (add -K if sudo needs a password)

It's safe to re-run: a second run reports no changes. The service is only
restarted when its config, unit file or fauxmo version changes.

### What gets installed on carrot

- the apt packages `python3-venv` and `wlr-randr`
- a virtualenv at `/opt/fauxmo` with `fauxmo==0.8.0` from PyPI. It is built on
  the host and not stored in git.
- `/usr/local/bin/fauxmo-display`
- `/etc/fauxmo/config.json`
- `fauxmo.service`, enabled and started

## Configuration

Change the variables at the top of `playbook.yml` and re-run the playbook.

| Variable | Default | Meaning |
| --- | --- | --- |
| `fauxmo_version` | `0.8.0` | fauxmo release to install from PyPI |
| `fauxmo_user` | `steve` | User the service runs as. It must own the desktop session. |
| `fauxmo_venv` | `/opt/fauxmo` | Virtualenv location |
| `fauxmo_config_dir` | `/etc/fauxmo` | Config location |
| `fauxmo_ip_address` | `auto` | Address fauxmo advertises to Alexa |
| `fauxmo_wayland_display` | `wayland-0` | Wayland socket in `/run/user/<uid>` |
| `fauxmo_verbosity` | `-v` | fauxmo log level. Use `-vvv` for debugging. |
| `fauxmo_devices` | `fire` | Devices for fauxmo's `CommandLinePlugin` |

To add a device, add another entry to `fauxmo_devices`. Give it a unique
`port`, then ask Alexa to discover devices again.

## Screen control

`fauxmo-display on|off|state OUTPUT` wraps `wlr-randr`. `state` exits 0 when
the output is on, which is how fauxmo reports state to Alexa.

`state` only looks at the named output. labwc adds an enabled headless
`NOOP-1` output whenever every real output is off. A plain
`wlr-randr | grep "Enabled: yes"` therefore always matches, Alexa sees the
device stay on after "turn off", and it reports that the device has a problem.

The service runs outside the desktop session, so the unit sets
`XDG_RUNTIME_DIR` and `WAYLAND_DISPLAY` to let `wlr-randr` reach the
compositor. Someone must be logged in to the desktop for this to work.

## Troubleshooting

    ssh carrot journalctl -u fauxmo -f                        # watch requests from Alexa
    ansible-playbook playbook.yml -e fauxmo_verbosity=-vvv    # redeploy with debug logging

- **Alexa can't find the device:** carrot and the Echo must be on the same
  network, with UDP 1900 (SSDP discovery) and the device's TCP port allowed.
- **Alexa says the device isn't responding:** check that
  `fauxmo-display state HDMI-A-1` gives the right exit code on carrot. Run it
  as `steve` with `XDG_RUNTIME_DIR` and `WAYLAND_DISPLAY` set to the same
  values as the unit.
- **The commands do nothing:** check the socket name with
  `ls /run/user/$(id -u)` while logged in to the desktop, and set
  `fauxmo_wayland_display` to match.
