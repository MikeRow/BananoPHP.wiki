## Configuration

Include NanoRPC.php

```php
require_once 'path/to/php4nano/lib/NanoRPC.php';
```

### __construct()
> initialize NanoRPC object
<pre>
Arguments:
(string) hostname
(string) port
</pre>
<pre>
Return:
(bool) true
</pre>

```php
$nanorpc = new php4nano\lib\NanoRPC\NanoRPC( 'hostname', 'port' );
```

### SSL_set()
> setup a SSL connection 
<pre>
Arguments:
(string) path to certificate (default null)
</pre>
<pre>
Return:
(bool) true
</pre>
```php
$nanorpc->setSSL( 'path/to/mycertificate.cert' );
```
Using optional CA certificate
```php
$nanorpc->setSSL( 'path/to/mycertificate.cert' );
```
		
<br/>
	
## Usage

Read full RPC documentation at https://docs.nano.org/commands/rpc-protocol/

### __call()
> method as action
<pre>
Arguments:
(array)
</pre>
<pre>
Return:
(array)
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