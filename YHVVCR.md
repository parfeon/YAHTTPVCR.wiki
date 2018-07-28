This is main class which responsible for requests handling and stubbing and implemented as singleton. 

### Properties

##### [`@property (class, nonatomic, readonly, strong) YHVCassette *cassette`](#property-class-nonatomic-readonly-strong-yhvcassette-cassette)

Reference on [cassette](YHVCassette) which currently inserted into VCR.

##### [`@property (class, nonatomic, readonly, strong) NSDictionary<NSString *, YHVMatcherBlock> *matchers`](#property-class-nonatomic-readonly-strong-nsdictionarynsstring--yhvmatcherblock-matchers)

Reference on map of registered request matchers to their [GCD blocks](Request-matcher-block).

#### Methods

##### [`+ (void)setupWithConfiguration:(void(^)(YHVConfiguration *configuration))block`](#-voidsetupwithconfigurationvoidyhvconfiguration-configurationblock)  

Configure shared VCR instance. This method can be called multiple times to override default VCR configuration.

###### Example
```objc
NSString *uniquePath = [@[NSTemporaryDirectory(), [NSUUID UUID].UUIDString] 
                        componentsJoinedByString:@"/"];

[YHVVCR setupWithConfiguration:^(YHVConfiguration *configuration) {
    configuration.cassettesPath = [uniquePath stringByAppendingPathExtension:@"bundle"];
    configuration.hostFilter = @[@"apple.com"];
}];
```

#### PARAMETERS

| Name    | Type         | Description |
|:-------:|:------------:| ----------- |  
| `configuration` | [`YHVConfiguration`](YHVConfiguration) | Reference on configuration object which can be customized from block before setup completion. |  

##### [`+ (YHVCassette *)insertCassetteWithPath:(NSString *)path`](#-yhvcassette-insertcassettewithpathnsstring-path)  

Insert new or existing cassette into VCR. This method is shortcut to [`+insertCassetteWithConfigurationL:`](#-yhvcassette-insertcassettewithconfigurationvoidyhvconfiguration-configurationblock) with predefined [cassettePath](#property-nonatomic-copy-nsstring-cassettepath).  

###### Example
```objc
// Insert cassette restored from JSON.
YHVCassette *cassette = [YHVVCR insertCassetteWithPath:@"SearchStubCassette"];
```


#### PARAMETERS

| Name    | Type         | Description |
|:-------:|:------------:| ----------- |  
| `path` | `NSString` | Reference on path to cassette inside of cassettes rack ([`cassettesPath`](YHVConfiguration#property-nonatomic-copy-nsstring-cassettespath) property during VCR configuration). |  

#### RETURNS

Returns reference on inserted [cassette](YHVCassette) which can be used further in code.

##### [`+ (YHVCassette *)insertCassetteWithConfiguration:(void(^)(YHVConfiguration *configuration))block`](#-yhvcassette-insertcassettewithconfigurationvoidyhvconfiguration-configurationblock)  

Insert new or existing cassette into VCR with cassette-level configuration. This method allow to override configuration provided by VCR (it won't rewrite configuration in VCR itself).  

###### Example
```objc
YHVCassette *cassette = [YHVVCR insertCassetteWithConfiguration:^(YHVConfiguration *configuration) {
    configuration.cassettePath = @"SearchStubCassette";
    configuration.playbackMode = YHVMomentaryPlayback;
}];
```

#### PARAMETERS

| Name    | Type         | Description |
|:-------:|:------------:| ----------- |  
| `configuration` | [`YHVConfiguration`](YHVConfiguration) | Reference on configuration object which can be customized from block before cassette insert completion. |  

#### RETURNS

Returns reference on inserted [cassette](YHVCassette) which can be used further in code.

##### [`+ (void)ejectCassette`](#-voidejectcassette)  

Eject previously inserted cassette from VCR. After cassette has been removed, no new requests will be recorded or stubbed.  

###### Example
```objc
[YHVVCR insertCassetteWithPath:@"SearchStubCassette"];
// Work with stubbed data.
[YHVVCR ejectCassette];
```

##### [`+ (void)registerMatcher:(NSString *)identifier withBlock:(YHVMatcherBlock)block`](#-voidregistermatchernsstring-identifier-withblockyhvmatcherblockblock)  

Register new matcher block with specified identifier. Matchers used to check whether cassette contain stubbed request for one which has been sent by user's code.

Before `request` will be passed to matcher, it will be passed through [`beforeRecordRequest`](#property-nonatomic-copy-yhvbeforerecordrequestblock-beforerecordrequest) and all configured filters.  

###### Example
```objc
[YHVVCR registerMatcher:@"hostAndPort" withBlock:^BOOL (NSURLRequest *request, NSURLRequest *stubRequest) {
    YHVMatcherBlock hostMatcher = YHVVCR.matchers[YHVMatchers.host];
    YHVMatcherBlock portMatcher = YHVVCR.matchers[YHVMatchers.port];
    
    return hostMatcher(request, stubRequest) && portMatcher(request, stubRequest);
}];
```

#### PARAMETERS

| Name    | Type         | Description |
|:-------:|:------------:| ----------- |  
| `identifier` | [`YHVConfiguration`](YHVConfiguration) | Reference on unique identifier of matcher, which can be used during VCR configuration (as value of [`matchers`](YHVConfiguration#property-nonatomic-nullable-copy-nsarray-matchers) field from [`YHVConfiguration`](YHVConfiguration). |  
| `block` | [`YHVMatcherBlock`](Request-matcher-block) | Reference on matcher block which will be called when new request should be matched. |  

##### [`+ (void)unregisterMatcher:(NSString *)identifier`](#-voidunregistermatchernsstring-identifier)  

Unregister custom matcher by it's identifier.  
This method can't be used to remove following default matchers: `YHVMatcher.method`, `YHVMatcher.uri`, `YHVMatcher.scheme`, `YHVMatcher.host`, `YHVMatcher.port`, `YHVMatcher.path`, `YHVMatcher.query`, `YHVMatcher.headers` and `YHVMatcher.body`.

###### Example
```objc
// Remove previously added matcher.
[YHVVCR unregisterMatcher:@"hostAndPort"];
```

#### PARAMETERS

| Name    | Type         | Description |
|:-------:|:------------:| ----------- |  
| `identifier` | [`YHVConfiguration`](YHVConfiguration) | Reference on unique identifier of matcher, with which it was [registered](#-voidunregistermatchernsstring-identifier) before. |  