## 问题
### (1)整体来说,这部分到底在谈些什么? 
### (2)作者细部说了什么,怎么说的? 
### (3)这本书说得有道理吗?是全部有道理,还是部分有道理? 
### (4)这本书跟你有什么关系?
## 重点词
dynamic theming 
a clean API 
core Prism library
ViewPager hook
Pallette hook
Concepts: Setters, Filters, & Triggers
Setter factory
builder pattern

## 重点句
A Setter allows us to set the colour of a UI object.
A Filter allows us to modify a colour.
A Trigger is what triggers colour change events.

## 论述
Built-in setter of 4 UI Objects: FAB, Statusbar, TextView, ViewBackground
Extends setter for customized UI object
Multiple setters for a single UI object.
A single color -> Prism + Filter-> multi color variants for different UI components
Built-in filter of 3 effect: IdentityFilter, ShadeFilter(mix in black), TintFilter(mix in white),有库依赖,在Prism核心库不包含内建filters, 放到Palette和ViewPager扩展里.
Each Prism instance has zero or more Triggers -> cause a colour change
Each Prism instance has zero or more Setters -> be called in response to a colour change
Each Prism instance has zero or more Filters ->  transform the trigger colour before applying it 

## 答案
### (1)整体来说,这部分到底在谈些什么? 
### 安卓app动态切换界面颜色的实现方式.
### (2)作者细部说了什么,怎么说的? 
### Prism实现动态切换界面颜色,支持选定一个颜色后,Trigger出发换色操作,Prism实例内的Setters相应的修改各个UI对象的设置颜色调用.Filters先把输入的颜色和黑色或白色混合后得到变换后的颜色,提供给setter作为设置给UI对象的色值.
### (3)这本书说得有道理吗?是全部有道理,还是部分有道理? 
### 整体思路对简单换色规则的项目适用.对不同UI对象的色值差异无法由一个单一色值简单和黑或白叠加得来的,需要多个Prism实例.
### (4)这本书跟你有什么关系?
### 在动态修改UI色系的项目,可考虑直接使用.对其他UI对象的参数如字号, 布局样式等参数,可以借鉴扩展变色龙之其他Setters, Triggers, Filter系.