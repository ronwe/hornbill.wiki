controller支持两种注册方式
1是常规入口

	var controlFns = {
		'index' : function(){
			var BE = {
				'abc' : '/hello'
			}
			this.bridgeMuch(BE)
				this.bindDefault(BE)
				this.listenOver(function(data){
						data.bcd = true
						this.render('模版路径' , data)
						})
		},
		'mock: function(){
			this.autoGenMock(true) //第一次调用后会自动生成mock数据
				this.bridgeMocks({
						'abc' : '/abc_fake.json' ／／会调用mock文件夹下这个文件代替真正接口调用，生产模式自动关闭(config/etc.json 下mockOff = true)
						})
			var BE = {
				'abc' : '/hello'
			}
			this.bridgeMuch(BE)
				this.bindDefault(BE)
				this.listenOver(function(data){
						data.bcd = true
						this.render('模版路径' , data)
						})

		},
		'ajax': function(){
			this.ajaxTo('/hello') //ajax接口
		},
		'__call' : function(id ,action){

			／／魔术方法 其它未匹配到的会进入这里，此方法会有两个参数，第二个
		}


	}

	exports.__create = controller.__create(controlFns)

---

2是转发入口（hornbill不支持文件处理操作，通过转发可让后端实现，转发性能也更高）


	exports.__pipe = {
		'index' : {
			"url" : "／后端path"
				,"host" : "后端ip或域名,这里也可以写api.json配置的短域名"
				,"port" : "后端端口"
				,"headers" :null 增加的头信息
		}
	}