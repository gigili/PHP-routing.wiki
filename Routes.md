##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
# Gac\Routing\Routes







## Methods

| Name | Description |
|------|-------------|
|[__construct](#routes__construct)|Routes constructor|
|[add](#routesadd)|Method used for adding new routes|
|[getRoutes](#routesgetroutes)|Return the list of defined routed|
|[handle](#routeshandle)|Method used to handle execution of routes and middlewares|
|[middleware](#routesmiddleware)|Method used to set the middlewares for routes|
|[prefix](#routesprefix)|Method used to set the prefix for routes|
|[route](#routesroute)|Method used to handle execution of routes and middlewares|




### Routes::__construct

**Description**

```php
public __construct (void)
```

Routes constructor



**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### Routes::add

**Description**

```php
public add (string $path, callable|array|string|null $callback, string|array|null $methods)
```

Method used for adding new routes



**Parameters**

* `(string) $path`
: Path for the route
* `(callable|array|string|null) $callback`
: Callback method, an anonymous function or a class and method name to be executed
* `(string|array|null) $methods`
: Allowed request method(s) (GET, POST, PUT...)

**Return Values**

`void`


<hr />


### Routes::getRoutes

**Description**

```php
public getRoutes (void)
```

Return the list of defined routed



**Parameters**

`This function has no parameters.`

**Return Values**

`array`




<hr />


### Routes::handle

**Description**

```php
public handle (void)
```

Method used to handle execution of routes and middlewares



**Parameters**

`This function has no parameters.`

**Return Values**

`void`


**Throws Exceptions**


`\RouteNotFoundException`
> When the route was not found

`\CallbackNotFound`
> When the callback for the route was not found

<hr />


### Routes::middleware

**Description**

```php
public middleware (array $data)
```

Method used to set the middlewares for routes



**Parameters**

* `(array) $data`
: List of middlewares to be executed before the routes

**Return Values**

`\Routes`

> Returns an instance of it self so that other methods could be chained onto it


<hr />


### Routes::prefix

**Description**

```php
public prefix (string $prefix)
```

Method used to set the prefix for routes



**Parameters**

* `(string) $prefix`
: Prefix to be added to all the routes in that chain.

**Return Values**

`\Routes`

> Returns an instance of it self so that other methods could be chained onto it


<hr />


### Routes::route

**Description**

```php
public route (void)
```

Method used to handle execution of routes and middlewares



**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />

