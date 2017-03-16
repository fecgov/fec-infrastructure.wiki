1. Create a final backup - You need to create a final backup in the AWS GovCloud console first.  [Follow these steps to create one](http://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_CreateSnapshot.html). You can't use the automated snapshots for this because if the DB is being destroyed, [the automated snapshots will be destroyed too](http://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_DeleteInstance.html).

1. Now go to the Snapshots section in the AWS Console.

1. Look at the details of the snapshot you want to use to find `DB Snapshot Name`

1. In the terraform config set or modify the following:

    1. `snapshot_identifier` to the `DB Snapshot Name`
    1. `lifecycle` to just an empty config: `{}`
    1. comment out the `name` property (C-style block comment syntax): `/* name = "fec" */`

1. Review and merge pull request