
通过require引入基础数据类型时，属于复制该变量。
通过require引入复杂数据类型时，数据浅拷贝该对象。
出现模块之间的循环引用时，会输出已经执行的模块，而未执行的模块不输出（比较复杂）
CommonJS模块默认export的是一个对象，即使导出的是基础数据类型

不管是基础（复杂）数据类型，都只是对该变量的动态只读引用。动态在于一个模块中变量的变化会影响到另一个模块；只读在于从某个模块引入一个变量时，不允许修改该变量的值。对于复杂数据类型，可以添加属性和方法，但是不允许指向另一个内存空间。

出现模块之间的循环引用时，只要模块存在某个引用，代码就能够执行。

import静态编译，import的地址不能通过计算
require就可以，例如 const url = "a" + "b";
Import url 直接报错了
require(url)不会报错
所以require都会用在动态加载的时候

import a from './a' import的时候，后面的url是定死的，你不能改变； 但是如果你在用require的时候，你这里是可以用变量来进行require，例如 let url = dev; if (ENV === 'test') url = 'test'; const a = require(url);