使用hornbill框架

nest为框架部分
可修改的部分为 
nest/server/config/etc.json
onPort int{4} 服务端口
）

nest/server/config/session.json
memcache ip，端口

nest/server/config/virtual_host.json
域名对应的app文件夹


apps 下 demo app
目录结构为
controller 路由入口
model   业务模块
view    显示模版
static  静态文件


网站入口为 http://域名/chart 对应 apps/demo/controller/chart.js

controller 基本结构

var controlFns = {
	'index' : function(){
		this.bindDefault()  //注册默认调用 对应model/defaultController.js
		this.listenOn( somefunc, 'model')('a') //调用 somefunc 参数为'a' 结果放入data.model
												//listenOn的调用是并发执行 可以一条都不写 直接调用this.listenOver
												//并发调用后端建议使用bridgeMuch 方式注册 
		this.listenOver(function(data){  //注册调用全部完成后 数据在data下
			data._CSSLinks = ['chart']  //修改数据
			this.render('chart.html' , data) //渲染模版
		})
	}
}
exports.__create = controller.__create(controlFns)