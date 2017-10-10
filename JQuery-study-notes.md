## JQuery API

+ ####  选择器 ####
1. `jQuery( "[attribute|='value']" )`：属性值为`value`或以`value-`开头
2. `jQuery( "[attribute$='value']" )`：属性值以`value`结尾，并且对大小写敏感
3. `jQuery( "[attribute*='value']" )`：属性值中包含`value`这个substring，anywhere都OK
4. `jQuery( "[attribute~='value']" )`：属性值中包含`value`这个word，anywhere都OK，要以空格与其前后的其他word隔开
5. `jQuery( "[attribute^='value']" )`：属性值以`value`开头
6. `jQuery( ":checkbox" )`：equal to `[type="checkbox"]` and input:checkbox. for a better performance, use `[type="checkbox"]`
7. 
+ ####  CSS ####
1. `.addClass()` (`removeClass()`用法与其一样)

    - `.addClass(className)`
    - `.addClass(function(Int index, String currentClassName){})`,function return的是要新加入的className。eg:ul下有三个li，第二个li有属性`class="red"`，li经如下addClass后，第二个li的class属性变为`class="red item-1"`，其他li的class属性不变。
        ```jquery
        $("ul li").addClass(function(index,curClassName){
            if(curClassName==="red"){
                return "item-"+index
            }
        });
        ```
2. 
