```
import 'imoney/src/module';
```
##### 配置

`$.config(object)`,object有3个可选参数如下：


<table>
    <thead>
        <tr>
            <th>参数</th>
            <th>描述</th>
            <th>默认值</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>waitSeconds</td>
            <td>设置认为模块加载失败的秒数</td>
            <td>7</td>
        </tr>
        <tr>
            <td>baseUrl</td>
            <td>基础路径</td>
            <td>'./'</td>
        </tr>
        <tr>
            <td>paths</td>
            <td>映射那些不直接放置于baseUrl下的模块名</td>
            <td>{}</td>
        </tr>
        <tr>
            <td>urlArgs</td>
            <td>url参数，例如时间戳、查询参数</td>
            <td></td>
        </tr>
    </tbody>
</table>

    urlArgs: "bust=" +  (new Date()).getTime()

例如：

    $.config({
        //基础路径
        baseUrl:'module/'
    })

##### 定义模块

例如：新建`module.js`，`module.js`依赖`run.js`，则

    $.define(["run"],function(run) {
        console.log("module");
        return {
            color: "red",
            size: "unisize"
        }
    });

##### 使用模块

例如：依赖module.js，

    $.require(["module"],function(module){
        console.log(module.color+'----'+module.size)
    })