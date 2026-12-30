## Concepts

### Artifact

An Artifact is a file or directory that is tracked by Dud. Artifacts are usually
stored in the Cache, but it isn't strictly necessary.

### Stage

A Stage is a group of Artifacts, or an operation that consumes and/or produces
a group of Artifacts. Stages are defined by the user in YAML files and should
be tracked with source control. The Stage YAML file format is described in
[`dud stage --help`]({{<ref "cli/dud_stage">}}).

### Index

The Index is the comprehensive group of Stages in a project. It is stored in
a plain text file at `.dud/index`. The Index forms a dependency graph of Stages,
enabling the user to define data pipelines.

### Cache

The Cache is a local directory where Dud stores and versions the contents of
Artifacts. The Cache is content-addressed, which (among other things)
facilitates storing all versions of all Artifacts without conflicts or
duplication.

### Remote

A Remote is a copy of the Cache in another location, such as cloud storage. It
is used to back up Artifacts and share them with others. A project can have
several named Remotes, one of which is the default. Dud uses
[rclone](https://rclone.org) to transfer data to and from Remotes. See
[Remotes]({{< ref "remotes.md" >}}).

### Configuration

Dud's settings, such as the location of the Cache and the available Remotes, are
stored in YAML files. Each project has its own file at `.dud/config.yaml`, which
overrides the user-level file at `~/.config/dud/config.yaml`. See the
[configuration reference]({{< ref "remotes.md#configuration-reference" >}}).
