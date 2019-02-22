## git submodule 
> 不推荐，分支切换产生混乱，修改中间项目，推回远程，别人拉取中间项目会出问题
  - git仓库里的一个仓库

```
Protobuf: *.proto文件

ServerProject: Protobuf-Java

    Protobuf-Java: proto文件编译生成的java代码

ClientProject: Protobuf-Java
```

## git subtree
> 推荐

```
Protobuf: *.proto文件

ServerProject: Protobuf-Java

    Protobuf-Java: proto文件编译生成的java代码

ClientProject: Protobuf-Java
```

## branch
  - develop
  - test 产品经理、测试进行相关的测试；与master环境尽量保持一致
  - master 生产环境