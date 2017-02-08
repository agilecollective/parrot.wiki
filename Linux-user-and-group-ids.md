On Ubuntu hosts, we have sometimes run into errors with conflicting user and group ids.

What we have found works, is adding the following to the config.yml file:

`local_user_uid: 1002`
`local_user_gid: 1001`

