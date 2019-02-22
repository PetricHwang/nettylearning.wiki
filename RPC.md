- RPC: Remote Procedure Call, 远程过程调用，很多RPC框架是跨语言的。
1. 定义一个接口说明文件：描述了对象（结构体）、对象成员、接口方法等一系列信息。
1. 通过RPC框架所提供的编译器，将接口说明文件编译成具体语言文件。
1. 在客户端与服务端分别引入RPC编译器所生成的文件，即可调用本地方法一样远程调用方法。


## 安装Proto Buf
1. [https://github.com/protocolbuffers/protobuf/releases](https://github.com/protocolbuffers/protobuf/releases)
1. [protoc-3.7.0-rc1-win64.zip](https://github.com/protocolbuffers/protobuf/releases/download/v3.7.0rc1/protoc-3.7.0-rc1-win64.zip)
1. [protobuf-java-3.7.0.zip](https://github.com/protocolbuffers/protobuf/releases/download/v3.7.0rc1/protobuf-java-3.7.0.zip)
1. 配置环境变量 > 
   PROTOBUF_HOME:D:\protobuf\protoc-3.7.0-rc1-win64；PATH: %PROTOBUF_HOME%\bin; cmd 
   -> protoc --version
1. 项目中引入protobuf-java依赖 >https://search.maven.org/artifact/com.google.protobuf/protobuf-java/3.7.0-rc1/bundle\
1. 顺便把移动端（protobuf-java-util）依赖配上
1. [study](https://developers.google.com/protocol-buffers/docs/javatutorial?hl=zh-CN)