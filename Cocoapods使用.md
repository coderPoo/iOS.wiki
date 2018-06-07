[1.CocoaPods简介](#1-cocoapods简介)  
[2.podfile文件讲解](#2podfile文件讲解)  
[3.podspec文件讲解](#3podspec文件讲解)  
[4.私有库创建](#4私有库创建)  

## 1. CocoaPods简介
CocoaPods是一个用来帮助我们管理iOS第三方依赖库的工具。它可以解决库与库之间的依赖关系,目的是让我们能自动化的、集中的、直观的管理第三方开源库。
###CocoaPods的安装和使用
CocoaPods是用Ruby实现的，要想使用它首先需要有Ruby的环境。幸运的是OS X系统默认的已经可以运行Ruby了，因此我们只需要执行以下命令：

	$ sudo gem install cocoapods
	$ pod setup 

####① 执行完install命令半天没反应
原因是Ruby的默认源使用的是cocoapods.org，国内访问这个网址有时候会有问题，请替换成Ruby China的源，命令如下：

	$ gem sources --remove https://rubygems.org/ 
	$ gem sources -a https://gems.ruby-china.org/ 

要想验证是否替换成功了，可以执行：

	$ gem sources -l 
	
正常的输出是：

	*** CURRENT SOURCES *** 
	https://gems.ruby-china.org/
	
####② gem版本过老

gem是管理Ruby库和程序的标准包，如果它的版本过低也可能导致安装失败，解决方案自然是升级gem，执行下述命令即可：

	$ sudo gem update --system 
	
####③ pod setup等待时间太久

pod setup在执行时，CocoaPods会将托管在[https://github.com/CocoaPods/Specs](https://github.com/CocoaPods/Specs)上面的所有项目的Podspec文件更新到~/.cocoapods/目录下，这个文件很大，所有第一次更新会非常慢。方法是直接手动下载到本地，操作如下：

	$ git clone https://git.coding.net/CocoaPods/Specs.git ~/.cocoapods/repos/master --progress
	
###使用
<span id = "jump"></span>
#### 创建Podfile文件 

在Xcode项目的根目录下执行命令创建Podfile文件,操作如下：

	$ pod init

Podfile文件的格式如下：

	source 'https://github.com/CocoaPods/Specs'  #源的下载地址
	
	platform :ios, '7.0'                         #支持的ios系统最低版本
	
  	pod 'JSONKit', '~> 1.4'                      #第三方库以及版本号

	target 'XBPodSDK' do                         #项目的target
    	# use_frameworks!
	end
上面的格式比较简单，查看更多详情，请跳转到链接[Podfile介绍](http://guides.cocoapods.org/using/the-podfile.html)

<font color=red>注意：Podfile文件中加入“use_frameworks!”表示打包成framework动态库（ios8之前是静态库），如果没有这个配置，则最终打包成.a静态库</font>

#### 安装依赖库

Podfile文件创建完成后，在当前的工程目录下，执行命令来安装依赖库：

	$ pod install

<font color=red>注意：使用CocoaPods生成的.xcworkspace文件来打开工程</font>

#### 更新依赖库

当依赖的第三方库升级新版本后，如果Podfile文件指定库为最新版本或者不指定版本，都会更新到最新版。

#####① 全部更新

如果要使Podfile文件中所有的库都更新到指定版本,需要执行命令如下:

	$ pod update
		
<font color=red>注意：用“~>”指定的版本是一个范围，并不是特定版本，所有会产生误解（自己指定了版本，为什么pod update会更新到更高的版本）。为了防止这种情况，可以使用“<=”来指定版本。</font>

直接执行pod update命令，有时会比较慢，这是因为pod会更新本地的版本库，添加参数可以取消更新版本库，如下：

	$ pod update --no-repo-update
	
<font color=red>注意：这种情况需要保证本地版本库最新。</font>

#####② 更新指定库

如果想只更新某个依赖库，可以在pod update后面加上库名，如下:

	$ pod update [LIB_NAME] #库的名称

####查找第三方库

如果不知道cocoaPods管理的库中，是否有想要的库，可以通过<font color=red>pod search</font>命令进行查找，以下是用<font color=red>pod search json</font>查找到的所有可用的库：

	-> JSON (5.0.0)
	   JSON made so simple, it hurts
	   pod 'JSON', '~> 5.0.0'
	   - Homepage: https://github.com/3lvis/JSON
	   - Source:   https://github.com/3lvis/JSON.git
	   - Versions: 5.0.0, 5.0.0-beta1, 4.0.2, 4.0.1, 4.0.0, 3.1.0, 3.0.0, 2.1.1, 2.1.0, 2.0.0 [master repo]
	
	-> json-parser-swift (0.2.0)
	   JSON parser & tokenizer in pure Swift
	   pod 'json-parser-swift', '~> 0.2.0'
	   - Homepage: https://github.com/webconnex/json-parser-swift
	   - Source:   https://github.com/webconnex/json-parser-swift.git
	   - Versions: 0.2.0, 0.1.1, 0.1.0, 0.0.2, 0.0.1 [master repo]
	   
	//... 以下省略若干行

#### Podfile.lock作用
在开始使用CocoaPods，执行完pod install之后，会生成一个Podfile.lock文件,每次执行pod update也会更新Podfile.lock文件。

#####作用

Podfile.lock文件最大得用处在于多人开发，保证团队中每个人使用的依赖库的版本一致

##CocoaPods管理私有库

###创建私有 Spec Repo

####Spec Repo介绍

Spec Repo是所有的Pods的一个索引，就是一个容器，所有公开的Pods都在这个里面，它实际是一个远端的Git仓库，当你使用了Cocoapods后它会被clone到本地的~/.cocoapods/repos目录下，可以进入到这个目录看到master文件夹就是这个官方的Spec Repo了。这个master目录的结构是这个样子的

	.
	├── Specs
	    └── [SPEC_NAME]
	        └── [VERSION]
	            └── [SPEC_NAME].podspec
## 2.podfile文件讲解  
### podfile是一个规范文件，描述一个或多个项目目标依赖项，CocoaPods管理iOS组件库

### 各种参数配置含义
#### 一、Install！ ：适用于整个podfile文件
1. #####  指明了cocoapods安装podfile使用的安装方法和配置项

		install! 'cocoapods', //第一个参数是安装方法，剩下的参数是选择项，现在安装方法只支持’cocoapods’
		:deterministic_uuids => false, 
		:integrate_targets => false 

2. ##### 还有以下配置参数

		:clean
		:deduplicate_targets
		:deterministic_uuids
		:integrate_targets
		:lock_pod_sources
		:warn_for_multiple_pod_sources
		:share_schemes_for_development_pods

   *正常情况下 不需要配置这个参数*	

3. ##### build configurations (编译配置) 默认情况下，依赖项会被安装在所有target的build configrations中。
 
		//为了调试或者其他原因，他们可以在给定的configurations中启用
		pod 'PonyDebugger', :configurations => ['Debug', 'Beta']
		//或者，你可以至指定一个build configration
		pod 'PonyDebugger', :configuration => ‘Debug'

    *注意：默认情况下依赖会包含在所有配置中，如果你想指定需要手动配置。*


4. ##### source： 默认被指定的依赖项会在全局级别的指定源中匹配搜索。可以为特依赖关系指定源
		
		//指定特定源中搜索，并忽略任何全局源*
		pod 'PonyDebugger', :source => 'https://github.com/CocoaPods/Specs.git'
		
5. Subspecs： ##### 当使用依赖库名字引入依赖库时，也会默认安装依赖库中的所有子模块。

		//指定引用指定子模块
		pod 'QueryKit/Attribute’
		//指定一个子模块集合
		pod 'QueryKit', :subspecs => ['Attribute', 'QuerySet']


### 二、依赖（Dependencies）
1. #####  pod： 指明项目依赖，一个依赖是由一个pod名称和一个可选版本定义
    > a. 如果不添加版本号，pod默认使用最新的 如：pod ’SSZipArchive’  
    > b. 如果项目需要一个指定的pod，需要添加版本号，如： pod ‘objection’, ‘0.9’  
	> c. 指定版本范围  
	>>	· = 0.1   		版本是0.1  
	>>	· >0.1		任何大于0.1版本  
	>>	· >=0.1		0.1和大于0.1版本  
	>>	· <0.1		小于0.1版本  
	>>	· <=0.1		0.1和小于0.1版本  
	>>	· ~=0.1.2		0.1.2<= pod < 0.2 版本 ，安装这个范围内最新的版本  


2. ##### podspec : 引用仓库根目录的(from  a pod spec in the root of a library repository)引用pod在指定节点或者分支
		//主分支：
		pod 'AFNetworking', :git => 'https://github.com/gowalla/AFNetworking.git'

		//指定分支： :branch => 'dev'
		pod 'AFNetworking', :git => 'https://github.com/gowalla/AFNetworking.git', :branch => 'dev'

		//指定的tag:  :tag => '0.7.0'
		pod 'AFNetworking', :git => 'https://github.com/gowalla/AFNetworking.git', :tag => '0.7.0'

		//指定的节点： :commit => '082f8319af'
		pod 'AFNetworking', :git => 'https://github.com/gowalla/AFNetworking.git', :commit =>  ‘082f8319af'
		
3. ##### target: 在制定的快内定义pod target和指定的依赖范围吗。target应该与Xcode的target相符。默认情况下，target包含定义在块外的依赖，除非指定不使用inherit!来继承。例如：
		
 		//a. target A 引入AFN库
		target ‘A'do
			pod 'AFN'
		end

		//b.定义’A’ 引入AFN库，定义’B’target引入’SSZip’库，同时会继承’A’target 中的’AFN’库
			target ‘A’ do
				pod ‘AFN’
				target ‘B’ do
					inherit! :search_paths
					pod 'SSZip'
				end
			end
		 // c.  Target 多层嵌套
		target 'ShowsApp’ do
			 # ShowsApp 仅仅引入ShowsKit 
			 pod 'ShowsKit’ 
				# 引入 ShowsKit 和 ShowTVAuth
				target 'ShowsTV' do 
					pod 'ShowTVAuth’ 
				end
				# 引入了Specta和Expecta以及ShowsKit
				target 'ShowsTests' do 
					inherit! :search_paths 
					pod 'Specta’ 
					pod 'Expecta’ 
				 end 
			end
		end			
4. ##### abstract_target :定义一个抽象的target，为了方便target目标依赖继承。这个target是没有被定义在xcode中的。例子：

		// a.定义一个抽象target
		abstract_target 'Networking' do  	
			pod ‘AlamoFire'
  			target 'Networking App 1’
	  		target 'Networking App 2’
		end
		// b. 定义一个包含多个target的抽象target
		# 注意：这是个抽象的target工程中并没有这个target.引入ShowsKit 
		abstract_target 'Shows' do 
			pod 'ShowsKit’ 
			# ShowsiOS target会引入ShowWebAuth库以及继承自Shows的ShowsKit库 
			target 'ShowsiOS' do 
				pod 'ShowWebAuth’ 
			end
			# ShowsTV target会引入ShowTVAuth库以及继承自Shows的ShowsKit库 
			target 'ShowsTV’ do
				pod ‘ShowTVAuth'
			end 
			# ShowsTests target引入了Specta和Expecta库，并且指明继承Shows，所以也会引入ShowsKit
			target 'ShowsTests’ do
				inherit! :search_paths 
				pod 'Specta’ 
				pod 'Expecta’ 
			end 
		end

     *意义：可以使用抽象类 来统一 需要继承的pod。*


5. ##### script_phase 使用这个命令给target添加shell脚本
	
		target ‘A’ do
			script_phase :name => 'HelloWorldScript', :script => 'echo "Hello World”'
			script_phase :name => 'HelloWorldScript', :script => 'puts "Hello World"', :shell_path => '/usr/bin/ruby'
		end
		
     ![script](http://cwiki.guazi-corp.com/download/attachments/35011786/image2018-6-6_17-12-45.png?version=1&modificationDate=1528276372586&api=v2)
				
6. #####  abstract! 指定当前target是抽象target	

		target ‘A’ do
			abstract!
		end
	
7. #####  inherit! 设置当前target的继承关系
			
		target 'App’ do
			target ‘A’ do
				#这个target 继承 父级所有行为
 				inherit! :complete 	
 			end
			target ‘B’ do
				#这个target 不继承 父级所有行为
 				inherit! :none 
 			end
			target ‘C’ do
				#target 仅继承 父级的搜索路劲
				inherit! :search_paths 
			end
		end





### 三、 Target configuration	这些设置来控制cocoapods生成工程。说明使用在什么平台上
1. #####  platform :用于指明应建立的静态库的平台。
		cocoapods默认指定的平台配置：
			· iOS->4.3
			· OS X->10.6
			· tvOS->9.0
			· watchOS->2.0
		如果部署target需要iOS<4.3,armv6架构讲被添加到ARCHS
			使用：
			
		#指定具体平台和版本
		platform :ios, ‘4.0'
		platform :ios
			
2. ##### Inhibit_all_warnings! :忽略cocoapods依赖库的警告。可以全局 定义，也可以定义在子target中，也可以指定某个库
			
		pod 'SSZipArchive', :inhibit_warnings => true
		pod 'SSZipArchive', :inhibit_warnings => false

3. ##### use_frameworks! :通过指定 use_frameworks! 要求生成的是framework而不是静态库，swift没有静态库。

		*如果使用use_frameworks!命令会在Pods工程下的Frameworks目录下生成依赖库的framework*
		*如果不使用use_frameworks!命令会在Pods工程下的Products目录下生成.a的静态库*

4. ##### user_modular_headers!: 使用此命令表示所有cocoapods静态库都是用模块化Headers

		//指定某个pod使用模块化
		pod 'SSZipArchive', :modular_headers => true				
		pod 'SSZipArchive', :modular_headers => false
			
			
### 四、workspace 
1. ##### workspace :	默认情况下，我们不需要指定，直接使用与Podfile所在目录的工程名一样就可以了。如果要指定另外的名称，而不是使用工程的名称，可以这样指定：

		workspace 'MyWorkspace'


### 五、source
1. ##### source: 是指定pod的来源。如果不指定source，默认是使用CocoaPods官方的source。(建议使用默认设置)

		# 使用其他来源地址 
		source 'https://github.com/artsy/Specs.git’ 
		# 使用官方默认地址（默认） 
		source 'https://github.com/CocoaPods/Specs.git'

     *主要：如果使用自己的私有库，需要使用source指定到私有库地址*
			
### 六、Hooks  Podfile提供了hook机制，它将在安装过程中调用。hook是全局性的，不存储于每个target中。
1. ##### Plugin :指定应在安装期间使用的插件。使用此方法指定应在安装期间使用的插件，以及当它被调用时，应传递给插件的选项。例如：

		# 指定在安装期间使用cocoapods-keys和slather这两个插件 
		plugin 'cocoapods-keys', :keyring => 'Eidolon' plugin 'slather’ 

2. ##### pre_install: 当我们下载完成，但是还没有安装之时，可以使用hook机制通过pre_install指定要做更改，更改完之后进入安装阶段。格式如下： 
		 pre_install do |installer| 
			 # 做一些安装之前的更改 
		end

3. ##### post_install:当我们安装完成，但是生成的工程还没有写入磁盘之时，我们可以指定要执行的操作。 比如，我们可以在写入磁盘之前，修改一些工程的配置：

		post_install do |installer| installer.pods_project.targets.each do |target| 
			target.build_configurations.each do |config| 
				 config.build_settings['GCC_ENABLE_OBJC_GC'] = 'supported’ 
				end
			 end
		 end 

4. ##### def :def命令来声明一个pod集： 

		def 'CustomPods’ 
			pod 'IQKeyboardManagerSwift’ 
		end 
		//然后，我们就可以在需要引入的target处引入
		target 'MyTarget' do CustomPods 
		end 

    *作用：如果有多个target，而不同target之间并不全包含，那么可以通过这种方式来分开引入。*


## 3.podspec文件讲解  
###  podspec是一个描述pod库版本文件。
#### 一、 Specification


它包含源文件在哪里查找，要使用的文件，要应用的构建设置，以及常见元素名称、版本和说明
一个标准的podspec文件可以通过 $ pod spec create 命令生成

1. ##### 简例：	

		Pod::Spec.new do |spec|
			spec.name         = 'Reachability'
			spec.version      = '3.1.0'
			spec.license      = { :type => 'BSD' }
			spec.homepage     = 'https://github.com/tonymillion/Reachability'
			spec.authors      = { 'Tony Million' => 'tonymillion@gmail.com' }
			spec.summary      = 'ARC and GCD Compatible Reachability Class for iOS and OS X.'
			spec.source       = { :git => 'https://github.com/tonymillion/Reachability.git', :tag => 'v3.1.0' }
			spec.source_files = 'Reachability.{h,m}'
			spec.framework    = 'SystemConfiguration'
		end

2. ##### 详细例子：

		Pod::Spec.new do |spec|
  			spec.name          = 'Reachability'
  			spec.version       = '3.1.0'
  			spec.license       = { :type => 'BSD' }
  			spec.homepage      = 'https://github.com/tonymillion/Reachability'
  			spec.authors       = { 'Tony Million' => 'tonymillion@gmail.com' }
  			spec.summary       = 'ARC and GCD Compatible Reachability Class for iOS and OS X.'
 			spec.source        = { :git => 'https://github.com/tonymillion/Reachability.git', :t			ag => 'v3.1.0’ }	
  			spec.module_name   = 'Rich'
  			spec.swift_version = '4.0'
  			spec.ios.deployment_target  = '9.0'
 			spec.osx.deployment_target  = '10.10'
  			spec.source_files       = 'Reachability/common/*.swift'
  	    	spec.ios.source_files   = 'Reachability/ios/*.swift', 'Reachability/extensions/*.swift'
  			spec.osx.source_files   = 'Reachability/osx/*.swift'
  			spec.framework      = 'SystemConfiguration'
 			spec.ios.framework  = 'UIKit'
 		 	spec.osx.framework  = 'AppKit'
 		 	spec.dependency 'SomeOtherPod'
		end
	
#### 二、 描述库的特定版本信息
	Pod::Spec.new do |spec|
   		//库名称
 		spec.name          = ‘Reachability’

		//库版本号，这也是我们podfile文件指定的版本号。 每次发布版本都需要打tag标签（名称就是版本号）
  		spec.version       = ‘3.1.0'

		//许可证，除非源代码包含了LICENSE.*或者LICENCE.*文件，否则必须指定许可证文件。文件扩展名可以没有，或者是.txt,.md,.markdown
  		spec.license       = { :type => 'BSD’ }
		or spec.license = ‘MIT'
		or spec.license = { :type => 'MIT', :file => 'MIT-LICENSE.txt’ }
		or spec.license = { :type => 'MIT', :text => <<-LICENSE
                   			Copyright 2012
                  			 Permission is granted to...
                			 LICENSE
              			  }

		//pod主页
  		spec.homepage      = 'https://github.com/tonymillion/Reachability’		

		//pod库维护者的名车和邮箱
  		spec.authors       = { 'Tony Million' => 'tonymillion@gmail.com’ } 
		or spec.author = 'Darth Vader'
		or spec.authors = 'Darth Vader', 'Wookiee'
		or spec.authors = { 'Darth Vader' => 'darthvader@darkside.com',
                 		'Wookiee'     => 'wookiee@aggrrttaaggrrt.com' }		

		//指定多媒体地址，如果是推特发布版本会有通知
		spec.social_media_url = 'https: //twitter.com/cocoapods 
		or spec.social_media_url = 'https: //groups.google.com/forum/#!forum/cocoapods'
		
		//pod简介
		spec.summary = 'ARC and GCD Compatible Reachability Class for iOS and OS X.'
			
		//详细描述
		spec.description = <<-DESC                     Computes the meaning of life.
                     Features:
                     1. Is self aware
                     ...
                     42. Likes candies.
                   DESC
		
		//获取库的地址
		a. Git：git地址，tag:值以v开头，支持子模块
			spec.source        = { :git => 'https://github.com/tonymillion/Reachability.git', :tag => 'v3.1.0’ }
			spec.source = { :git => 'https://github.com/typhoon-framework/Typhoon.git',
                	:tag => "v#{spec.version}", :submodules => true }
		b. Svn:svn地址
			spec.source = { :svn => 'http://svn.code.sf.net/p/polyclipping/code', :tag => ‘4.8.8‘ }
		c. Hg:Mercurial
			spec.source = { :hg => 'https://bitbucket.org/dcutting/hyperbek', :revision => "#{s.version}" }
		
		// Pod 屏幕截图，支持单个或者数组，主要适用于UI类的pod库。cocoapods推荐使用gif
		spec.screenshot  = 'http://dl.dropbox.com/u/378729/MBProgressHUD/1.png'
		or spec.screenshots = [ 'http://dl.dropbox.com/u/378729/MBProgressHUD/1.png',
                     			'http://dl.dropbox.com/u/378729/MBProgressHUD/2.png' ]
		
		// 说明文档地址
		spec.documentation_url  =  'http://www.example.com/docs.html’
		
		// pod下载完成之后，执行的命令。可以创建，删除，修改任何下载的文件。该命令在pod清理之前和pod创建之前执行。
		spec.prepare_command = 'ruby build_files.rb'
		or spec.prepare_command = <<-CMD                        sed -i 's/MyNameSpacedHeader/Header/g' ./**/*.h
                        sed -i 's/MyNameOtherSpacedHeader/OtherHeader/g' ./**/*.h
                 CMD
				
		//module name
  		spec.module_name   = ‘Rich'
		//支持的swift版本
  		spec.swift_version = ‘4.0'
		// 支持的Cocoapods版本
		spec.cocoapods_version = ‘>=0.36’
		
		// 是否使用静态库。如果podfile指明了use_frameworks!命令，但是pod仓库需要使用静态库则需要设置
		spec.static_framework = true
		
		// 库是否废弃
		spec.deprecated = true

		//  废弃的pod名称
		spec.deprecated_in_favor_of = 'NewMoreAwesomePod'
	
		// pod支持的平台，如果没有设置意味着支持所有平台,使用deployment_target支持选择多个平台
		spec.platform = :osx,  ’10.8'
		or spec.platform = :ios
		or spec.platform = :osx			
				
		// 可以指定多个不同平台
		spec.ios.deployment_target =  ‘6.0'
		or .osx.deployment_target = '10.8'


#### 三、	配置 pod库 工程环境变量
1. ##### dependency： 私有库依赖的三方库
		spec.dependency 'AFNetworking', '~> 1.0'
		
2. ##### requires_arc: 指定私有库 文件是否 是ARC.默认是true,表示所有的 source_files是arc文件
		spec.requires_arc = true
		//指定除了Arc文件下的是arc，其余的全还mrc，会添加-fno-objc-arc 编辑标记
		spec.requires_arc = false		spec.requires_arc = 'Classes/Arc'
		spec.requires_arc = ['Classes/*ARC.m', 'Classes/ARC.mm']

     *注意：spec.requires_arc 指定的路径表示是arc文件，不被指定才会被标记 -fno-objc-arc*
		
3. ##### frameworks: pod库使用的系统库
	
		spec.ios.framework = 'CFNetwork'
		spec.frameworks = 'QuartzCore', 'CoreData'

4. ##### weak_frameworks: 如果在高版本的OS中调用新增的功能，还要保持低版本OS能够运行，就要使用weak_framwoks如果引用的某些类或者接口在低版本中并不支持，可以再运行时判断。
		spec.weak_framework = 'Twitter'		
5. ##### libraries使用的静态库 比如libz,sqlite3.0等,多个用逗号分开
		spec.ios.library = ‘xml2'
		spec.libraries = 'xml2', 'z'
		
6. ##### compiler_flags: 传递个编译器的标记列表
		spec.compiler_flags = '-DOS_OBJECT_USE_OBJC = 0' ， '-Wno-format'
				
7. ##### pod_target_xcconfig: flag添加到私有库的target Xcconfig文件中，只会配置当前私有库
		//user_target_xcconfig	会影响所有target的 Xcconfig，他会污染用户配置，所以不推荐使用，可能会导致冲突
		spec.pod_target_xcconfig  =  {  'OTHER_LDFLAGS'  =>  '-lObjC'  }
		spec.user_target_xcconfig  =  {  'MY_SUBSPEC'  =>  'YES'  }
		
     *注意:尽量使用pod_target_xcconfig，只会影响你编译的pod*
			
8. ##### prefix_header_file: 默认是true cocoapos会生成默认前缀.pch文件	
			
		//自定义前缀文件
		spec.prefix_header_file = false
		spec.prefix_header_file = 'iphone/include/prefix.pch'


9. ##### prefix_header_contents 向pod项目的前缀文件中添加内容
		spec.prefix_header_contents  =  '#import <UIKit / UIKit.h>'
		spec.prefix_header_contents  =  '#import <UIKit / UIKit.h>' , '#import <Foundation / Foundat			ion.h>'

10. ##### module_name							
11. ##### header_dir	
12. ##### header_mappings_dir
	
#### 四、文件操作 :podspec文件必须在根仓库文件中。文件路径也是相对于根仓库位置的

- 模式1：\*（检测文件名）  
		\* 匹配所有文件  
		c* 匹配以c开头的文件  
		*c 匹配以c结尾的文件  
		*c* 匹配以包括c的文件  

- 模式2：**
	递归匹配目录

- 模式3：？
	匹配任何一个字符

- 模式4：[set]
	匹配任何在set中的字符

- 模式5：{p, q}
	匹配p，或q


- 模式6：遗弃下一个元字符
		"JSONKit.?"    #=> ["JSONKit.h", "JSONKit.m"]  
		"*.[a-z][a-z]" #=> ["CHANGELOG.md", "README.md"]  
		"*.[^m]*"      #=> ["JSONKit.h"]  
		"*.{h,m}"      #=> ["JSONKit.h", "JSONKit.m"]  
		"*"            #=> ["CHANGELOG.md", "JSONKit.h", "JSONKit.m", "README.md"]  

1. ##### source_files：pod文件路径
	
  		spec.source_files = 'Classes/**/*.{h,m}’
		spec.source_files = 'Classes/**/*.{h,m}', 'More_Classes/**/*.{h,m}'

2. ##### public_header_files：公共头文件,这些头文件将暴露给用户的项目。如果不设置，所有source_files的头文件将被暴露

			spec.public_header_files  =  'Headers / Public / *.h'

3. ##### private_header_files.和public_header_files相反，指定不暴露的头文件
4. ##### vendored_frameworks：使用的三方framework
		spec.ios.vendored_frameworks = 'MyPod/Frameworks/MyFramework.framework’	//指定三方库的路径
		spec.vendored_frameworks = 'MyFramework.framework', ‘TheirFramework.framework'
5. ##### vendored_libraries：三方静态库 指明具体路径
		spec.ios.vendored_library = 'Libraries/libProj4.a’
		spec.vendored_libraries = 'libProj4.a', 'libJavaScriptCore.a'

6. ##### resource_bundles：资源文件
		s.ios.resource_bundle = { 'MapBox' => 'MapView/Map/Resources/*.png' }
		s.resource_bundles = {   'XBPodSDK' => ['XBPodSDK/Assets/**']}

7. ##### exclude_files:被排除的文件
		spec.ios.exclude_files = 'Classes/osx’
		spec.exclude_files = 'Classes/**/unused.{h,m}'
		
 #### 五、Subspecs 私有库模块

1. ##### subspec：


		//简单：
		subspec 'Twitter' do |sp|
  			sp.source_files = 'Classes/Twitter'	//指定子模块路径
		end
		subspec 'Pinboard' do |sp|
  			sp.source_files = 'Classes/Pinboard'
		end
		
		//复杂：
		Pod::Spec.new do |s|
  			s.name = 'RestKit'

  			s.subspec 'Core' do |cs|
    			cs.dependency 'RestKit/ObjectMapping'
    			cs.dependency 'RestKit/Network'
    			cs.dependency 'RestKit/CoreData'
  			end
 			s.subspec 'ObjectMapping' do |os|
  			end
		end

## 4.私有库创建
###创建私有 Spec Repo

####Spec Repo介绍

Spec Repo是所有的Pods的一个索引，就是一个容器，所有公开的Pods都在这个里面，它实际是一个远端的Git仓库，当你使用了Cocoapods后它会被clone到本地的~/.cocoapods/repos目录下，可以进入到这个目录看到master文件夹就是这个官方的Spec Repo了。这个master目录的结构是这个样子的

	.
	├── Specs
	    └── [SPEC_NAME]
	        └── [VERSION]
	            └── [SPEC_NAME].podspec
	
####创建Sepc Repo

在GitLab上创建一个名称叫<font color=red>ios\_specs</font>的仓库，然后执行命令，在本地~/.cocoapods/repos目录下会创建一个<font color=red>ios\_specs</font>的文件夹，如下：

	$ pod repo add ios_specs http://git@github.com:coderPoo/XBMarsSDK.git

###创建Pod项目工程

当我们需要自定义一个组件的时候，可以用CocoaPods提供的一个命令来创建，相应的命令如下：

	$ pod lib create <项目名称>

命令执行后会有一些问题，需要你操作，如下

	What language do you want to use?? [ Swift / ObjC ]
	 > ObjC
	
	Would you like to include a demo application with your library? [ Yes / No ]
	 > Yes
	
	Which testing frameworks will you use? [ Specta / Kiwi / None ]
	 > None
	
	Would you like to do view based testing? [ Yes / No ]
	 > No
	
	What is your class prefix?
	 > XB
	 
当你回答完问题后，项目工程就自动创建好并且打开了。

####问题
有时，当我们创建工程会报如下错误：

	/Users/targetcloud/.rvm/rubies/ruby-2.3.0/lib/ruby/site_ruby/2.3.0/rubygems/core_ext/kernel_require.rb:120:in `require': cannot load such file -- colored2 (LoadError)
	from /Users/targetcloud/.rvm/rubies/ruby-2.3.0/lib/ruby/site_ruby/2.3.0/rubygems/core_ext/kernel_require.rb:120:in `require'
	
解决方法：重新安装colored2，命令如下：

	$ gem uninstall colored2
	$ gem install colored2

###编辑Pod项目工程

#### Classes目录

我们编写代码的类文件都放在Classes目录下，并且在podspec文件中有相应的配置片段：

	s.source_files = 'XBPodSDK/Classes/**/*'   //工程源文件

#### Resources目录

需要往工程中添加资源的话，请按照如下步骤：

1. 配置podspec文件中有关资源的片段，去掉注释，如下：

		s.resource_bundles = {       //工程资源文件
	    'XBPodSDK' => ['XBPodSDK/Assets/**/*']
	  	}
	  
2. 在工程目录->Assets目录下创建一个文件夹，比如放图片的文件夹images
3. 执行pod install命令
4. 代码中获取资源的Bundle，可以写一个NSBundle的Category，如下：
	
		@implementation NSBundle (MyLibrary)
		+ (NSBundle *)my_myLibraryBundle {
			return [self bundleWithPath:[self my_myLibraryBundleURL]];
		}
		+ (NSURL *)my_myLibraryBundleURL {
			return [[NSBundle mainBundle] pathForResource:@"XBPodSDK" ofType:@"bundle"]
		}
		@end
		
#### 头文件的暴露和隐藏

在Classes目录下的Header文件，我们尽可能少的暴露给用户，所以header文件就需要分别配置成public和private两种，这个需要在podspec文件中配置，如下：

	s.public_header_files = 'CHLib/Classes/**/*.h'
	s.private_header_files = 'CHLib/Classes/Internal/*.h'

其中Internal目录是在Classes文件夹下，用于存在private的头文件

#### 库添加子分支

库可以根据不同的模块创建不同的子分支，使用时Podfile文件中可以指定只需要加载哪些模块，具体操作步骤如下：

1. 在Classes目录下创建对应模块的子目录
2. 在podspec文件中使用subsepc特性，如下：

		s.subspec 'NetWorkEngine' do |networkEngine|
	      networkEngine.source_files = 'Pod/Classes/NetworkEngine/**/*'
	      networkEngine.public_header_files = 'Pod/Classes/NetworkEngine/**/*.h'
	      networkEngine.dependency 'AFNetworking', '~> 2.3'
	  	end
	
	  	s.subspec 'DataModel' do |dataModel|
	      dataModel.source_files = 'Pod/Classes/DataModel/**/*'
	      dataModel.public_header_files = 'Pod/Classes/DataModel/**/*.h'
	  	end
3. 在Podfile文件中指定要加载哪些模块，如下：
	
		pod 'YOUR_SPEC', :subspecs => ['IDFA', 'IDFB']

#### Demo工程

当我们写好了组件，需要测试的时候，可以在Demo工程中根据测试用例写几个Demo，重要的是还需要编辑Podfile文件（[编辑Podfile](#jump)）。

### 提交Pod项目工程

#### remote 源文件
通过Cocoapods创建出来的目录本身就在本地的Git管理下，我们需要做的就是给它添加远端仓库，进入工程目录下，执行如下命令：

	$ git add .
	$ git commit -m "Initial Commit of Library"
	$ git remote add origin git@github.com:coderPoo/XBPodSDK.git
	$ git push origin master

<font color=red>注意：需要提交的文件包括：Classes目录、Resources目录和Demo工程目录下的文件、Podfile文件、Podfile.lock文件。不需要提交Pods/下的文件（技巧：可以修改.gitignore文件，打开Pods/的注释）</font>

#### 打tag

因为podspec文件中获取Git版本控制的项目还需要tag号，所以我们要打上一个tag，如下：

	$ git tag -m "first release" -a 1.0.0
	$ git push origin 1.0.0

###配置podspec文件

在创建好的Pod项目工程下，存在一个以工程名命名的podspec文件，podspec文件格式如下：

	Pod::Spec.new do |s|
	  s.name             = 'XBPodSDK'    //工程名
	  s.version          = '1.0.3'         //工程version
	  s.summary          = 'Login SDK'     //工程摘要
	  s.description      = "登录组件"       //工程描述
	  s.homepage         = 'https://github.com/coderPoo'      
	  s.license          = { :type => 'MIT', :file => 'LICENSE' }
	  s.author           = { 'coderPoo' => 'email.@qq.con' }
	  s.source           = { :git => 'https://github.com/coderPoo/XBPodSDK.git', :tag => s.version.to_s }  //tag的version要与工程version一致
	
	  s.ios.deployment_target = '7.0'    //工程target支持的最低系统版本
	
	  s.source_files = 'XBPodSDK/Classes/**/*'   //工程源文件
	  
	  s.resource_bundles = {       //工程资源文件
	    'XBPodSDK' => ['XBPodSDK/Assets/*.*']
	  }
	
	  s.public_header_files = 'XBPodSDK/Classes/**/*.h'   //工程公有头文件
	  s.frameworks = 'UIKit'        //工程依赖的frameworks
	  s.dependency 'AFNetwork'        //工程依赖的第三方库
	end

以上是podspec文件的部分格式，详细的配置请参考：[podspec参考](http://guides.cocoapods.org/syntax/podspec.html)

### 验证podspec文件

编辑完podspec文件后，需要验证一下这个文件是否可用，如果有任何Warning或者error都是不可以的，它就不能被添加到Spec Repo中，不过Xcode的warning是可以存在的，验证需要执行一下命令：

	$ pod lib lint
	
当看到

	-> XBPodSDK (1.0.3)
	XBPodSDK passed validation.
	
时，说明验证通过了，不过这只是这个podspec文件是合格的，不一定说明这个Pod是可以用的，我们需要再本地做一下验证

### 本地测试podspec文件

我们可以创建一个新的项目，在这个项目的Podfile文件中直接指定刚才创建编辑好的podspec文件，看是否可用。在Podfile中我们可以这样编辑，有两种方式

	platform :ios, '7.0'

然后执行pod install命令安装依赖，打开项目工程，可以看到库文件都被加载到Pods子项目中了，不过它们并没有在Pods目录下，而是跟测试项目一样存在于Development Pods/XBPodSDK中，这是因为我们是在本地测试，而没有把podspec文件添加到Spec Repo中的缘故。

在项目中编写代码，测试库文件无误后就可以开始下一步了，提交podspec到Spec Repo中

### 提交podspec到Spec Repo

向Spec Repo提交podspec文件需要完成两点，一个是podspec必须通过验证无误，再一个就是删除无用的注释（为了规范），提交podspec文件需要一个命令：

	$ pod repo push ios_specs XBPodSDK --allow-warnings --verbose --use-libraries --sources=https://github.com/CocoaPods/Specs
	
完成之后这个组件库就添加到我们私有的Spec Repo中了，可以进入到~/.cocoapods/repos/ios_specs目录下查看，在我们的Spec Repo远端仓库也有了一次提交。至此，我们整个组件库就已经制作完成了。
上面命令中的XBPodSDK是你具体需要提交的podspec文件
####备注 
为了解决每次提交podspec文件都需要输入很长命令的问题，本人写了一个shell脚本名字叫pod.sh:

	#!/bin/bash

	pod repo push ios_specs $1 --allow-warnings --verbose --use-libraries --sources=https://github.com/CocoaPods/Specs

1. 在自己的电脑中创建一个bin文件夹（一般放到Home目录下），把pod.sh放到bin文件夹下

2. 修改pod.sh权限，添加执行权限
 
		$ chmod 755 pod.sh

3. 修改环境变量，在打开~/.bash_profile文件，添加
	
		export PATH=$HOME/bin/:$PATH

4. 使得环境变量生效，输入命令：

		$ source ~/.bash_profile

5. 脚本使用：
	
		$ pod.sh xxxx.podspec

### 说明

1. 工程中podfile文件第三方库指定版本号不要用“~>”，而是要指定明确版本，例如：

		pod 'XBPodSDK', '1.4'
		
2. 自定义的组件要保证demo可用
3. pod update 要明确指定库的名称,例如：
	
		pod update XBPodSDK
		
4. 某个版本代码出错了，需要把这个tag给删除了，废弃这个版本，新的代码版本+1，并通知大家

