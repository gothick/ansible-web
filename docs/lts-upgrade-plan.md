# Next LTS upgrade plan

Written November 2026, to be picked up around the Christmas/New Year break.

## The plan

1. Rebuild the mini PC (klegg) from a fresh image of the current Ubuntu LTS
   (26.04, "Resolute Raccoon"), building it with Ansible from the Mac.
2. Use a local VM to work on upgrading this project. Probably do this on the Mac
   itself: an arm64 guest runs natively on Apple Silicon, and matches a Graviton
   target. See "Local testing" below.
3. Build a brand-new web server on EC2, probably Graviton (arm64). Kick the tyres
   for a while.
4. Swap old for new by repointing DNS. Keep the old image and backups for a few
   months.

## Known problems with the current setup

Found during the November 2026 deprecation review.

- **The mini PC's tooling is too old.** The system `amazon.aws` is 7.2.0 and apt
  `python3-boto3` is 1.34.46. amazon.aws 11.x needs boto3/botocore >= 1.35 on the
  control node (the inventory plugin runs there). Ubuntu 24.04's apt boto3 is stuck
  at 1.34, so use pipx or a venv for Ansible with a current boto3, or a newer
  Ubuntu.
- **amazon.aws is not vendored.** `basicbind.swap_file` and `hifis.toolkit` are
  pinned in `requirements.yml` and live in `ansible_collections/`, but amazon.aws
  isn't, so every machine uses whatever it has installed. Pin it and vendor it once
  the control node can run it.
- **`tags` -> `ec2_tags`.** The inventories use
  `(ec2_tags | default(tags)).env` so they work on both old and new amazon.aws.
  `ec2_tags` needs amazon.aws >= 11.2.0, and the old `tags` variable is removed
  "in a release after 2026-12-01". Once every control node has 11.2.0 or later,
  drop the fallback. The plugin warns about `tags` on every run regardless
  (an unconditional `display.deprecated` in amazon.aws 11.4.0).
- **Target-side boto3.** The `ansible_node` role installs apt `python3-boto3`,
  which amazon.aws 11.x warns is too old (< 1.35). Check whether that is still
  only a warning on the new server (a newer Ubuntu may ship a new enough boto3).
- **Python interpreter discovery** warns for the host. Set
  `ansible_python_interpreter: auto_silent` or an explicit path.

## Roles to review (newer upstream releases, from the November 2026 scan)

Fact-injection (`INJECT_FACTS_AS_VARS`, removed in ansible-core 2.24) is fixed
upstream in newer releases of these. Check each changelog for breaking changes
before bumping.

| Role | Pinned | Latest seen |
|---|---|---|
| geerlingguy.php | 6.0.0 | 6.1.0 |
| geerlingguy.apache | 4.0.0 | 4.2.1 |
| geerlingguy.certbot | 5.2.0 | 5.5.0 |
| geerlingguy.elasticsearch | 5.1.2 | 5.2.0 |
| geerlingguy.redis | 1.9.1 | 2.0.0 (major bump) |
| Oefenweb.fail2ban | v4.0.11 | v4.0.12 |

Not fixed upstream: `arillso.sudoers` 2.3.0 and
`christiangda.amazon_cloudwatch_agent` 2.1.2. The cloudwatch role is the biggest
source of remaining warnings.

`geerlingguy.redis` and `christiangda.amazon_cloudwatch_agent` are vendored in
`roles/` but missing from `requirements.yml`. Add them.

Also: `apt_key` / `apt_repository` deprecations (removed in ansible-core 2.25) in
the yarn, elasticsearch and cloudwatch roles.

## MySQL / PyMySQL

Don't switch `geerlingguy.mysql` to PyMySQL (`mysql_python_package_debian`)
without a plan. MySQLdb treats `localhost` as the local socket, but PyMySQL
connects over TCP, and root is `auth_socket` on MySQL >= 8.0.34, so the role's
user/database tasks would likely fail. The role only writes `socket=` into
`~/.my.cnf` for MySQL >= 8.4. Re-check on the new server's MySQL version.

## Local testing

Vagrant is increasingly awkward on Apple Silicon. Candidates, in order of
preference:

1. [Multipass](https://canonical.com/multipass/docs/latest/reference/command-line-interface/images/):
   real Ubuntu VMs with systemd. Ubuntu 26.04 is available as `26.04`, `resolute`
   or `lts` (`multipass launch 26.04`). Use a static inventory pointing at the VM's IP.
2. Lima / Colima.
3. A throwaway Graviton EC2 instance. This is the highest fidelity, and the only
   way to exercise the real `ec2_*` code paths (metadata facts, EBS snapshots,
   CloudWatch). See `provisioners/ec2.yml`.
4. Vagrant. It works, but the Apple Silicon providers are weak.

Cost: the web server is a hobby, so avoid running two EC2 instances for long. Do
the bulk of the work in Multipass (free), use a small throwaway `t4g` instance for
an afternoon only for the EC2-specific bits, and keep the old/new overlap to the
few days around the DNS cutover (lower the TTL well beforehand). The separate
`www-`/`db-` EBS volumes might be movable to the new instance at cutover rather
than copied (same availability zone required).

Multipass accepts cloud-init at launch, like EC2 user-data:
`multipass launch 26.04 --name web-test --cpus 2 --memory 4G --disk 20G --cloud-init cloud-init.yaml`
A starting point for `cloud-init.yaml` (replace the key):

```yaml
#cloud-config
users:
  - name: ubuntu
    sudo: ALL=(ALL) NOPASSWD:ALL
    shell: /bin/bash
    ssh_authorized_keys:
      - ssh-ed25519 AAAA... you@mac
package_update: true
packages:
  - python3
```

There is no EC2 metadata service in Multipass, so `ec2_metadata_facts` fails and the
EC2-only plays (`cloudwatch`, `install_ec2_snapshot_script`) skip themselves. Test
those on the throwaway EC2 instance.

Docker isn't a good fit for testing the whole playbook: Apache, MySQL, fail2ban,
OpenVPN, iptables, cron and systemd services all need a real init.

## Checklist for the new server

- Pick the arm64 instance type, and check any x86-only binaries or packages.
- Launch the new instance in the same availability zone as the old one (everything
  is in us-east-1), so the `www-`/`db-` EBS volumes can be reattached rather than
  copied. Otherwise snapshot and restore into the new AZ.
- Re-check MySQL version and root auth (see above).
- Re-check PHP version and FPM pool sizing (`pm.max_children` for the WordPress pool).
- Run the full playbook against a fresh VM, then a fresh EC2 instance.

## Jetpack on test copies of the site

If you copy the live database to a test server or VM, **deactivate Jetpack on the
copy before it goes online**. Otherwise the copy shares the live site's Jetpack
connection and can register its own address with WordPress.com. Setting
`WP_ENVIRONMENT_TYPE` to `staging` in the copy's `wp-config.php` should also help
(check Jetpack's current docs before relying on it).

This happened by December 2026: WordPress.com was calling `xmlrpc.php` on
`gothick.org.uk.staging.gothick.org.uk` (a dev hostname, see
`inventories/group_vars/dev/hostname_suffix.yml`). Wildcard DNS sent that to the
live server's default site, whose certificate didn't match, and Jetpack reported
that the SSL certificate could not be verified. The copy-of-the-database cause is
an inference; the fix that worked was deactivating and reactivating Jetpack.

To diagnose, look for Jetpack requests landing on the wrong vhost:
`sudo grep -H 'xmlrpc.php?for=jetpack' /var/log/apache2/*access.log`
