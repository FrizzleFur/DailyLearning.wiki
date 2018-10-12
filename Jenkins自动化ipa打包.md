## 目录
##### 一、安装Jenkins
##### 二、选择安装插件
###### 2.1 需要安装的插件： 
##### 三、创建一个item
##### 四、设置基本配置
##### 五、配置SVN
###### 5.1 连接SVN代码库
##### 六、设置打包的签名
###### 6.1 证书
###### 6.2 描述文件`Profiles`
###### 6.3 设置`Xcode integration`面板
##### 七、上传到蒲公英
##### 八、SVN代码迁移到GIt
###### 8.1 建立User更换表
##### 九、卸载Jenkins
#### 注意点
#### 常见错误
#### 参考
***

> Jenkins是个比较方便持续集成的工具，简单记录一下利用Jenkin拉取SVN的iOS代码，并且打包上传到蒲公英（fir.im类似）的过程。安卓只需要安装对应的插件就可以。可以实现定时打包发布任务，方便自动化管理。考虑到现在代码基本往Git上迁移，在第八步给出快捷迁移SVN代码到Git的方法。

##### [一、安装Jenkins](https://jenkins.io/)
![安装Jenkins.png](http://upload-images.jianshu.io/upload_images/225323-04d0dfba1d832ee7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
下载pkg文件

安装后会自动打开http://localhost:8080
第一次的初始密码在`initialAdminPassword`文件中
`/Users/Shared/Jenkins/Home/secrets/initialAdminPassword`
![initialAdminPassword.png](http://upload-images.jianshu.io/upload_images/225323-a5d4f05922e76782.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


也可以使用`Homebrew`安装
`brew install jenkins`
![image.png](http://upload-images.jianshu.io/upload_images/225323-0190c8df494ffb41.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

```
$ brew update && brew outdated jenkins
$ brew cask install java
$ ln -sfv /usr/local/opt/jenkins/*.plist ~/Library/LaunchAgents
$ sudo cp -fv /usr/local/opt/jenkins/*.plist /Library/LaunchDaemons
$ sudo chown `whoami` /Library/LaunchDaemons/homebrew.mxcl.jenkins.plist
```
参考[installing-jenkins-os-x-homebrew](http://flummox-engineering.blogspot.com/2016/01/installing-jenkins-os-x-homebrew.html)

##### 二、选择安装插件

![安装插件.png](http://upload-images.jianshu.io/upload_images/225323-6334bfbe83421ed2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

##### 2.1 需要安装的插件： 
1. `Xcode integration`
2. `Keychains and Provisioning Profiles Management`

安装完成后我们重启下jenkins，重新加载下插件。可以滑到最底下勾选重启，或者也可以在地址栏输入[http://localhost:8080/restart](http://localhost:8080/restart)
重启之后应该要输入用户名和密码，把刚刚注册的用户名密码输入进去。还有一个重要的步骤，我们先给Jenkins用户管理员的权限，避免后续的访问问题。系统偏好设置->用户与群组->点开锁，然后在Jenkins用户下勾选“允许用户管理这台电脑”。到这步最好给Jenkins用户设置一个密码，便于后期检查是否Jenkins配置错误或者是检查代码错误。

##### 三、创建一个item

![创建Item.png](http://upload-images.jianshu.io/upload_images/225323-4f863c70cd69df8c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

##### 四、设置基本配置
![基本配置.png](http://upload-images.jianshu.io/upload_images/225323-82594574176a2c7a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

##### 五、配置SVN
![配置SVN.png](http://upload-images.jianshu.io/upload_images/225323-02e39f7e652e7926.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

###### 5.1 连接SVN代码库
![连接SVN.png](http://upload-images.jianshu.io/upload_images/225323-1b3a8bdb65ae920d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

##### 六、设置打包的签名
这里需要打开 `Keychains`插件
`Keychains and Provisioning Profiles Management`
上传`login.keychain`文件，证书和对应的`profile`文件
`login.keychain`文件路径： 

如果是用Pod管理的，需要打开Scheme共享：
![image.png](http://upload-images.jianshu.io/upload_images/225323-1a886b0a179bec20.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

没有打开共享的路径：
`$ /Users/developer/Library/Keychains/login.keychain`
我这边是用Pod管理的，打开Scheme共享的路径：
`$ /Users/Shared/Jenkins/Library/Keychains/login.keychain`
![login.keychain文件路径.png](http://upload-images.jianshu.io/upload_images/225323-e6fafecc040a4f2d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

在Jenkins的Xcode模板配置如下：
通用路径：
`${HOME}/Library/Keychains/login.keychain`
![image.png](http://upload-images.jianshu.io/upload_images/225323-13c0593ee2d76a84.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


![image.png](http://upload-images.jianshu.io/upload_images/225323-ae77b223468e775f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![Keychains.png](http://upload-images.jianshu.io/upload_images/225323-d5e53d157226f0a7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![构建环境..png](http://upload-images.jianshu.io/upload_images/225323-28bfc3f7fb1fc691.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

###### 6.1 证书
`Keychain password`对应的密码可以在钥匙串中查看：

![password对应的密码.png](http://upload-images.jianshu.io/upload_images/225323-0a277f03ed94daa8.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

###### 6.2 描述文件`Profiles`

把`Provisioning Profiles`文件放到`Jenkins/Library/MobileDeviece/Provision Profiles`文件夹中

![Provision Profiles.png](http://upload-images.jianshu.io/upload_images/225323-116ad480845ffdc6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

然后配置签名和钥匙串的选项

![签名和钥匙串.png](http://upload-images.jianshu.io/upload_images/225323-3947c49f21b514a3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

###### 6.3 设置`Xcode integration`面板
![Xcode integration.png](http://upload-images.jianshu.io/upload_images/225323-4920691b2956d6fa.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

##### 七、上传到蒲公英
脚本代码：
```objc
curl -F "file=@${WORKSPACE}/build/ipa/${JOB_NAME}@${VERSION}@${BUILD_DATE}.ipa"
 -F "uKey=uKey" -F "_api_key=_api_key" https://www.pgyer.com/apiv1/app/upload
```
注：**对于`Cocoapods`项目，需要设置`schemes`为`Shared`，不然可能因为找不到`scheme`报错**
![Scheme_Error.png](http://upload-images.jianshu.io/upload_images/225323-4aa1d807114dbb1f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![share.png](http://upload-images.jianshu.io/upload_images/225323-1a58f35d84841751.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

#### 注意点
 1、Jenkins 安装成功后,会创建一个Jenkins用户，而Jenkins的工作区间默认是在`/用户/共享/Jenkins/Home/jobs`目录下，可以用`Finder-->前往`进入。
2、Jenkins目录下的文件夹的读写权限只对Jenkins用户开放，所以后面apple证书等必须在Jenkins用户下安装，项目的ipa导出也得在Jenkins用户下操作。（或者用管理员权限修改该目录针对用户的权限)
3、Jenkins的使用是每一个用户都可以使用，所以有可能导致构建版本的时候报错，还是老老实实在Jenkins用户下操作吧。

****
**常用命令**
1）我们先把jenkins停掉，执行：
`sudo launchctl unload /Library/LaunchDaemons/org.jenkins-ci.plist`
3.第三个坑：打包iOS有pod的项目，`shell`执行`pod install`时，提示`pod command not found`，这个需要在`shell`第一行加上 `bin/bash -l ` 就行了，所以最终是这样：
 
```objc
!/bin/bash -l
export LANG=en_US.UTF-8
pod install --verbose --no-repo-update
```
 
4. 第四个坑：有pod的项目可能提示schema找不到的问题，需要用xcode打开一次.xcworkspace就好了，或者在shell  pod install之后下加上 open x.xcworkspace

#### 常见错误
**1.Cocoapods打包问题[**Jenkins:”ResourceRules.plist: cannot read resources” error after Xcode 6.1**](http://stackoverflow.com/questions/26516442/how-do-we-manually-fix-resourcerules-plist-cannot-read-resources-error-after)**
```objc
error: /usr/bin/codesign --force --preserve-metadata=identifier,entitlements, 
resource-rules --sign iPhone Distribution: Certificate--resource-rules=/var/folders/ph/2y4lb27j1zx6lcp3htvhnlbm000087/T/ctBXHIqC3V/Payload/ProjectName
.app/ResourceRules.plist --entitlements 

/var/folders/ph/2y4lb27j1zx6lcp3htvhnlbm000087/T/ctBXHIqC3V/entitlements_plistUx80j3Iz 
/var/folders/ph/2y4lb27j1zx6lcp3htvhnlbm000087/T/ctBXHIqC3V/Payload/ProjectName.app failed with error 1.
 Output: Warning: usage of --preserve-metadata with option "resource-rules" (deprecated in Mac OS X >= 10.10)!
Warning: --resource-rules has been deprecated in Mac OS X >= 10.10!
/var/folders/ph/2y4lb27j1zx6lcp3htvhnlbm000087/T/ctBXHIqC3V/Payload/ProjectName.app/ResourceRules.plist: cannot read resources
```
**解决方法：**
在`Custom xcodebuild arguments`处填入：
`CODE_SIGN_RESOURCE_RULES_PATH=$(SDKROOT)/ResourceRules.plist`

![ResourceRules.jpg](http://upload-images.jianshu.io/upload_images/225323-4ff9b9d9e0cf63f3.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**错误2 ：**
`Code Sign error: No matching provisioning profile found: Your build settings specify a provisioning profile with the UUID “dc5a6f0d-5d0e-4680-9d07-248d78b4d576”, however, no such provisioning profile was found.`
![Profile_Error.png](http://upload-images.jianshu.io/upload_images/225323-06adf51906708a89.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**解决方法：**
检查后发现SVN上的Code Sign配置并没有和本地的一致，确认后，提交SVN后解决

**错误3 ：Cocoapods打包**
```objc
error: /usr/bin/codesign --force --preserve-metadata=identifier,entitlements,resource-rules --sign iPhone Distribution: Certificate--resource-rules=/var/folders/ph/2y4lb27j1zx6lcp3htvhnlbm000087/T/vDWiCo9Pi6/Payload/ProjectName.app/ResourceRules.plist 
--entitlements /var/folders/ph/2y4lb27j1zx6lcp3htvhnlbm000087/T/vDWiCo9Pi6/entitlements_plistUcV_4_yn /var/folders/ph/2y4lb27j1zx6lcp3htvhnlbm000087/T/vDWiCo9Pi6/Payload/ProjectName.app failed with error 1. Output: Warning: usage of
 --preserve-metadata with option "resource-rules" (deprecated in Mac OS X >= 10.10)!
```

**解决方法：**
步骤1
[**nomad**shenzhen](https://github.com/nomad/shenzhen/issues/236#issuecomment-88688098)

![Snip20170120_7.png](http://upload-images.jianshu.io/upload_images/225323-c69db8ab307a6abe.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

步骤2
[--resource-rules has been deprecated in mac os x >= 10.10](http://stackoverflow.com/questions/26459911/resource-rules-has-been-deprecated-in-mac-os-x-10-10)

在Xcode Building Setting的Code Signing Resource Rules Path 中添加
$(SDKROOT)/ResourceRules.plist

![ResourceRules.png](http://upload-images.jianshu.io/upload_images/225323-99c797309931f3bb.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

**错误4： [xcodebuild: error: 'APP.xcworkspace' does not exist](http://stackoverflow.com/questions/42426358/xcodebuild-error-app-xcworkspace-does-not-exist)**
Choose Product > Scheme > Manage Schemes.
Share your scheme:
![](http://upload-images.jianshu.io/upload_images/225323-2b24812f8bf3847c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

1. 缺少scheme

xcodebuild: error: The project named “Foo” does not contain a scheme named “Bar”. The “-list” option can be used to find the names of the schemes in the project.

解决办法： 
The root cause is that the default behavior of Schemes is to keep schemes ‘private’ until they are specifically marked as shared. In the case of a command-line initiated build, the Xcode UI never runs and the xcoderun tool doesn’t have its own cache of Schemes to work with. 
To your schema be visible for command-line build you must mark it as a shared scheme.

Choose Scheme > Manage Schemes (from the Product Menu). 
Ensure the ‘Shared’ box is checked for that scheme 
A new .xcscheme file has been created in your project at 
WorkspaceName.xcworkspace/xcshareddata/xcschemes. 
Commit this file to your repository

##### 八、SVN代码迁移到GIt
方法：
使用Git命令,把SVN上的代码和提交记录clone到本地，然后提交到Git上。

**主要命令**
```objc
git svn clone svn://xxxxxxx/${ProjectName}
 --authors-file=user.txt --no-metadata ${ProjectName}
```

```objc
git svn clone svn://xxxxxxx/xxxxxx/xxxxx/trunk/xxxxxx 
--authors-file=user.txt --no-metadata ProjectName
```
###### 8.1 建立User更换表
格式：
`SVN账户名 = Git账户名<Git邮箱名>`
最后，在Git建立项目仓库, push代码到Git仓库

##### 九、卸载Jenkins

在终端中执行：
```
'/Library/Application Support/Jenkins/Uninstall.command'
```

如果老版本命令无效
```
sudo launchctl unload /Library/LaunchDaemons/org.jenkins-ci.plist
sudo rm /Library/LaunchDaemons/org.jenkins-ci.plist
sudo rm -rf /Applications/Jenkins "/Library/Application Support/Jenkins" /Library/Documentation/Jenkins

```


如果需要删除已经编译的任务：
```
sudo rm -rf /Users/Shared/Jenkins
```

#### 注意

`jenkins`是由`jar`启动的，需要`java`的最新版本
Mac： 通过系统设置中的`java`图标启动`java`面板，查看`java`的版本，
![image.png](http://upload-images.jianshu.io/upload_images/225323-bcf7721cb091ec05.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

需要升级`java`环境
![image.png](http://upload-images.jianshu.io/upload_images/225323-0011da636fd88dc8.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

———————— 2017-08-07 ——————

今天重新安装`Jenkins`时，在官网下载的`Jenkins`2.60，安装后发现一直访问不了默认的`http://localhost:8080`，后面发现`Jenkins`2.60需要`Java`8环境，本地mac还是Java7,但是在jav设置面板升级到8后，貌似制定位置还是7，一直访问不了，后面干脆用`Homebrew`安装`Jenkins`和`Java`8，然后制定端口`8080`
`brew cask install java`
` brew install jenkins`
`java -jar jenkins.war --httpPort=8080`

![使用Homebrew安装Jenkins](http://upload-images.jianshu.io/upload_images/225323-615413aba9c499f0.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
在终端输入`jenkins restart`就可以启动`jenkins`访问`8080`了。

## 参考

1. [手把手教你利用Jenkins持续集成iOS项目](http://www.jianshu.com/p/41ecb06ae95f)
2. [Mac下Jenkins+SVN+Xcode构建持续导出环境](http://www.jianshu.com/p/c0955ff67c91)
3. [mac jenkins iOS持续集成中的坑](https://my.oschina.net/u/2359371/blog/804357)
4. [**nomad**shenzhen](https://github.com/nomad/shenzhen/issues/236#issuecomment-88688098)
5. [**Jenkins:”ResourceRules.plist: cannot read resources” error after Xcode 6.1**](http://stackoverflow.com/questions/26516442/how-do-we-manually-fix-resourcerules-plist-cannot-read-resources-error-after)
6. [--resource-rules has been deprecated in mac os x >= 10.10](http://stackoverflow.com/questions/26459911/resource-rules-has-been-deprecated-in-mac-os-x-10-10)
7. [installing-jenkins-os-x-homebrew](http://flummox-engineering.blogspot.com/2016/01/installing-jenkins-os-x-homebrew.html)
8. [IOS 自动化部署 - 最新Jenkins + git +cocoapods + fir - 简书](http://www.jianshu.com/p/ccc97e7ecf15)