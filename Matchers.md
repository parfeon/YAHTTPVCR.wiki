# YHVRecordMode

Available request matchers described by `YHVMatchers` typedef.  

<a id="matcher-method"/>

[`YHVMatcher.method`](#matcher-method)  
Matcher based on used request's HTTP method.  
Requests will match if both of them has same HTTP request method (like `GET` or `POST`).  

<a id="matcher-ur"/>

[`YHVMatcher.uri`](#matcher-uri)  
Matcher based on request's complete URI.  
Requests will match only if both has same URI string (includes: schema, host, port, path and query parameters).  

<a id="matcher-scheme"/>

[`YHVMatcher.scheme`](#matcher-scheme)  
Matcher based on URI schema.  
Requests will match if both use URI with same schema (like `http` or `https`).  

<a id="matcher-host"/>

[`YHVMatcher.host`](#matcher-host)  
Matcher based on URI domain.  
Requests will match only if both has same domain in used URI.  

<a id="matcher-port"/>

[`YHVMatcher.port`](#matcher-port)  
Matcher based on URI host port.
Requests will match only if both has same host port in used URI or doesn't have it at all.  

<a id="matcher-path"/>

[`YHVMatcher.path`](#matcher-path)  
Matcher based on URI path segment.  
Requests will match only if both has same path segment in used URI.

<a id="matcher-query"/>

[`YHVMatcher.query`](#matcher-query)  
Matcher based on URI query segment.  
Requests will match only if both has same query segment in used URI. 

<a id="matcher-headers"/>

[`YHVMatcher.headers`](#matcher-headers)  
Matcher based on request headers.
Requests will match only if both has same set of header field and values.  

<a id="matcher-body"/>

[`YHVMatcher.body`](#matcher-body)  
Matched based on POST body.  
Requests will match only if they both has `POST` HTTP method and POST body.