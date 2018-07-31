Library is pretty configuration is pretty simple. All configuration can be specified on singleton VCR instance using [`+setupWithConfiguration:`](YHVVCR#-voidsetupwithconfigurationvoidyhvconfiguration-configurationblock)   method and adjusted during cassette insertion with [`+insertCassetteWithConfiguration:`](YHVVCR#-yhvcassette-insertcassettewithconfigurationvoidyhvconfiguration-configurationblock) method.  

### Properties

##### [`@property (nonatomic, copy) NSString *cassettesPath`](#property-nonatomic-copy-nsstring-cassettespath)
**_Attribute_**: **Required**

Reference on path where recorded cassettes is stored. This path will be used to compose path to concrete cassette using [cassettePath](#property-nonatomic-copy-nsstring-cassettepath).  

_NOTE:_ It is desirable what this property point to bundle directory (with `.bundle` extension).  

##### [`@property (nonatomic, copy) NSString *cassettePath`](#property-nonatomic-copy-nsstring-cassettepath)
**_Attribute_**: **Required**

Reference on path where cassette is stored or will be stored (relative to [cassettesPath](#property-nonatomic-copy-nsstring-cassettespath)).  

_NOTE:_ VCR is capable to serialize cassettes using one of supported file types: Property List (cassette path should have `plist` extension) and JSON (cassette path should have `json` extension). _JSON_ serializer used by default in case if extension is missing from cassette path.

##### [`@property (nonatomic, copy) id hostFilter`](#property-nonatomic-copy-id-hostfilter)

Reference on object which can be used to filter requests for recording/playback. Object can be array with list of allowed hosts or [`YHVHostFilterBlock`](Host-filter-block) block which allow dynamically decide whether request should be recorded/stub played or not.

###### Example
```objc
// Record only requests sent to apple.com
configuration.hostFilter = @[@"apple.com"];

// Record all requests which has been sent to httpbin service.
configuration.hostsFilter = ^BOOL (NSString *host) {
    return [host rangeOfString:@"httpbin"].location != NSNotFound;
};
```

##### [`@property (nonatomic, nullable, copy) NSArray *matchers`](#property-nonatomic-nullable-copy-nsarray-matchers)
**_Default_**: [`YHVMatcher.method`](Matchers#matcher-method), [`YHVMatcher.scheme`](Matchers#matcher-scheme), [`YHVMatcher.host`](Matchers#matcher-host), [`YHVMatcher.port`](Matchers#matcher-port), [`YHVMatcher.path`](Matchers#matcher-path) and [`YHVMatcher.query`](Matchers#matcher-query).

Reference on list of registered matchers which will be used by VCR to identify whether stubbed request can be used instead of original or not.  

Available predefined matchers described in [`YHVMatcher`](Matchers) typedef.  

##### [`@property (nonatomic, assign) YHVRecordMode recordMode`](#property-nonatomic-assign-yhvrecordmode-recordmode)
**_Default_**: [`YHVRecordOnce`](Recording-modes#record-once).

Recording mode used to figure out whether request can be stored on cassette at this moment or not.  

Available record modes described in [`YHVRecordMode`](Recording-modes) typedef.  

##### [`@property (nonatomic, assign) YHVPlaybackMode playbackMode`](#property-nonatomic-assign-yhvplaybackmode-playbackmode)
**_Default_**: [`YHVChronologicalPlayback`](Playback-modes#playback-chronological).

Playback mode is used to figure out how data should be passed to URL loading system.  
Response on request is not single entry in cassette and consist from: response instance (`NSHTTPURLResponse`) and response body (`NSData` or `NSError` in case if error happened during request processing). There can be multiple response body entries on cassette in case if body was too big to send it with single packet.  
Sometimes cassette may contain stubs for multiple requests and they randomly (in order of sending) located on cassette's tape. So, there is no guarantee what after one response body packet will be another one for same request. Stubs playback in this case controlled by specified mode.  

Available playback modes described in [`YHVPlaybackMode`](Playback-modes) typedef.  

##### [`@property (nonatomic, copy) YHVPathFilterBlock pathFilter`](#property-nonatomic-copy-yhvpathfilterblock-pathfilter)

Reference on [`YHVPathFilterBlock`](URI-path-filter-block) block which allow to filter out sensitive data from request URI path segment, before it will be stored as stub on cassette.

###### Example
```objc
/**
 * In example below, we return path segment where any occurrence of our
 * username replaced with 'bob'.
 */
configuration.pathFilter = ^NSString *(NSURLRequest *request) {
    return [request.URI.path stringByReplacingOccurrencesOfString:@"<username>" withString:@"bob"];
};
```

##### [`@property (nonatomic, copy) id queryParametersFilter`](#property-nonatomic-copy-id-queryparametersfilter)

Reference on object which can be used to filter sensitive data from request URI query segment, before it will be stored as stub on cassette.  
Object can be `NSDictionary` instance where keys represent name of query parameter and value is original data replacement. It is possible to remove query fields with value by specifying `[NSNull null]` for it in dictionary.  
Object also can be [`YHVQueryParametersFilterBlock`](URI-query-parameters-filter-block) block which allow dynamically change query arguments.  

###### Example
```objc
/**
 * In example below, we remove 'token' query and replace 'signature' with
 * own value which will be stored as stub.
 */
configuration.queryParametersFilter = @{ @"token": [NSNull null], @"signature": @"secret-signature" };

// This block is identical to filter configuration with NSDictionary above.
configuration.queryParametersFilter = ^(NSURLRequest *request, NSMutableDictionary *queryParameters) {
    [queryParameters removeObjectForKey:@"token"];
    queryParameters[@"signature"] = @"secret-signature";
};
```

##### [`@property (nonatomic, copy) id postBodyFilter`](#property-nonatomic-copy-id-postbodyfilter)

Reference on object which can be used to filter sensitive data from request POST body, before it will be stored as stub on cassette.  
Object can be `NSDictionary` instance where keys represent name of keys and value is original data replacement. It is possible to remove header fields with value by specifying `[NSNull null]` for it in dictionary.
`NSDictionary` can be used only if `application/json` or `application/x-www-form-urlencoded` data is sent along with request.  
Object also can be [`YHVPostBodyFilterBlock`](POST-body-filter-block) block which allow dynamically change header fields.  

###### Example
```objc
/**
 * In example below allow to remove 'fullName' and replace 'pwd' field in 
 * POST body represented by 'application/json' or 
 * 'application/x-www-form-urlencoded' content-type.
 */
configuration.postBodyFilter = @{ @"fullName": [NSNull null], @"pwd": @"pwd" };

/**
 * In example below, we replace 'sender:alex' string in POST body with 
 * 'sender:bob' which will be part of stored stub.
 */
configuration.postBodyFilter = ^NSData * (NSURLRequest *request, NSData *body) {
    NSString *message = [[NSString alloc] initWithData: body encoding:NSUTF8StringEncoding];
    message = [request.URI.path stringByReplacingOccurrencesOfString:@"sender:alex" withString:@"sender:bob"];

    return [message dataUsingEncoding:NSUTF8StringEncoding];
};
```

##### [`@property (nonatomic, copy) id responseBodyFilter`](#property-nonatomic-copy-id-responsebodyfilter)

Reference on object which can be used to filter sensitive data from request response body, before it will be stored as stub on cassette.  
Object can be `NSDictionary` instance where keys represent name of header fields and value is original data replacement. It is possible to remove header fields with value by specifying `[NSNull null]` for it in dictionary.
`NSDictionary` can be used only if `application/json` or `application/x-www-form-urlencoded` data is sent along with request.  
Object also can be [`YHVResponseBodyFilterBlock`](Response-body-filter-block) block which allow dynamically change header fields.  

###### Example
```objc
/**
 * In example below allow to remove 'token' from response body represented 
 * by 'application/json' or 'application/x-www-form-urlencoded' content-type.
 */
configuration.responseBodyFilter = @{ @"token": [NSNull null] };

/**
 * In example below, we remove 'sender:bob' string from response body before 
 * it will be stored as stub.
 */
configuration.responseBodyFilter = ^NSData * (NSURLRequest *request, NSHTTPURLResponse *response, NSData *data) {
    NSString *responseString = [[NSString alloc] initWithData:data encoding:NSUTF8StringEncoding];
    responseString = [request.URI.path stringByReplacingOccurrencesOfString:@"sender:bob" withString:@""];

    return [responseString dataUsingEncoding:NSUTF8StringEncoding];
};
```

##### [`@property (nonatomic, copy) YHVBeforeRecordRequestBlock beforeRecordRequest`](#property-nonatomic-copy-yhvbeforerecordrequestblock-beforerecordrequest)

Reference on [`YHVBeforeRecordRequestBlock`](Before-record-request-block) block which allow to make final adjustments to `NSURLRequest` instance, before it will be stored as stub on cassette.

###### Example
```objc
/**
 * In example below, we change used HTTP method.
 */
configuration.beforeRecordRequest = ^NSURLRequest *(NSURLRequest *request) {
    NSMutableURLRequest *changedRequest = [request mutableCopy];
    changedRequest.HTTPMethod = @"GET";
    
    return changedRequest;
};
```

##### [`@property (nonatomic, copy) YHVBeforeRecordResponseBlock beforeRecordResponse`](#property-nonatomic-copy-yhvbeforerecordresponseblock-beforerecordresponse)

Reference on [`YHVBeforeRecordResponseBlock`](Before-record-response) block which allow to make final adjustments to `NSURLRequest` instance, before it will be stored as stub on cassette.

###### Example
```objc
/**
 * In example below, we remove received service data from stub.
 */
configuration.beforeRecordRequest = ^NSArray * (NSURLRequest *request, NSHTTPURLResponse *response, NSData *data) {
    return @[response];
};
```