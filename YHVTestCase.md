Helper class which perform additional tasks by default to make it easier to use VCR with tests.  
Among default actions taken by helper is cassettes path composition (test suite name will be name of `bundle`) including cassette name generation (based on test case method name).  

All subclasses of [`YHVTestCase`](yhvtestcase) will inherit [`YHVTestCaseDelegate`](XCTestCase-delegate) protocol adoption and will be able to dynamically adjust configuration used by VCR and cassette.  

### Properties

##### [`@property (nonatomic, readonly, copy) NSString *cassettesPath`](#property-nonatomic-readonly-copy-nsstring-cassettespath)

Reference on location where cassettes is stored or will be recorded. If new cassettes has been recorded, it is possible to print this value from test suite to find location where `bundle` has been stored.

_NOTE:_ If fixtures already recorded, bundles should be stored (and copied in) inside of `Fixture` folder.

##### [`@property (nonatomic, readonly, copy) NSString *cassettePath`](#property-nonatomic-readonly-copy-nsstring-cassettepath)

Reference on full path to currently used cassette.  