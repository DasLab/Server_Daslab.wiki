Use `ssh` to remotely access the server. Use `-i` to supply the SSH Key: `ssh -i ~/amazon.pem ubuntu@52.33.214.40` (the server IP may differ).

Please edit the following files to make you the new admin

* `config/group.conf`: Add your sunet_id to the ADMIN group. File is space-delimited.
* `config/env.conf`: Change ADMIN_NAME and ADMIN_EMAIL to you.
* `config/oauth.conf`: Change Slack ADMIN_NAME to your Slack ID.

You need to restart Apache for changes to take effect. Simply run `a2rs` from commmand-line.

You will also need to:

* Make yourself Owner of `das-lab` Google Groups.
* Make yourself Owner of https://github.com/DasLab/ GitHub organization.
* Make yourself Admin of `das-lab` Slack team. You may ask the previous admin or `@rhiju` to grant these permissions to you.
* Log in to `daslab` Gmail account, and change email forwarding (AWS billing and alert) options to you.
