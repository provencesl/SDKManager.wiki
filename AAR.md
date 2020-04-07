### Android SDK导出AAR，作为插件导入Unity，然后利用Unity生成APK。

1. 制作android project
1. 修改build.gradle配置
1. 打包aar
1. 混淆打包aar
1. jar包导出
1. 在其他的android工程引入aar
1. 导入unity项目
1. 运行unity3d输出apk包

此种方式比较简单，将SDK的AAR包拷贝到游戏工程的libs下，并且在Gradle中添加AAR依赖。
在Manifest清单中，将自己注册信息拷贝到游戏工程直接打包