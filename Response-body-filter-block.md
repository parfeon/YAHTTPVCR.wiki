# YHVResponseBodyFilterBlock

This block can be provided during VCR configuration (instead of fixed filter map for JSON and multipart forms) to make it possible to remove sensitive data from service response, before response data will be recorded. 

Block signature shown below: 

```objc
^NSData * __nullable (NSURLRequest *request, NSHTTPURLResponse *response, NSData * __nullable data);
```  

#### PARAMETERS

| Name    | Type         | Description |
|:-------:|:------------:| ----------- |  
| `request` | `NSURLRequest` | Reference on request for which `response` has been received. |  
| `response` | `NSHTTPURLResponse` | Reference on response for which body filtering has been performed. |  
| `data` | `NSData` | Reference on bytes which is about to be stored / matched. |  

#### RETURNS

Reference on value which should be used instead of original one or `nil` in case if response body should be removed.