# 前端部署流程

## 目录

* [相关前端优化规则](#相关前端优化规则)
* [febu部署流程](#febu部署流程)
* [约定规则](#约定规则)
* [集成Jenkins](#集成jenkins)
* [其他](#其他)
* [TODO](#todo)

## 相关前端优化规则

* 减少HTTP请求数
* 减小文件大小：min, gzip
* 静态资源缓存：域名分区，缓存，禁cookie

## febu部署流程

* [发布到测试环境](#发布到测试环境)
* [发布到生产环境](#发布到生产环境)
* [回滚](#回滚)

### 发布到测试环境
[查看图片](https://cdn.rawgit.com/holyzfy/d648767580c9c3daafda/raw/0db8437ddac6fd8d5a6d28eb3b5cda0a71cc7a72/febu_development.svg)
```
sequenceDiagram
    participant 远程仓库
    participant src
    participant build
    participant development
    opt 未初始化
        远程仓库->>src: git clone
    end
    远程仓库->>src: git pull
    src->>src: git.checkout
    src->>development: 复制静态资源
    opt AMD
        src->>build: js: optimize
        build->>development: 复制js
    end
    src->>development: VM: 替换静态资源链接
    development->>development: 后处理
```

### 发布到生产环境
[查看图片](https://cdn.rawgit.com/holyzfy/d648767580c9c3daafda/raw/2c61f64ca1abae914e7d6a1836c016e4065cbd8d/febu_production.svg)
```
sequenceDiagram
    participant 远程仓库
    participant src
    participant build
    participant production
    opt 未初始化
        远程仓库->>src: git clone
    end
    远程仓库->>src: git pull
    src->>src: git.checkout
    src->>production: 除js、css的静态资源：打版本
    src->>build: css: 替换静态资源内链
    build->>production: 压缩，打版本
    alt AMD
        src->>build: js: optimize
        build->>production: 打版本
        src->>build: config.js: 替换paths值
        build->>production: 压缩，打版本
    else 非AMD
        src->production: js: 压缩，打版本
    end
    src->>build: VM: 替换静态资源内链
    build->>production: 处理特殊标记
    Note right of build: _group, _inline, _compress<br/>
    build->>production: 复制VM
    production->>production: 后处理
```

### 回滚
[查看图片](https://cdn.rawgit.com/holyzfy/d648767580c9c3daafda/raw/73390e075e0e5ad21a7227c6a971bcd9c2940287/febu_rollback.svg)
```
sequenceDiagram
    production->>production: git.checkout
```

## 约定规则
**项目根目录**：符合AMD规范的项目，www作为项目根目录（[示例](https://github.com/holyzfy/amd_template)）；其他情况时，仓库根目录作为项目根目录

**inc**：inc目录存放模板碎片，模板碎片里的静态资源路径是相对于项目根目录

**生产环境**：模板文件里script，link标签可以使用以下属性

| 属性 | 描述 |
| :------- | :-------- |
| _group | 合并多个标签的外部资源 |
| _inline | 把静态资源的内容直接输出到页面 |
| _compress | 与_inline配合使用，输出压缩后的内容 |


### _group示例

对于同一个页面，_group值一样的link标签合并到一起，_group值一样的script标签合并到一起

原始代码
```html
<link rel="stylesheet" href="style/common.css" _group="all">
<link rel="stylesheet" href="style/index.css" _group="all">
```
处理后
```html
<link rel="stylesheet" href="//img1.febucdn.com/my_project/style/all.f9e3196e67.css">
```
### _inline和_compress示例
原始代码
```html
<script src="js/config.js" _inline _compress></script>
```
处理后
```html
<script>
require.config({waitSeconds:0,shim:{highcharts:["jquery"],highcharts_more:["highcharts"],url:{exports:"url"},"jquery.pagination":["jquery"],"jquery.event.drag":["jquery"],"jquery.validate":["jquery"],"jquery.validate_common":["jquery.validate"]},paths:{arttemplate:"//img1.febucdn.com/f2e/my_project/js/arttemplate-404a5647dd",common:"//img1.febucdn.com/f2e/my_project/js/common-77fc0b9010",detail:"//img1.febucdn.com/f2e/my_project/js/detail-35cbe12497"}});
</script>
```

## 集成Jenkins

### 系统配置

0. 配置node.js

    | 别名 | 安装目录 |
    | ---- | ------ |
    | nodejs | /usr/local/bin |

0. 配置环境变量

    | 键 | 值 | 
    | --- | --- | 
    | DEBUG | febu* |

### 项目配置

0. 源码管理

    Git
    
    | Repository URL | Branches to build |
    | -------------- | ----------------- |
    | https://github.com/holyzfy/febu | */master |

0. 构建环境

    * [x] Provide Node & npm bin/ folder to PATH

    install: 选择 nodejs

0. 构建
    
    Execute shell
    ```markup
    git clone https://github.com/holyzfy/febu
    npm install
    gulp development --repo https://github.com/holyzfy/trygit ## 示例 发布到测试环境
    ```

## 其他
如果需要febu忽略某些文件或目录，请在**项目根目录**创建`febu.json`文件。

* 文件内容需要是合法的JSON格式
* 填写ignore字段，目录以/结尾

febu.json示例

```json
{
    "ignore": [
        "test/",
        "demo.html"
    ]
}
```

## TODO

* 推送
* 本地调试生产环境的静态资源