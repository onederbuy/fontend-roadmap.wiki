## Node更换版本需要做内存泄露监测测试

**问题说明：** 在某个版本替换了Node版本，造成服务器每隔48小时左右崩溃一次，经过测试发现是该版本node有内存泄漏现象。

**测试方法：** 更新Node版本之后观察服务器内存是否有持续异常增长现象。

## Node Express错误处理函数误用

**问题说明：** 在服务后台使用了新的代码检查工具之后，清理了express use midware中的无用参数`next`，造成函数签名变化，运行期崩溃。

常用use midware代码示例如下：
```
app.use(function(req, res, next) {
  res.send('Hello World');
});
```
错误处理midware代码示例如下：
```
app.use(function(err, req, res, next) {
  console.error(err.stack);
  res.status(500).send('Something broke!');
});
```
**Even if you don’t need to use the next object, you must specify it to maintain the signature.**
官网说明见[这里](http://expressjs.com/en/4x/api.html#app.use)

## 资源使用集中管理，合理分配，勿滥用

**问题说明：** 在项目中我们使用了npm的redis包[见这里](https://www.npmjs.com/package/redis)操作redis数据库， 在使用的时候参照官方示例，链接redis并访问相关数据，在服务器访问量增加以后，服务器报`EMFILE`错误，即进程无可用文件句柄，原因就是建立了过多的链接且没有释放。

**解决方案：** 在使用node或任何脚本语言写后台服务的时候，对于资源的访问都应当是谨慎的，应当通盘考虑，合理分配，尤其是网络链接，文件操作都要考虑。