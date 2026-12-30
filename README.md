# commit-decorator

Once a day, [a GitHub Actions workflow](.github/workflows/decorate.yml) pushes 1-5 empty commits with messages from [messages.txt](messages.txt) to `main`, to decorate btgellert's contribution graph. No personal token or secret is needed.

- Change the time: edit the `cron` line (UTC). Runs can start late.
- Run it now: Actions → decorate → Run workflow.
- The repo must not be a fork, and `main` must be the default branch.
- GitHub disables schedules in public repos after 60 days without activity. If that happens, re-enable the workflow in the Actions tab.
