# YHVBeforeRecordRequestBlock

This block can be provided during VCR configuration (instead of fixed filter map) in addition to configured filters to make final adjustments to request, before it will be recorded.

Block signature shown below: 

```objc
^NSURLRequest * __nullable (NSURLRequest *request);
```  

#### PARAMETERS

| Name    | Type         | Description |
|:-------:|:------------:| ----------- |  
| `request` | `NSURLRequest` | Reference on request (after running [`beforeRecordRequest`](YHVConfiguration#property-nonatomic-copy-yhvbeforerecordrequestblock-beforerecordrequest) which should be stored onto cassette. |  

#### RETURNS

Reference on same (or adjusted) request instance. `nil` can be passed to skip this request and don't save onto cassette.