## JQuery API

+ ####  选择器 ####
1. `jQuery( "[attribute|='value']" )`：属性值为`value`或以`value-`开头
2. `jQuery( "[attribute$='value']" )`：属性值以`value`结尾，并且对大小写敏感
3. `jQuery( "[attribute*='value']" )`：属性值中包含`value`这个substring，anywhere都OK
4. `jQuery( "[attribute~='value']" )`：属性值中包含`value`这个word，anywhere都OK，要以空格与其前后的其他word隔开
5. `jQuery( "[attribute^='value']" )`：属性值以`value`开头
6. `jQuery( ":checkbox" )`：equal to [type="checkbox"] and input:checkbox. for a better performance, use [type="checkbox"]
7. 
