# Learning DVC

A small practice repo for [DVC](https://dvc.org) (Data Version Control): keeping data out of Git while still being able to go back to any version of it.

## What I did here

1. Wrote `my_code.py`, which builds a tiny table and saves it to `data/sample_data.csv`.
2. Ran `dvc init` and told Git to stop tracking `data/`.
3. Added a remote. I used a local folder named `S3` to stand in for a real S3 bucket, so the commands are the same but nothing needs an AWS account.
4. `dvc add data` and `dvc push`, which created `data.dvc` (a small pointer file that Git tracks) and copied the data into the remote.
5. Added rows to the table, pushed again, and checked that I could move between the versions.

There are three versions of the data in the remote, one for each change.

## Commands worth remembering

```bash
dvc init
dvc remote add -d myremote S3
dvc add data            # start tracking, writes data.dvc
dvc status
dvc commit
dvc push                # upload to the remote
dvc pull                # get the data that matches the current data.dvc
```

To go back to an older version of the data: check out the older `data.dvc` with Git, then `dvc pull`.

My step-by-step notes from while I was doing it are in `project_flow.txt`.
