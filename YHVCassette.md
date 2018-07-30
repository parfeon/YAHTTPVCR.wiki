Class represent model which is used by VCR to store requests and playback previously recorded data from it.

### Properties

##### [`@property (nonatomic, readonly, copy) YHVConfiguration *configuration`](#property-nonatomic-readonly-copy-yhvconfiguration-configuration)

Reference on merged configuration object (merged with VCR configuration) which will be used to handle requests and stubbing data for them.

##### [`@property (nonatomic, readonly, assign) NSUInteger playCount`](#property-nonatomic-readonly-assign-nsuinteger-playcount)

Contains number of fully stubbed requests - those for which response and data has been provided (data task finished data load and reported with handling blocks).  

##### [`@property (nonatomic, readonly, assign) BOOL allPlayed`](#property-nonatomic-readonly-assign-bool-allplayed)

Whether cassette has been played to end of tape or not.

##### [`@property (nonatomic, readonly, assign, getter = isNewCassette) BOOL newCassette`](#property-nonatomic-readonly-assign-getter--isnewcassette-bool-newcassette)

Whether this is new cassette or not. If cassette is new, part of record limitations doesn't apply.

##### [`@property (nonatomic, readonly, assign, getter = isWriteProtected) BOOL writeProtected`](#property-nonatomic-readonly-assign-getter--iswriteprotected-bool-writeprotected)

Whether new requests can be written onto cassette or not. Only existing cassettes with [`YHVRecordOnce`](Recording-modes#record-once) recording mode and [`YHVRecordNone`](Recording-modes#record-none) may cause this property to return **YES**.

##### [`@property (nonatomic, readonly, strong) NSArray<NSURLRequest *> *requests`](#property-nonatomic-readonly-strong-nsarraynsurlrequest--requests)

Reference on list of requests for which cassette store data for stubbing.

##### [`@property (nonatomic, readonly, strong) NSArray<NSArray *> *responses`](#property-nonatomic-readonly-strong-nsarraynsarray--responses)

Reference on list of responses where each entry consist from nested array, where first element is `NSURLResponse` instance and second `NSData` or `NSError` (depending from whether request success or error has been recorded).