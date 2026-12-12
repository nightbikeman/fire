# fauxmo on carrot

Ansible playbook that installs [fauxmo](https://github.com/n8henrie/fauxmo) on
`carrot` so Alexa can switch the HDMI display ("fire") on and off via `wlr-randr`.

    ansible-playbook playbook.yml            # add -K if sudo needs a password
    ansible-playbook playbook.yml --check --diff

- virtualenv: `/opt/fauxmo` (built on the host, not stored in git)
- config: `/etc/fauxmo/config.json`, generated from `fauxmo_devices` in `playbook.yml`
- `/usr/local/bin/fauxmo-display on|off|state OUTPUT` switches/queries the screen via `wlr-randr`
- service: `fauxmo.service`, runs as `steve`

Logs: `journalctl -u fauxmo -f` (debug: `ansible-playbook playbook.yml -e fauxmo_verbosity=-vvv`)
