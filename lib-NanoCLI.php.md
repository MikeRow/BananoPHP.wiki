# Configuration

Include NanoCLI.php
	
```php
require_once 'PATH/php4nano/lib/NanoCLI.php';
```

Initialize NanoCLI object

```php
$nanocli = new NanoCLI('PATH_TO_NANO_NODE');
```

<br/>

# Usage
	
```php
$nanocli->account_key(['account'=>'account_id']); // Returns an array
```

Read full CLI documentation at https://docs.nano.org/commands/command-line-interface/