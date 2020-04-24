### v-cloak 
解决插值表达式闪烁的问题
### v-text 
会覆盖元素中原本的内容，但是插值表达式只会替换自己的这个占位符，不会把整个元素的内容清空
### v-html 
会覆盖元素中原本的内容，但是内容会当做html表示。
### v-bind 缩写是：
指令可以被简写为（：要绑定的属性），v-bind中可以写合法的JS表达式
### v-on缩写是@
用于绑定事件的v-on：click=“show” =====@click
v-on:mouseover
### v-model
可以实现表单元素和model中数据的双向数据绑定   
只能用在 表单元素中  
input(radio,text,address,email...) select checkbox textarea
