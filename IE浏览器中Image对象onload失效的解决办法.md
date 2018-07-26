var img = new Image();
img.src = "test.gif";
img.onload = function(){
    alert(this.src);
    //other      
};
IE 无法运行
原理如下：
图片下载时，浏览器会把图片缓存起来，再次加载此图片时就会从缓冲区里加载。
那么如果图片已经在缓存区了，是不是从缓冲区里加载的图片就不触发onload事件呢？
测试……

var img = new Image();
img.onload = function(){
    alert(this.src);
    //other    
};
img.src = "test.gif";

测试成功！

结论：应该把onload写到src前面，先告诉浏览器图片加载完要怎么处理，再让它去加载图片。 所以，不是IE浏览器不会触发onload事件，而是因为加载缓冲区的速度太快，在没有告诉它加载完要怎么办时，它已经加载完了。反过来说，firefox明显更智能一些，加入onload事件后，firefox浏览器会检测缓冲区是否已经有此图片，有的话直接就触发此事件！