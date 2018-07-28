# YHVMatcherBlock

Using this block it is possible to [register](YHVVCR#-voidregistermatchernsstring-identifier-withblockyhvmatcherblockblock) custom request matcher.

Block signature shown below: 

```objc
^BOOL (NSURLRequest *request, NSURLRequest *stubRequest);
```  

#### PARAMETERS

| Name    | Type         | Description |
|:-------:|:------------:| ----------- |  
| `request` | `NSURLRequest` | Reference on request which is about to be sent by user's code. |  
| `stubRequest` | `NSURLRequest` | Reference on one of requests from \a cassette against which check should be done. |  

#### RETURNS

Whether two `request` (after running [`beforeRecordRequest`](YHVConfiguration#property-nonatomic-copy-yhvbeforerecordrequestblock-beforerecordrequest) and stubbed request (from cassette) is matching each other or not.