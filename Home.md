---
title: 前端部署流程
order: 0
---

## 目录

* [相关前端优化规则](#相关前端优化规则)
* [febu功能](#febu功能)
* [约定规则](#约定规则)
* [集成Jenkins](#集成Jenkins)
* [未来功能](#集成Jenkins)

## 相关前端优化规则

* 减小HTTP请求数
* 减少文件大小：min, gzip
* 静态资源缓存：划分主域，缓存，禁cookie

## febu功能

* [发布到测试环境](#发布到测试环境)
* [发布到生产环境](#发布到生产环境)
* [回滚](#回滚)

### 发布到测试环境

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
	opt is AMD
		src->>build: js: optimize
		build->>development: 复制js
	end
	src->>development: VM: 替换静态资源链接
	development->>development: 后处理
```

### 发布到生产环境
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
```
sequenceDiagram
	production->>production: git.checkout
```

## 约定规则

* inc
* _group
* _inline
* _compress
* AMD

## 集成Jenkins

0. 配置node.js
0. 导入环境变量
0. node shell
```markup
git clone https://github.com/holyzfy/febu
npm install
gulp development --repo https://github.com/holyzfy/trygit ## 示例 发布到测试环境
```

## 未来功能

* 组件化
* 推送
* 本地调试生产环境的静态资源
