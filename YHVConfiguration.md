Library is pretty configuration is pretty simple. All configuration can be specified on singleton VCR instance using [`+setupWithConfiguration:`](#-voidsetupwithconfigurationvoidyhvconfiguration-configurationblock)   method and adjusted during cassette insertion with [`+insertCassetteWithConfiguration:`](#-yhvcassette-insertcassettewithconfigurationvoidyhvconfiguration-configurationblock) method.  

### Properties

#### [`@property (nonatomic, copy) NSString *cassettesPath`](#property-nonatomic-copy-nsstring-cassettespath)
Attribute: **Required**

Reference on path where recorded cassettes is stored. This path will be used to compose path to concrete cassette using [cassettePath](#property-nonatomic-copy-nsstring-cassettepath).  

_NOTE:_ It is desirable what this property point to bundle directory (with `.bundle` extension).  

#### [`@property (nonatomic, copy) NSString *cassettePath`](#property-nonatomic-copy-nsstring-cassettepath)
Attribute: **Required**

Reference on path where cassette is stored or will be stored (relative to [cassettesPath](#property-nonatomic-copy-nsstring-cassettespath)).  

_NOTE:_ VCR is capable to serialize cassettes using one of supported file types: Property List (cassette path should have `plist` extension) and JSON (cassette path should have `json` extension). _JSON_ serializer used by default in case if extension is missing from cassette path.

#### [`@property (nonatomic, copy) id hostFilter`](#property-nonatomic-copy-id-hostfilter)

Reference on object which can be used to filter requests for recording/playback. Object can be array with list of allowed hosts or `YHVHostFilterBlock` block which allow dynamically decide whether request should be recorded/stub played or not.

##### Example
```objc
// Record only requests sent to apple.com
configuration.hostFilter = @[@"apple.com"];

// Record all requests which has been sent to httpbin service.
configuration.hostsFilter = ^BOOL (NSString *host) {
    return [host rangeOfString:@"httpbin"].location != NSNotFound;
};
```

#### [`@property (nonatomic, nullable, copy) NSArray *matchers`](#property-nonatomic-nullable-copy-nsarray-matchers)

Reference on list of registered matchers which will be used by VCR to identify whether stubbed request can be used instead of original or not.  

Available matchers:  
 * `YHVMatcher.method` - matcher based on used request's HTTP method.  
   Requests will match if both of them has same HTTP request method (like `GET` or `POST`).  
 * `YHVMatcher.uri` - matcher based on request's complete URI.  
   Requests will match only if both has same URI string (includes: schema, host, port, path and query parameters).  
 * `YHVMatcher.scheme` - matcher based on URI schema.  
   Requests will match if both use URI with same schema (like `http` or `https`).  
 * `YHVMatcher.host` - matcher based on URI domain.  
   Requests will match only if both has same domain in used URI.  
 * `YHVMatcher.port` - matcher based on URI host port.
   Requests will match only if both has same host port in used URI or doesn't have it at all.  
 * `YHVMatcher.path` - matcher based on URI path segment.  
   Requests will match only if both has same path segment in used URI.
 * `YHVMatcher.query` - matcher based on URI query segment.  
   Requests will match only if both has same query segment in used URI. 
 * `YHVMatcher.headers` - matcher based on request headers.
   Requests will match only if both has same set of header field and values.  
 * `YHVMatcher.body` - matched based on POST body.  
   Requests will match only if they both has `POST` HTTP method and POST body.  
##### [`@property (nonatomic, assign) YHVRecordMode recordMode`](#property-nonatomic-assign-yhvrecordmode-recordmode)

Recording mode used to figure out whether request can be stored on cassette at this moment or not.  

Available modes:  
 * `YHVRecordOnce` - mode in which requests will be written only to new cassette.  
   This mode useful when it is required to create cassette and track whether any unexpected requests is sent (in this case VCR will throw and exception).  
 * `YHVRecordNew` - mode in which requests will be recorded at current play head position.  
   This mode useful in cases when new test cases has been added to suite and response for them should be stubbed as well. With this mode will be impossible to track whether code send unexpected requests.  
 * `YHVRecordNone` - mode in which requests can't be written at all.  
   This mode completely protects cassette from writings (almost like `YHVRecordOnce` which allow to write initial cassette).  
 * `YHVRecordAll` - mode in which any requests will be written. When cassette inserted and this mode is set, all it's content will be removed. 
   This mode useful in cases when stubbed content outdated since remote changed output format or information which is sent.

#### [`@property (nonatomic, assign) YHVPlaybackMode playbackMode`](#property-nonatomic-assign-yhvplaybackmode-playbackmode)

Playback mode is used to figure out how data should be passed to URL loading system.  
Response on request is not single entry in cassette and consist from: response instance (`NSHTTPURLResponse`) and response body (`NSData` or `NSError` in case if error happened during request processing). There can be multiple response body entries on cassette in case if body was too big to send it with single packet.  
Sometimes cassette may contain stubs for multiple requests and they randomly (in order of sending) located on cassette's tape. So, there is no guarantee what after one response body packet will be another one for same request. Stubs playback in this case controlled by specified mode.

Available modes:  
 * `YHVChronologicalPlayback` - default mode in which next recorded scene will be played only if previous one has been completed.  
   With this mode and stubs for multiple requests located on tape, next stub component will be played only after previous confirmed stub receive. This mode is natural direction in which requests will complete at same moment as they completed when has been recorded.  
 * `YHVMomentaryPlayback` - mode in which recorded scenes played in same order as they has been recorded, but complete right after they has been sent.  
   With this mode and stubs for multiple requests located on tape, next stub component will be played only after all stub components for previous request has been played.  

#### [`@property (nonatomic, copy) YHVPathFilterBlock pathFilter`](#property-nonatomic-copy-yhvpathfilterblock-pathfilter)

Reference on block which allow to filter out sensitive data from request URI path segment, before it will be stored as stub on cassette.

##### Example
```objc
/**
 * In example below, we return path segment where any occurrence of our
 * username replaced with 'bob'.
 */
configuration.pathFilter = ^NSString *(NSURLRequest *request) {
    return [request.URI.path stringByReplacingOccurrencesOfString:@"<username>" withString:@"bob"];
};
```

#### [`@property (nonatomic, copy) id queryParametersFilter`](#property-nonatomic-copy-id-queryparametersfilter)

Reference on object which can be used to filter sensitive data from request URI query segment, before it will be stored as stub on cassette.  
Object can be `NSDictionary` instance where keys represent name of query parameter and value is original data replacement. It is possible to remove query fields with value by specifying `[NSNull null]` for it in dictionary.  
Object also can be `YHVQueryParametersFilterBlock` block which allow dynamically change query arguments.  

##### Example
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

#### [`@property (nonatomic, copy) id postBodyFilter`](#property-nonatomic-copy-id-postbodyfilter)

Reference on object which can be used to filter sensitive data from request POST body, before it will be stored as stub on cassette.  
Object can be `NSDictionary` instance where keys represent name of keys and value is original data replacement. It is possible to remove header fields with value by specifying `[NSNull null]` for it in dictionary.
`NSDictionary` can be used only if `application/json` or `application/x-www-form-urlencoded` data is sent along with request.  
Object also can be `YHVPostBodyFilterBlock` block which allow dynamically change header fields.  

##### Example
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
configuration.postBodyFilter = ^NSData * (NSURLRequest *request) {
    NSString *message = [[NSString alloc] initWithData:request.HTTPBody encoding:NSUTF8StringEncoding];
    message = [request.URI.path stringByReplacingOccurrencesOfString:@"sender:alex" withString:@"sender:bob"];

    return [message dataUsingEncoding:NSUTF8StringEncoding];
};
```

#### [`@property (nonatomic, copy) id responseBodyFilter`](#property-nonatomic-copy-id-responsebodyfilter)

Reference on object which can be used to filter sensitive data from request response body, before it will be stored as stub on cassette.  
Object can be `NSDictionary` instance where keys represent name of header fields and value is original data replacement. It is possible to remove header fields with value by specifying `[NSNull null]` for it in dictionary.
`NSDictionary` can be used only if `application/json` or `application/x-www-form-urlencoded` data is sent along with request.  
Object also can be `YHVResponseBodyFilterBlock` block which allow dynamically change header fields.  

##### Example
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

#### [`@property (nonatomic, copy) YHVBeforeRecordRequestBlock beforeRecordRequest`](#property-nonatomic-copy-yhvbeforerecordrequestblock-beforerecordrequest)

Reference on block which allow to make final adjustments to `NSURLRequest` instance, before it will be stored as stub on cassette.

##### Example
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

#### [`@property (nonatomic, copy) YHVBeforeRecordResponseBlock beforeRecordResponse`](#property-nonatomic-copy-yhvbeforerecordresponseblock-beforerecordresponse)

Reference on block which allow to make final adjustments to `NSURLRequest` instance, before it will be stored as stub on cassette.

##### Example
```objc
/**
 * In example below, we remove received service data from stub.
 */
configuration.beforeRecordRequest = ^NSArray * (NSURLRequest *request, NSHTTPURLResponse *response, NSData *data) {
    return @[response];
};
```