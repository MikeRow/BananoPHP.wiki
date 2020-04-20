## Configuration

<br/>

Include NanoCLI.php
	
```php
require_once 'path/to/php4nano/lib/NanoCLI.php';
```

<br/>

Initialize NanoCLI object

```php
$nanocli = new php4nano\lib\NanoCLI\NanoCLI( 'path/to/nano_node' );
```

<br/>

## Usage

<br/>

### method as command
> Read full CLI documentation at https://docs.nano.org/commands/command-line-interface/
<pre>
Arguments:
array
</pre>
<pre>
Return:
array
</pre>
	
```php
$nanocli->account_key( ['account'=>'account_id'] );
```

<br/>

The return response is an array, in which each element represents a row of the output, and stored in 
```php
$this->response
```

<br/>

The raw text response is stored in
```php
$this->response_raw
```