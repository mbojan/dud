---
weight: 3
title: Remotes
---
# Remotes

A remote is a copy of the Dud cache kept somewhere else, such as a cloud bucket
or a shared drive. `dud push` uploads committed artifacts to a remote,
`dud fetch` downloads them to the local cache, and `dud pull` does a fetch
followed by a checkout.

This page covers how to set up one or more remotes and how to choose which
rclone configuration Dud uses. For a hands-on introduction, see [Getting
Started]({{< ref "getting_started.md" >}}).

## How Dud uses rclone

Dud delegates all remote storage to [rclone](https://rclone.org), so two
configuration files are involved:

* The **rclone config** defines the storage: its type, address, and credentials.
  You usually create it with `rclone config`.
* The **Dud config** says where in that storage the cache lives, and gives that
  place a name.

For example, this Dud config declares a remote and makes it the default:

```yaml
# .dud/config.yaml
remotes:
  s3: s3:dud-cache
remote: s3
```

In `s3: s3:dud-cache`, the first `s3` is the name you use with Dud. The rest,
`s3:dud-cache`, is an [rclone remote
path](https://rclone.org/docs/#syntax-of-remote-paths): the remote called `s3`
in the rclone config, and the bucket `dud-cache` in it. The two names don't have
to match. If you share the project with others, the rclone name matters to them
too; see [Do we need the same remote names in
rclone?]({{< ref "use_cases.md#do-we-need-the-same-remote-names-in-rclone" >}})

## Setting up a remote

First, define the storage in the project's rclone config. This starts an
interactive session:

    $ rclone --config .dud/rclone.conf config

Then declare the remote in Dud and make it the default. This assumes you named
the rclone remote `s3`:

    $ dud config set remotes.s3 s3:dud-cache
    $ dud config set remote s3

Now you can upload your committed artifacts:

    $ dud push

If you'd rather keep the rclone config outside the project, see [Choosing the
rclone config](#choosing-the-rclone-config).

## Using several remotes

You might keep a bucket for collaborators and a mirror on a local server. Declare
each one under `remotes`, and name the default with `remote`:

```yaml
# .dud/config.yaml
remotes:
  s3: s3:dud-cache
  nas: nas:/srv/dud/cache
remote: s3
```

`dud push`, `dud fetch`, and `dud pull` use the default remote unless told
otherwise. To use another one, pass its name as the first argument or with the
`--remote` (`-r`) flag:

    $ dud push                         # all stages, default remote
    $ dud push nas                     # all stages, to 'nas'
    $ dud push nas my_stage.yaml       # one stage and its upstream stages
    $ dud pull --remote nas            # same choice, using the flag

The first argument is treated as a remote only if it is the name of a configured
remote. Otherwise it is a stage file. If a stage file and a remote have the same
name, the remote wins; use the flag to choose the remote explicitly, and then
every argument is a stage file.

A name given with the flag must be declared under `remotes`:

    $ dud push --remote nsa
    Error: unknown remote 'nsa'; add it under 'remotes' in the config

Remote names are case-insensitive and may not contain dots.

For a complete example with a backup remote, see [A main remote and
a mirror]({{< ref "use_cases.md#a-main-remote-and-a-mirror" >}}).

### Using an rclone path directly

If you only need one remote, you can skip `remotes` and set `remote` to an
rclone remote path:

```yaml
# .dud/config.yaml
remote: s3:dud-cache
```

Projects configured this way before named remotes existed keep working unchanged.

## Choosing the rclone config

Dud picks the rclone config file in this order:

1. The file named by `rclone_config` in the Dud config, if that key is set.
2. `.dud/rclone.conf`, if it exists.
3. Rclone's own default: the `RCLONE_CONFIG` environment variable, then rclone's
   standard location, such as `~/.config/rclone/rclone.conf`.

`dud init` always creates `.dud/rclone.conf`, so a new project uses that file
even if you have already configured rclone elsewhere. To share one rclone config
between projects, set `rclone_config` in your user-level Dud config:

    $ dud config set --user rclone_config '~/.config/rclone/rclone.conf'

A leading `~` is expanded to your home directory. Relative paths start at the
project root.

To skip the project's file and let rclone find its own config, set the key to an
empty value:

    $ dud config set rclone_config ''

{{< hint warning >}}
**Keep credentials out of source control.** Rclone configs often contain tokens
or passwords, and Git does not ignore `.dud/rclone.conf` by default. If yours
holds credentials, add it to your `.gitignore` or keep the config outside the
project with `rclone_config`.
{{< /hint >}}

## Configuration reference

Dud reads two config files. Settings in the project file override those in the
user file.

| File | Location |
|---|---|
| Project | `.dud/config.yaml` |
| User | `$XDG_CONFIG_HOME/dud/config.yaml`, or `~/.config/dud/config.yaml` if `XDG_CONFIG_HOME` is not set |

| Key | Meaning | Default |
|---|---|---|
| `cache` | Location of the local cache | `.dud/cache` |
| `remote` | The default remote: a name from `remotes`, or an rclone remote path | none |
| `remotes` | Map of remote names to rclone remote paths | none |
| `rclone_config` | Path to the rclone config file | see [Choosing the rclone config](#choosing-the-rclone-config) |

The `remotes` maps from both files are combined, so you can declare a remote once
in your user config and use it in every project. If both files declare the same
name, the project's entry is used.

You can edit these files by hand or use `dud config`:

    $ dud config set remotes.nas nas:/srv/dud/cache  # add or change a remote
    $ dud config get remotes.nas                     # print one remote
    $ dud config set --user remote nas               # change the user file
    $ dud config path --user                         # print its location

`dud config get` prints the combined setting from both files. `dud config set`
changes the project file unless you pass `--user`. It rewrites the whole file,
which removes any comments in it.

To remove a remote, delete its line from the file.
