##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
# Gac\Routing\Request







## Methods

| Name | Description |
|------|-------------|
|[__construct](#request__construct)|Request constructor.|
|[get](#requestget)|Returns a value for a specified body argument|
|[headers](#requestheaders)|Returns list of all the header items or a value of a specific item|
|[send](#requestsend)|Send response back|
|[status](#requeststatus)|Sets the header status code for the response|




### Request::__construct

**Description**

```php
public __construct (void)
```

Request constructor.



**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Request::get

**Description**

```php
public get (string $key)
```

Returns a value for a specified body argument



**Parameters**

* `(string) $key`
: Which request body argument to be returned

**Return Values**

`mixed`

> Body argument value or NULL if the argument doesn't exist


<hr />


### Request::headers

**Description**

```php
public headers (string $key)
```

Returns list of all the header items or a value of a specific item



**Parameters**

* `(string) $key`
: Name of a specific item in the header list to return the value for

**Return Values**

`array|string|null`

> List of header values or a value of a single item


<hr />


### Request::send

**Description**

```php
public send (string|array|object $output)
```

Send response back



**Parameters**

* `(string|array|object) $output`
: Value to be outputted as part of the response

**Return Values**

`void`


<hr />


### Request::status

**Description**

```php
public status (int $statusCode, string $message)
```

Sets the header status code for the response



**Parameters**

* `(int) $statusCode`
: Status code to be set for the response
* `(string) $message`
: Message to be returned in the header alongside the status code

**Return Values**

`\Request`

> Returns an instance of the Request class so that it can be chained on


<hr />

