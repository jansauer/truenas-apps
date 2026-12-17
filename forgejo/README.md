# Forgejo

Git version control system for my code.

- https://forgejo.org/
- https://codeberg.org/forgejo/forgejo
- https://codeberg.org/forgejo/-/packages/container/forgejo/versions

## Restore the Actions runner

[runner-config.example.yml](./runner-config.example.yml) is a recovery copy.
The runner reads `/data/runner-config.yml`, mounted from
`/mnt/applications/forgejo/runner/runner-config.yml` on TrueNAS. Deployments
do not copy the example. When changing the live settings, update the example
by hand and leave `uuid` and `token` empty.

1. With Forgejo running and the runner stopped, copy the example to the live
   path on TrueNAS. Set the file owner to `1001:1001` and permissions to `0600`.
   The `runner` and `runner-cache` directories must be writable by that user.
2. In [your Forgejo runner settings](https://forgejo.jansauer.dev/user/settings/actions/runners),
   create a new runner if you lost the original credentials. Fill in `uuid` and
   `token` under `server.connections.jansauer` **only on TrueNAS**. Keep
   `http://app:3000/` as the internal Forgejo URL.
3. Run `make forgejo` from the repository root with the `truenas` Docker
   context. Check that the runner is online with `docker`, `truenas` and
   `node-26` in Forgejo.

All three labels give jobs access to the TrueNAS Docker socket. Only run
trusted workflows on this runner.
