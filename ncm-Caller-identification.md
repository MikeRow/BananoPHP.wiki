For some debug reasons you may track the executioner by specifying a custom caller identification, actually it appears only in logs

If not specified, it's set to 'default' value

I recommend using only lowercase alphanumeric characters and dashes(-)

```
ncm wallet_info wallet=wallet_id/tag callerID=remote1
```
```
ncm wallet_info wallet=wallet_id/tag callerID=linux-server
```