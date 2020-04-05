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

## method
> Read full RPC documentation at https://docs.nano.org/commands/rpc-protocol/
<pre>
Arguments:
[
    ...
]
</pre>
<pre>
Return:
[
    ...
]
</pre>

```php
$nanorpc->account_balance(['account'=>'account_id']);
```



<br/>

The return response is an array and stored in 
```php
$this->response
```

<br/>

The raw response JSON is stored in
```php
$this->response_raw
```

<br/>

When node fails for any reason, it will return FALSE and put the error message in 
```php
$this->node_error
```

<br/>

When a cURL call fails for any reason, it will return FALSE and put the error message in 
```php
$this->error
```

<br/>

The HTTP status code can be found in
```php
$this->status
```
It will either be a valid HTTP status code or will be 0 if cURL was unable to connect