# fifipet

fifipet is a small command-line program. You give it some places on your disk and a rule about what counts as stale, and it deals with the leftovers for you. It does not guess where to look. It only goes where you send it, and it tells you what it did when it is done, in plain lines you can read at a glance.

Here is why that matters. A disk seldom fills up because of one big thing you remember saving. It fills up because of thousands of little things nobody remembers at all. Work machines, build servers and shared boxes all collect them. Then one day a job stops because there is no room, and someone spends the morning hunting through folders by hand. A regular sweep avoids that morning, and it takes only a few minutes to set up and check for the first time, even on a machine you rarely touch.

## What it is

fifipet is a temp file cleaner written for nodejs. You use it to clean out old scratch data such as build leftovers, partial downloads and stale caches. Its choices can be saved in a config document.

## Install it

Copy the file called `fifipet` to a folder on your path and make it runnable. You can also build it from source, which gives you a single binary. No other step is involved.

## Run it

Always look first:

```bash
fifipet ~/scratch --dry-run
```

Then sweep, leaving anything you want to keep:

```bash
fifipet ~/scratch --older-than 14d --exclude "*.keep"
```

## Options

Write repeat choices into `fifipet.json`. A flag on the command line beats the saved value.

- `--dry-run` shows the plan and deletes nothing.
- `--older-than` sets how old an entry must be, such as `14d`.
- `--exclude` protects names that match a pattern.
- `--batch-size` groups the work; 2048 items is the most per group.
- `--timeout` ends a run after this many seconds, 15 by default.
- `--port` sets the local port, 33533 unless changed.

## Exit codes

| Code | Plain meaning |
|---|---|
| 0 | ok, the sweep went fine |
| 1 | problems found, something could not be deleted |
| 3 | bad input, so fix the command and try again |

## Example output

```
would delete  ~/scratch/video-export.part     2.3 GB
would delete  ~/scratch/unzipped-old/         640 MB
keeping       ~/scratch/notes.keep
total to reclaim: 2.9 GB (dry run)
```

Read that list before you drop the preview flag. If one line makes you pause, add a pattern for it.

## Limitations

fifipet judges by date and name, never by content. It cannot know that a two-month-old archive is your only copy of something. Deleted entries do not go to a trash folder, so treat every real run as final.

It will not squeeze or rotate files that are still wanted, and it will not look beyond the folders you list. Entries held open by another program may refuse to go, and you will see them reported as failures. Close that program and run again.

Be careful with patterns. A broad exclude can protect far more than you meant and leave the disk just as full, while a missing one can remove work you still need. Check the preview again after any change to your saved choices.

Organisations administering shared infrastructure generally establish documented retention expectations before introducing automated removal. Communicating eligibility thresholds prevents colleagues from unknowingly depending upon impermanent locations. Additionally, periodically reconsidering configured directories accommodates reorganisations, decommissioned applications and newly introduced intermediates, ensuring that scheduled maintenance continues reflecting actual operational responsibilities rather than historical assumptions. Retaining generated summaries facilitates subsequent investigation whenever unexpected absences are reported.
