### Get Code

[YAHTTPVCR](https://github.com/parfeon/YAHTTPVCR) can be integrated into your project using [CocoaPods](https://cocoapods.org). Next two steps will help prepare environment and project for [YAHTTPVCR](https://github.com/parfeon/YAHTTPVCR) usage: 
1. Latest version of [CocoaPods](https://cocoapods.org) required. Following commands can be used to install and/or update [CocoaPods](https://cocoapods.org):  
    ```shell
    gem install cocoapods
    gem update cocoapods
    ```

2. Create or update existing [Podfile](https://guides.cocoapods.org/syntax/podfile.html) in your project root folder and add:
    ```ruby
    pod 'YAHTTPVCR'
    ```

### Integration

After all [preparations](#get-code) has been done, [YAHTTPVCR](https://github.com/parfeon/YAHTTPVCR) integration can be completed with following steps:  
1. From folder which contain [Podfile](https://guides.cocoapods.org/syntax/podfile.html) run following command:  
    ```
    pod install
    ```
    This command will download sources and add them into your project. After installation process completion, make sure to open project using file with `xcworkspace` extension.
2. [YAHTTPVCR](https://github.com/parfeon/YAHTTPVCR) framework headers should be imported into source code where it will be used:  
   ```objc
   #import <YAHTTPVCR/YAHTTPVCR.h>
   ```