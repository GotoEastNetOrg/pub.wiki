# 提交规范说明

## 1. type 类型

`type` 是 commit 的类别
_主要以下几种标识：_
- **feat**: 新功能
- **fix**: 修复bug 
- **test**: 增加测试代码，完成单元测试

_其次以下几种标识：_
- **add**: 新的脚本或方法
- **update**: 方法或脚本等更新
- **chore**: 前段界面样式，代码规范等更改，日常更改
- **perf**: 性能优化

_源码版本维护：_
- **revert**: 撤销上一次的commit
- **marge**: 合并功能或模块提交（到dev或者main）
- **build**: 构建工具或构建过程等的变动

## 2. scope（可选） : 用于说明 commit 影响的范围，比如数据层、控制层、视图层等等，视项目不同而不同。

## 3. subject

`subject` 是对本次提交的简短描述，**不超过50个字符**。

## 3. 格式
- **type(scope) : subject**

# 提交参考
* feat Task #1: database daywork
* fix bug #3: FBUserActive 
