# Configuration

Include NanoRPC.php

```php
require_once 'PATH/php4nano/lib/NanoRPC.php';
```

Include NanoRPCExtension.php

```php
require_once 'PATH/php4nano/lib/NanoRPCExtension.php';
```

Initialize NanoRPCExtension object

```php
$nanorpc = new NanoRPCExtension( 'localhost', '7076' );
```

# Usage

- wallet_wipe
<pre>send all funds from wallet to destination account
Array:
wallet=id
destination=id
sort=asc/desc (default list)
</pre>

```php
$nanorpc->wallet_wipe(['wallet'=>'wallet_id','destination'=>'account_id','sort'=>'desc']); // Returns an array
```