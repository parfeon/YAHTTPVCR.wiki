# YHVHeadersFilterBlock

This block can be provided during VCR configuration (instead of fixed filter map) to make it possible to remove sensitive data from request headers, before request will be recorded. 

Block signature shown below: 

```objc
^(NSURLRequest *request, NSMutableDictionary *headers);
```  

#### PARAMETERS

| Name    | Type         | Description |
|:-------:|:------------:| ----------- |  
| `request` | NSURLRequest | Reference on request for which headers filtering has been performed. |  
| `queryParameters` | NSMutableDictionary | Reference on dictionary with request's headers which can be modified. |  