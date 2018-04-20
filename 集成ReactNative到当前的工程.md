* [Ref:](https://facebook.github.io/react-native/docs/integration-with-existing-apps.html)
* [Ref:](https://facebook.github.io/react-native/docs/getting-started.html)

1. `brew install node`
2. `brew install watchman`
3. `npm install -g react-native-cli`
4. 在工程根目录创建 `package.json` 文件，内容如下。

```
{
  "name": "MyReactNativeApp",
  "version": "0.0.1",
  "private": true,
  "scripts": {
    "start": "node node_modules/react-native/local-cli/cli.js start"
  }
}
```

5. `brew install yarn --without-node`
6. `yarn add react-native`

 * 此时看见一行警告
```
warning " > react-native@0.55.3" has incorrect peer dependency "react@16.3.1".
```
 * 于是：
`yarn add react@16.3.1`

7. 创建 `.gitignore` 文件
加入 `node_modules/` 到 `.gitignore` 文件。

8. 参考下面的 `Podfile` 修改自己的 `Podfile`

```
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '8.0'
# use_frameworks! #不用 swift 的项目，注释不用打开。
target 'swift-2048' do # swift-2048 改成自己的 Target 名字，下面照抄。
#注意 node_modules 的路径，可能不一样。
  pod 'React', :path => '../node_modules/react-native', :subspecs => [
    'Core',
    'CxxBridge', # Include this for RN >= 0.47
    'DevSupport', # Include this to enable In-App Devmenu if RN >= 0.43
    'RCTText',
    'RCTNetwork',
    'RCTWebSocket', # needed for debugging
    #这里加子模块
  ]

  pod "yoga", :path => "../node_modules/react-native/ReactCommon/yoga"
  pod 'DoubleConversion', :podspec => '../node_modules/react-native/third-party-podspecs/DoubleConversion.podspec'
  pod 'glog', :podspec => '../node_modules/react-native/third-party-podspecs/glog.podspec'
  pod 'Folly', :podspec => '../node_modules/react-native/third-party-podspecs/Folly.podspec'

end
```
9. `pod install` 
 * 如果遇到找不到 `node_modules` 目录，改 `Podfile` 里 `node_modules` 的路径。

10. 编译时遇到了 `Argument list too long` 报错。 修改 `User Header Search Paths` 为 `non-recursive` 解决。

11. 