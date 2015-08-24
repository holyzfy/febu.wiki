# 在mongo命令行里初始化一个项目
	
示例

	mongo

	use febu

	var project = {
		repo: 'https://github.com/holyzfy/trygit',
		development: {
			web: '//qa.developer.test.com/f2e/trygit/'
		},
		production: {
			web: '//img1.testcdn.com/f2e/trygit/'
		}
	}

	db.projects.insert(project)

## 字段说明
* repo: 项目仓库地址
* development: 测试环境配置
* production: 生产环境配置
* web: 静态资源前缀


## 其他

如果静态资源前缀省略了协议`http(s):`，[在ie7&8里会导致样式表重复下载（无缓存的情况下）](http://www.stevesouders.com/blog/2010/02/10/5a-missing-schema-double-download/)