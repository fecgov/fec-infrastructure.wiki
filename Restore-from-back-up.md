
1) Create backup- You need to create a backup in the AWS govlcoud console go to RDS, then snapshots, choose the DB you want a snapshot. (You can't use the automated snapshots for this because if the DB is being destroyed, the automated snapshots will be destroyed too.)

2) Look at the details of the snapshot you want to use to find `DB Snapshot Name`

3) In the terraform config set `snapshot_identifier` to the `DB Snapshot Name`

4) Review and merge pull request