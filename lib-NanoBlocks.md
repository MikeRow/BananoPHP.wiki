## Configuration

Include NanoBlocks.php

```php
require_once 'path/to/php4nano/lib/NanoBlocks.php';
```

Initialize NanoRPC object

```php
$nanoblocks = new php4nano\lib\NanoBlocks\NanoBlocks( 'private_key' );
```

<br/>

## Usage

### method as action
> Read full RPC documentation at https://docs.nano.org/commands/rpc-protocol/
<pre>
Arguments:
array
</pre>
<pre>
Return:
array
</pre>

```php
$nanorpc->account_balance( ['account'=>'account_id'] );
```

The return response is an array and stored in 
```php
$this->response
```

The raw JSON response is stored in
```php
$this->response_raw
```

When cURL or node call fails for any reason, it will return FALSE and put the error message in 
```php
$this->error
```

The HTTP status code can be found in
```php
$this->status
```
It will either be a valid HTTP status code or will be 0 if cURL was unable to connect