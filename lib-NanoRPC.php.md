# Configuration

Include NanoRPC.php

```php
require_once 'PATH/php4nano/lib/NanoRPC.php';
```

Initialize NanoRPC object

```php
$nanorpc = new NanoRPC( 'localhost', '7076' );
```

If you wish to setup a SSL connection you can set an optional CA certificate or leave blank<br/>
This will set the protocol to HTTPS and some CURL flags
	
```php
$nanorpc->setSSL('/full/path/to/mycertificate.cert');
```
		
<br/>
	
# Usage

```php
$nanorpc->account_balance(['account'=>'account_id']); // Returns an array
```

Read full RPC documentation at https://docs.nano.org/commands/rpc-protocol/

The return response (not usually needed) is stored in 
```php
$this->response
```
while the raw JSON is stored in
```php
$this->response_raw
```

When node fails for any reason, it will return FALSE and put the error message in 
```php
$this->node_error
```

When a call fails for any reason, it will return FALSE and put the error message in 
```php
$this->error
```
The HTTP status code can be found in
```php
$this->status
```
and will either be a valid HTTP status code or will be 0 if cURL was unable to connect