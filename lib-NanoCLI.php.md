# Configuration

Include NanoCLI.php
	
```php
require_once 'PATH/php4nano/lib/NanoCLI.php';
```

Initialize Nano connection/object

```php
$nanocli = new NanoCLI('PATH_TO_NANO_NODE');
```

# Usage
	
```php
$nanocli->account_key(['account'=>'account_id']); // Returns an array
```

Read full CLI documentation at https://docs.nano.org/commands/command-line-interface/