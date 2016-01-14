## 问题&答案
### (1)整体来说,这部分到底在谈些什么? 
通过trigger+在ViewPagerAdapter实现provider接口,使ViewPager根据当前位置改变,触发页面UI对象颜色变化.
### (2)作者细部说了什么,怎么说的? 
### (3)这本书说得有道理吗?是全部有道理,还是部分有道理? 
### (4)这本书跟你有什么关系?

## 重点词
## 重点句
## 论述
A Trigger sits in front of the Prism instance.
ViewPagerTrigger will trigger colour changes in response to user interactions with a ViewPager.
the Adapter for the ViewPager implement the ColourProvider interface for each position.
the ColourProvider interface provide colour information.
extending an Adapter to provides an RGB colour value.
hook ColorProvider implement up to the Prism ViewPagerTrigger
add the Trigger into Prism instance