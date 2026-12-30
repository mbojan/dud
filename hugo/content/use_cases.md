---
weight: 4
title: Use Cases
---
# Use Cases

This page walks through five common ways to use Dud. Each one starts from an
empty folder and shows every step.

* [Versioning a dataset](#versioning-a-dataset): keep every version of a data
  file, and go back to any of them.
* [Reproducible analysis](#reproducible-analysis): connect data, scripts, and
  results, and re-run only what has changed.
* [Using {targets} for the pipeline](#using-targets-for-the-pipeline): let the
  R package run the steps, and use Dud for the data.
* [Collaborating](#collaborating): share code and data with colleagues.
* [Shared storage setups](#shared-storage-setups): use one cache for several
  projects, and keep a backup on a second remote.

You need [Dud]({{< ref "install/_index.md" >}}) and [Git](https://git-scm.com).
The analysis examples use [R](https://www.r-project.org), but any language works
the same way. The last two use cases also need [rclone](https://rclone.org). If
you are new to Dud, read [Getting Started]({{< ref "getting_started.md" >}})
first.

In the examples, lines that start with `$` are commands, and lines that start
with `#` explain them. We use `ls -F` to show what is in the current folder. It
marks folders with `/` and links with `@`.

## Versioning a dataset

You have a data file that changes from time to time. You want to keep every
version and know which one you used when, without storing the data in Git.

### Track the first version

Create a project and a small dataset:

    # Create the project folder and go into it
    $ mkdir survey && cd survey

    # Start tracking the project with Git
    $ git init --quiet

    # Turn the folder into a Dud project
    $ dud init

```sh
# Create the data file
cat > survey.csv <<EOF
id,age,score
1,34,7
2,29,5
3,41,8
EOF
```

Tell Dud to track the file, and commit it to the cache:

    # Write a stage file that lists survey.csv as an output
    $ dud stage gen -o survey.csv > survey.yaml

    # Add the stage to the project's index
    $ dud stage add survey.yaml
    Added survey.yaml to the index.

    # Move the data to the cache and record its checksum in survey.yaml
    $ dud commit
    committing stage survey.yaml

Then store the stage file in Git, but not the data itself. The tag makes this
version easy to find later:

    # Keep the data itself out of Git
    $ echo '/survey.csv' > .gitignore

    # Select the stage file and the Dud settings for the Git commit
    $ git add .

    # Save them in Git
    $ git commit --quiet -m 'Add survey data'

    # Name this version v1
    $ git tag v1

The folder now contains the following. The `-A` option also shows hidden files:

    # List all files, including hidden ones
    $ ls -AF
    .dud/  .git/  .gitignore  survey.csv@  survey.yaml

### Commit a new version

The `@` shows that `survey.csv` is now a link. It points to a read-only file in
the cache, so you can't overwrite a committed version by accident. To edit the
file, first replace the link with a regular copy:

    # Replace the link with a regular, editable copy of the file
    $ dud checkout --copy survey.yaml
    checking out stage survey.yaml

    # Check that survey.csv is no longer a link
    $ ls -F
    survey.csv  survey.yaml

    # Add a row to the data
    $ echo '4,52,6' >> survey.csv

    # Compare the files with the last committed version
    $ dud status
    survey.yaml   stage definition up-to-date
      survey.csv  modified

If you have received a whole new file instead, delete the link with
`rm survey.csv` and put the new file in its place.

Commit the new version with Dud, and then with Git:

    # Store the new version in the cache and update the checksum
    $ dud commit
    committing stage survey.yaml

    # Save the updated stage file in Git
    $ git commit --quiet -a -m 'Add respondent 4'

    # Name this version v2
    $ git tag v2

Only the checksum in `survey.yaml` has changed in Git. Both versions of the data
are in the cache.

### Go back to an old version

Git brings back the old stage file, and Dud brings back the data it describes.
Dud never overwrites files in your workspace, so remove the current link first:

    # Get the stage file as it was in v1
    $ git checkout --quiet v1

    # Remove the link to the newer data
    $ rm survey.csv

    # Link to the data that the v1 stage file describes
    $ dud checkout
    checking out stage survey.yaml

    # Show the old data, without respondent 4
    $ cat survey.csv
    id,age,score
    1,34,7
    2,29,5
    3,41,8

Before you delete a file, check with `dud status` that it is `up-to-date` or an
`incorrect link`. If it is `modified`, it has changes that aren't in the cache.

Return to the latest version the same way:

    # Return to the branch you were on before
    $ git checkout --quiet -

    # Remove the link to the old data
    $ rm survey.csv

    # Link to the latest data
    $ dud checkout
    checking out stage survey.yaml

    # Show the last row: respondent 4 is back
    $ tail -n 1 survey.csv
    4,52,6

## Reproducible analysis

You clean some raw data and calculate results from it. You want to be sure the
results always match the current data and scripts, without re-running everything
each time.

### Set up the pipeline

    # Create the project folder and go into it
    $ mkdir analysis && cd analysis

    # Start tracking the project with Git
    $ git init --quiet

    # Turn the folder into a Dud project
    $ dud init

The project has a raw data file and two R scripts:

```sh
# Create the raw data
cat > raw.csv <<EOF
group,score
a,5
a,7
a,12
a,NA
b,8
b,9
b,10
EOF

# Create a script that removes rows with missing scores
cat > clean.R <<'EOF'
raw <- read.csv("raw.csv")
clean <- raw[!is.na(raw$score), ]
write.csv(clean, "clean.csv", row.names = FALSE)
EOF

# Create a script that calculates the mean score of each group
cat > model.R <<'EOF'
clean <- read.csv("clean.csv")
result <- aggregate(score ~ group, data = clean, FUN = mean)
write.csv(result, "results.csv", row.names = FALSE)
EOF
```

    # List the files created so far
    $ ls -F
    clean.R  model.R  raw.csv

Each step becomes a stage. The first stage only tracks the raw data. The second
runs `clean.R`:

    # Write a stage that tracks the raw data and has no command to run
    $ dud stage gen -o raw.csv > raw.yaml

    # Write a stage that runs clean.R when the script or the raw data changes
    $ dud stage gen -i clean.R -i raw.csv -o clean.csv \
        -- 'rm -f clean.csv && Rscript clean.R' > clean.yaml

Two details matter here:

* The script is an input, just like the data, so Dud re-runs the stage when
  either one changes.
* The command deletes `clean.csv` before creating it. After a commit,
  `clean.csv` is a read-only link, and R couldn't write to it.

The results are small enough to keep in Git, where you can see how they change.
Write the third stage by hand, with `skip-cache` for its output. Dud then records
the file's checksum but leaves the file itself alone:

```sh
# Write a stage that runs model.R and leaves its output out of the cache
cat > model.yaml <<EOF
command: Rscript model.R
inputs:
  model.R:
  clean.csv:
outputs:
  results.csv:
    skip-cache: true
EOF
```

Each step now has a stage file:

    # List the scripts, data, and stage files
    $ ls -F
    clean.R  clean.yaml  model.R  model.yaml  raw.csv  raw.yaml

Add the stages and run the pipeline. Dud works out the order from the inputs and
outputs:

    # Add all three stages to the project's index
    $ dud stage add raw.yaml clean.yaml model.yaml
    Added raw.yaml to the index.
    Added clean.yaml to the index.
    Added model.yaml to the index.

    # Run the stages that are out-of-date, in the right order
    $ dud run
    nothing to do for stage raw.yaml (definition modified, but no command)
    running stage clean.yaml (upstream stage out-of-date)
    running stage model.yaml (upstream stage out-of-date)

The run created `clean.csv` and `results.csv`:

    # List the files, including the new outputs
    $ ls -F
    clean.csv  clean.yaml  model.yaml  raw.yaml
    clean.R    model.R     raw.csv     results.csv

    # Show the mean score of each group
    $ cat results.csv
    "group","score"
    "a",8
    "b",9

The text in parentheses is the reason for running a stage. If there are several
reasons, Dud shows only one, so your output may differ slightly.

When you are happy with the results, commit them:

    # Store the data in the cache and record all checksums
    $ dud commit
    committing stage raw.yaml
    committing stage clean.yaml
    committing stage model.yaml

    # Keep the two cached data files out of Git
    $ printf '/raw.csv\n/clean.csv\n' > .gitignore

    # Select everything else, including results.csv
    $ git add .

    # Save it in Git
    $ git commit --quiet -m 'Add analysis'

    # See which files are now links to the cache
    $ ls -F
    clean.csv@  clean.yaml  model.yaml  raw.yaml
    clean.R     model.R     raw.csv@    results.csv

The two data files are now links to the cache. `results.csv` is still a regular
file because of `skip-cache`.

### Change a script

Use the median instead of the mean:

    # Replace the mean with the median in the script
    $ sed 's/FUN = mean/FUN = median/' model.R > new.R && mv new.R model.R

    # Re-run only what depends on the script
    $ dud run
    nothing to do for stage raw.yaml (up-to-date)
    nothing to do for stage clean.yaml (up-to-date)
    running stage model.yaml (input out-of-date)

Only the last stage ran, because the cleaned data hasn't changed. Git shows the
effect on the results:

    # Compare the new results with the ones saved in Git
    $ git diff --unified=0 results.csv | tail -n 2
    -"a",8
    +"a",7

    # Record the checksums of the new script and results
    $ dud commit
    committing stage raw.yaml
    committing stage clean.yaml
    committing stage model.yaml

    # Save the script, results, and stage files in Git
    $ git commit --quiet -a -m 'Use the median'

### Change the data

Add an observation to the raw data:

    # Replace the link with a regular, editable copy of the raw data
    $ dud checkout --copy raw.yaml
    checking out stage raw.yaml

    # Add a row to the raw data
    $ echo 'a,3' >> raw.csv

    # Re-run everything that depends on the raw data
    $ dud run
    nothing to do for stage raw.yaml (output out-of-date, but no command)
    running stage clean.yaml (upstream stage out-of-date)
    running stage model.yaml (upstream stage out-of-date)

    # Store the new data in the cache and record all checksums
    $ dud commit
    committing stage raw.yaml
    committing stage clean.yaml
    committing stage model.yaml

    # Save the new results and stage files in Git
    $ git commit --quiet -a -m 'Add an observation'

This time both scripts ran.

{{< hint warning >}}
**Always use `dud run` before `dud commit`.** If you commit changed data first,
Dud considers it up-to-date and doesn't re-run the stages that depend on it.
{{< /hint >}}

To see the pipeline as a picture, use [Graphviz](https://graphviz.org):
`dud graph | dot -Tpng -o pipeline.png`.

## Using {targets} for the pipeline

You already use the R package [{targets}](https://docs.ropensci.org/targets/) to
run your analysis, and you want to version and share its data. You don't need Dud
to run anything then. The two tools split the work:

* **{targets}** decides which steps to run, so you use `tar_make()` and not
  `dud run`.
* **Dud** stores the data. Its stages only list files and have no commands.

There are two ways to do it: store only the [final
output](#version-the-final-output), or the [whole targets
store](#version-the-whole-targets-store). To follow along, install the package
with `install.packages("targets")`.

### Version the final output

Create a project with some raw data and a small pipeline:

    # Create the project folder and go into it
    $ mkdir report && cd report

    # Start tracking the project with Git
    $ git init --quiet

    # Turn the folder into a Dud project
    $ dud init

```sh
# Create the raw data
cat > raw.csv <<EOF
group,score
a,5
a,7
b,8
b,9
EOF

# Create the pipeline
cat > _targets.R <<'EOF'
library(targets)

# Calculate the mean score of each group, as a tibble
summarise_scores <- function(path) {
  raw <- read.csv(path)
  means <- tapply(raw$score, raw$group, mean)
  tibble::tibble(group = names(means), score = as.vector(means))
}

# Save a data frame and return the path of the file
save_csv <- function(data, path) {
  unlink(path)
  write.csv(data, path, row.names = FALSE)
  path
}

list(
  tar_target(raw_file, "raw.csv", format = "file"),
  tar_target(scores, summarise_scores(raw_file)),
  tar_target(output_file, save_csv(scores, "output.csv"), format = "file")
)
EOF
```

Two details connect the pipeline to Dud:

* `format = "file"` tells {targets} to watch the file itself, so it notices when
  `raw.csv` changes.
* `unlink(path)` deletes the old `output.csv` before writing a new one. After
  a commit, `output.csv` is a read-only link, and R couldn't write to it.

Run the pipeline:

    # Run the steps that are out-of-date (progress messages not shown)
    $ Rscript -e 'targets::tar_make()'

    # List the files, including the new output and the targets store
    $ ls -F
    output.csv  raw.csv  _targets/  _targets.R

    # Show the results
    $ cat output.csv
    "group","score"
    "a",6
    "b",8.5

Track the raw data and the output with Dud:

    # Write a stage that tracks the raw data
    $ dud stage gen -o raw.csv > raw.yaml

    # Write a stage that tracks the output
    $ dud stage gen -o output.csv > output.yaml

    # Add both stages to the project's index
    $ dud stage add raw.yaml output.yaml
    Added raw.yaml to the index.
    Added output.yaml to the index.

    # Move both files to the cache and record their checksums
    $ dud commit
    committing stage raw.yaml
    committing stage output.yaml

    # See which files are now links to the cache
    $ ls -F
    output.csv@  output.yaml  raw.csv@  raw.yaml  _targets/  _targets.R

Save the rest in Git. Ignore the `_targets` folder explicitly, because {targets}
sets it up so that Git tracks some of the files in it:

    # Keep the data and the targets store out of Git
    $ printf '/raw.csv\n/output.csv\n/_targets/\n' > .gitignore

    # Select the pipeline, stage files, and Dud settings
    $ git add .

    # Save them in Git
    $ git commit --quiet -m 'Add report'

The links don't confuse {targets}. It looks at the contents of the files, which
haven't changed:

    # List the steps that need to be re-run: none
    $ Rscript -e 'targets::tar_outdated()'
    character(0)

When the data changes, run the pipeline, and then commit with Dud and Git:

    # Replace the link with a regular, editable copy of the raw data
    $ dud checkout --copy raw.yaml
    checking out stage raw.yaml

    # Add a row to the raw data
    $ echo 'a,9' >> raw.csv

    # Re-run the steps that depend on the raw data
    $ Rscript -e 'targets::tar_make()'

    # Show the new results
    $ cat output.csv
    "group","score"
    "a",7
    "b",8.5

    # Store the new versions of both files in the cache
    $ dud commit
    committing stage raw.yaml
    committing stage output.yaml

    # Save the updated stage files in Git
    $ git commit --quiet -a -m 'Add an observation'

Dud doesn't know that `output.csv` depends on `raw.csv`, so it can't warn you
about an old output. If you aren't sure, check that `tar_outdated()` returns
`character(0)` before you commit.

### Version the whole targets store

{targets} keeps the result of every step in the `_targets` folder, called the
store. If you version the store too, a colleague can get all intermediate results
and continue without re-running the steps you have finished.

There is one difference from the other examples. {targets} writes to the files in
its store, so they can't be read-only links. Use the `--copy` option to keep them
as regular files.

Continuing with the same project:

    # Write a stage that tracks the whole store
    $ dud stage gen -o _targets > targets.yaml

    # Add the stage to the project's index
    $ dud stage add targets.yaml
    Added targets.yaml to the index.

    # Store everything in the cache, but leave regular files in the project
    $ dud commit --copy
    committing stage raw.yaml
    committing stage output.yaml
    committing stage targets.yaml

    # Select the new stage file and the updated index
    $ git add .

    # Save them in Git
    $ git commit --quiet -m 'Track the targets store'

To see how this helps, delete all the data, as if you had just cloned the project
on another computer:

    # Delete the store and both data files
    $ rm -r _targets raw.csv output.csv

    # Get everything back from the cache as regular files
    $ dud checkout --copy
    checking out stage raw.yaml
    checking out stage output.yaml
    checking out stage targets.yaml

    # List the steps that need to be re-run: none
    $ Rscript -e 'targets::tar_outdated()'
    character(0)

    # Show an intermediate result without running the pipeline
    $ Rscript -e 'targets::tar_read(scores)'
    # A tibble: 2 × 2
      group score
      <chr> <dbl>
    1 a       7
    2 b       8.5

A colleague would use `dud pull --copy`, which also downloads the data from the
remote; see [Collaborating](#collaborating).

{{< hint warning >}}
**Once Dud tracks the store, always add `--copy`** to `dud commit`,
`dud checkout`, and `dud pull`. Without it, Dud replaces the files in the store
with read-only links, and the next `tar_make()` stops with `Permission denied`.
To repair the store, run `dud checkout --copy targets.yaml`.
{{< /hint >}}

### Which one to choose

| | Only `output.csv` | The whole store |
|---|---|---|
| Others get | The final results, readable by any program | All intermediate results, readable with {targets} |
| To continue your work | They re-run the whole pipeline once | They re-run nothing |
| Disk space | One copy of each version | An extra copy in the project folder |
| New version | Only when the results change | After almost every `tar_make()`, because {targets} also updates its records |
| Dud commands | As usual | Always with `--copy` |

Start with only the output. Add the store when the pipeline takes long enough
that nobody wants to run it twice. In both cases, everyone needs the same R
packages. Before you share a store, keep in mind that it contains every
intermediate result, including any sensitive data in them.

## Collaborating

Ana has an analysis that Ben wants to work on. Git carries the code and stage
files between them, and a remote carries the data.

In this example, everything happens on one computer: a folder stands in for cloud
storage, and a local Git repository stands in for a service like GitHub. With
real services, only the setup differs.

### Set up the shared services

    # Create a folder for the whole example and go into it
    $ mkdir demo && cd demo

    # Create a Git repository that plays the role of GitHub
    $ git init --quiet --bare survey.git

    # Create a folder that plays the role of cloud storage
    $ mkdir storage

    # Tell rclone to call that folder 'storage'
    $ rclone config create storage alias remote "$PWD/storage" > /dev/null

    # List the two shared services
    $ ls -F
    storage/  survey.git/

The last command adds a remote called `storage` to your personal rclone config.
In a real project, Ana and Ben would each run `rclone config` on their own
computer to set up access to the same cloud storage.

### Ana publishes the project

    # Create Ana's project folder and go into it
    $ mkdir ana && cd ana

    # Start tracking the project with Git
    $ git init --quiet

    # Connect it to the shared Git repository
    $ git remote add origin ../survey.git

    # Turn the folder into a Dud project
    $ dud init

```sh
# Create the raw data
cat > raw.csv <<EOF
group,score
a,5
a,7
b,8
b,9
EOF

# Create a script that calculates the mean score of each group
cat > summary.R <<'EOF'
raw <- read.csv("raw.csv")
result <- aggregate(score ~ group, data = raw, FUN = mean)
write.csv(result, "summary.csv", row.names = FALSE)
EOF
```

    # Write a stage that tracks the raw data
    $ dud stage gen -o raw.csv > raw.yaml

    # Write a stage that runs summary.R when the script or the data changes
    $ dud stage gen -i summary.R -i raw.csv -o summary.csv \
        -- 'rm -f summary.csv && Rscript summary.R' > summary.yaml

    # Add both stages to the project's index
    $ dud stage add raw.yaml summary.yaml
    Added raw.yaml to the index.
    Added summary.yaml to the index.

    # Run the script to create summary.csv
    $ dud run
    nothing to do for stage raw.yaml (definition modified, but no command)
    running stage summary.yaml (upstream stage out-of-date)

    # Store both CSV files in the cache; the script is only checksummed
    $ dud commit
    committing stage raw.yaml
    committing stage summary.yaml

    # See which files are now links to the cache
    $ ls -F
    raw.csv@  raw.yaml  summary.csv@  summary.R  summary.yaml

The script is an input of the second stage, but Dud doesn't store it. Dud only
records its checksum, to notice when it changes. The script itself belongs in
Git.

Next, Ana says where the data is stored. The empty `rclone_config` makes Dud use
each person's own rclone config, so no passwords end up in the project:

    # Add a Dud remote: the folder 'survey' in the rclone remote 'storage'
    $ dud config set remotes.main storage:survey

    # Make it the default remote
    $ dud config set remote main

    # Use each person's own rclone config
    $ dud config set rclone_config ''

Finally, she uploads the data and then the code:

    # Upload the data from the cache to the remote
    $ dud push

    # Keep the data files out of Git
    $ printf '/raw.csv\n/summary.csv\n' > .gitignore

    # Select the script, stage files, and Dud settings
    $ git add .

    # Save them in Git
    $ git commit --quiet -m 'Add analysis'

    # Upload them to the shared Git repository
    $ git push --quiet origin HEAD

Run `dud push` before `git push`. Otherwise, others could receive stage files for
data that isn't available yet.

The `.dud` folder belongs in Git, because it holds the project's configuration
and list of stages. The cache inside it is already ignored. If you keep
credentials in `.dud/rclone.conf`, make sure Git ignores that file too; see
[Choosing the rclone config]({{< ref "remotes.md#choosing-the-rclone-config" >}}).

### Ben joins

Ben clones the repository. This gives him the script and the stage files, but not
the data:

    # Go back to the folder that holds the whole example
    $ cd ..

    # Copy the shared repository to Ben's folder
    $ git clone --quiet survey.git ben

    # List the shared services and both people's folders
    $ ls -F
    ana/  ben/  storage/  survey.git/

    # Go into Ben's project
    $ cd ben

    # List what came from Git: no data yet
    $ ls -F
    raw.yaml  summary.R  summary.yaml

He gets the data with one command:

    # Download the data to Ben's cache and link to it
    $ dud pull

    # List the files again: the data has arrived
    $ ls -F
    raw.csv@  raw.yaml  summary.csv@  summary.R  summary.yaml

    # Show Ana's results
    $ cat summary.csv
    "group","score"
    "a",6
    "b",8.5

He has exactly what Ana committed, so there is nothing to re-run:

    # Check whether anything needs to be re-run
    $ dud run
    nothing to do for stage raw.yaml (up-to-date)
    nothing to do for stage summary.yaml (up-to-date)

He changes the script, re-runs it, and publishes the result in the same order as
Ana did:

    # Replace the mean with the maximum in the script
    $ sed 's/FUN = mean/FUN = max/' summary.R > new.R && mv new.R summary.R

    # Re-run the stage that uses the script
    $ dud run
    nothing to do for stage raw.yaml (up-to-date)
    running stage summary.yaml (input out-of-date)

    # Store the new results in the cache and record the checksums
    $ dud commit
    committing stage raw.yaml
    committing stage summary.yaml

    # Upload the new results to the remote
    $ dud push

    # Save the script and stage files in Git
    $ git commit --quiet -a -m 'Report the maximum'

    # Upload them to the shared Git repository
    $ git push --quiet

### Ana gets Ben's changes

    # Go to Ana's project
    $ cd ../ana

    # Get Ben's script and stage files
    $ git pull --quiet origin HEAD

    # See which data files are missing or outdated
    $ dud status
    raw.yaml   stage definition up-to-date
      raw.csv  up-to-date (link)
    summary.yaml   stage definition up-to-date
      summary.R    up-to-date (not cached)
      summary.csv  broken link

`summary.csv` is a broken link because its new version isn't in Ana's cache yet.
She removes the old link and pulls the data:

    # Remove the outdated link
    $ rm summary.csv

    # Download the new data and link to it
    $ dud pull

    # Show Ben's results
    $ cat summary.csv
    "group","score"
    "a",7
    "b",9

When you have finished with the example, remove its rclone remote with
`rclone config delete storage`.

### Do we need the same remote names in rclone?

By default, yes. The project's `.dud/config.yaml` is shared through Git, and it
contains this line:

```yaml
remotes:
  main: storage:survey
```

Here, `storage` is the name of a remote in the rclone config, so everyone needs
one with that name. Only the name has to match. Each person can use their own
credentials and settings behind it.

If Ben has no remote called `storage`, rclone reports:

    CRITICAL: Failed to create file system for "storage:survey":
    didn't find section in config file ("storage")

He sees the same error if the project contains `.dud/rclone.conf` and
`rclone_config` isn't set. Dud then uses the project's file and ignores Ben's own
rclone config. That is why Ana set `rclone_config` to an empty value.

#### If your rclone remote has a different name

Suppose Ben already has this storage in his rclone config, but calls it
`work-s3`. He has three options.

**Add an alias in rclone (recommended).** Ben gives his remote a second name in
his own rclone config. The project doesn't change, and all commands work as
usual:

    # Make 'storage' another name for 'work-s3'
    $ rclone config create storage alias remote work-s3:

**Declare another Dud remote.** Ben adds a remote to his user-level Dud config
and names it in each command:

    # Add a Dud remote called 'ben' for all of Ben's projects
    $ dud config set --user remotes.ben work-s3:survey

    # Download the data from that remote
    $ dud pull ben

He has to choose a name the project doesn't use. A user-level remote called
`main` would have no effect, because the project's config takes precedence. If he
forgets to add `ben`, Dud uses `main`.

**Leave the path out of the project.** The team can agree to share only the name
of the default remote, and remove the `remotes` entry from `.dud/config.yaml`:

```yaml
# .dud/config.yaml
rclone_config: ""
remote: survey-data
```

Everyone then declares that remote for themselves, with whatever rclone name they
use:

    # Say where 'survey-data' is, for this person only
    $ dud config set --user remotes.survey-data work-s3:survey

User-level settings apply to all your projects, so pick a name that is specific to
this one.

{{< hint warning >}}
**With this option, nobody can skip the last step.** If `survey-data` isn't
declared, Dud treats it as a path, and `dud push` copies the data to a local
folder called `survey-data` without an error. To check your setup, run
`dud config get remotes.survey-data`. It should print the path, not `<nil>`.
{{< /hint >}}

Don't solve the problem by changing the name in the project's `.dud/config.yaml`.
Once you commit that change, it stops working for everyone else.

## Shared storage setups

### One cache for several projects

Several of your projects use the same large files. By default, each project has
its own cache and stores its own copy. With a shared cache, each file is stored
once.

Set the cache location in your user-level config:

    # Use one cache folder for all of your projects
    $ dud config set --user cache ~/dud-cache

This applies to all your projects. Data you have already committed stays in the
old location, so set the old cache explicitly in existing projects with
`dud config set cache .dud/cache`.

Now create two projects that track the same file:

    # Create the first project and go into it
    $ mkdir one && cd one

    # Turn the folder into a Dud project
    $ dud init

    # Create a data file with the numbers from 1 to 1000
    $ seq 1 1000 > numbers.txt

    # Write a stage that tracks the file
    $ dud stage gen -o numbers.txt > numbers.yaml

    # Add the stage to the project's index
    $ dud stage add numbers.yaml
    Added numbers.yaml to the index.

    # Move the file to the shared cache
    $ dud commit
    committing stage numbers.yaml

    # Leave the first project
    $ cd ..

    # Create the second project and go into it
    $ mkdir two && cd two

    # Turn the folder into a Dud project
    $ dud init

    # Create the same data file again
    $ seq 1 1000 > numbers.txt

    # Write a stage that tracks the file
    $ dud stage gen -o numbers.txt > numbers.yaml

    # Add the stage to the project's index
    $ dud stage add numbers.yaml
    Added numbers.yaml to the index.

    # Link to the copy that is already in the shared cache
    $ dud commit
    committing stage numbers.yaml

    # Leave the second project
    $ cd ..

Each project has its own link and stage file:

    # List the files in both projects
    $ ls -F one two
    one:
    numbers.txt@  numbers.yaml

    two:
    numbers.txt@  numbers.yaml

The cache contains a single file, and both projects link to it:

    # Count the files in the shared cache
    $ find ~/dud-cache -type f | wc -l
    1

There are two things to know before you use a shared cache:

* **It is meant for one user account.** Dud creates cache folders that only their
  owner can write to, so other people can read the cache but can't reliably
  commit to it. To share data in a team, use a remote, as in
  [Collaborating](#collaborating).
* **Be careful when you delete files from it.** Other projects may still need
  them, and Dud doesn't keep track of which ones do.

### A main remote and a mirror

You keep your data in the cloud, and want a second copy elsewhere in case the
first one is lost. Declare two remotes and make one the default.

In this example, two folders stand in for the storage. The remotes are defined in
the project's own rclone config:

    # Create the project folder and go into it
    $ mkdir numbers && cd numbers

    # Turn the folder into a Dud project
    $ dud init

```sh
# Create two folders that play the role of storage services
mkdir ~/cloud ~/nas

# Define an rclone remote for each folder
cat > .dud/rclone.conf <<EOF
[cloud]
type = alias
remote = $HOME/cloud

[nas]
type = alias
remote = $HOME/nas
EOF
```

    # Add the main remote
    $ dud config set remotes.main cloud:numbers

    # Add the mirror
    $ dud config set remotes.mirror nas:numbers

    # Make the main remote the default
    $ dud config set remote main

Commit some data and push it to both:

    # Create a data file with the numbers from 1 to 1000
    $ seq 1 1000 > numbers.txt

    # Write a stage that tracks the file
    $ dud stage gen -o numbers.txt > numbers.yaml

    # Add the stage to the project's index
    $ dud stage add numbers.yaml
    Added numbers.yaml to the index.

    # Move the file to the cache
    $ dud commit
    committing stage numbers.yaml

    # Upload the data to the main remote
    $ dud push

    # Upload the data to the mirror
    $ dud push mirror

    # List the project's files
    $ ls -F
    numbers.txt@  numbers.yaml

Dud doesn't update the mirror by itself, so run both commands each time.

Now suppose the main remote is lost, and you are on a new computer with only the
project's files. Start from an empty cache, and get the data from the mirror:

    # Simulate losing the main remote and the local file
    $ rm -r ~/cloud/numbers numbers.txt

    # Switch to a new, empty cache
    $ dud config set cache .dud/new-cache

    # List what is left: only the stage file
    $ ls -F
    numbers.yaml

    # Download the data from the mirror and link to it
    $ dud pull mirror

    # Check that the data file is back
    $ ls -F
    numbers.txt@  numbers.yaml

    # Show the last number in the restored file
    $ tail -n 1 numbers.txt
    1000

A normal push then fills the main remote again:

    # Upload the data to the main remote
    $ dud push

For more about configuring remotes, see [Remotes]({{< ref "remotes.md" >}}).
