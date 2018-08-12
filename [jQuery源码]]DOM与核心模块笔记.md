### innerHTML的缺陷

对于节点的创建innerHTML是一个很高效的接口。jQuery在节点操作上使用了innerHTML，创建效率上来说至少比createElement快了2-10倍不等，而且还能一次性生成一堆的节点，但是随之而来就有一些兼容性问题，

我总结了有以下几点，当然兼容上也结合了jQuery的解决方案。

1. IE会对用户字符串进行trimLeft操作，用户可能的本意就是需要空白

2. IE8有些元素innerHTML是只读

3. IE会忽略开头的无作用域元素

4. 大多情况下不执行script脚本,当然如果支持defer的IE9之前的浏览器除外

5. 一些标签不能作为div的子元素，如tr,tb, col等

jQuery的节点操作最终是需要转化成文档碎片也就是要通过buildFragment()方法处理的，所以innerHTML兼容的修复也自然在buildFragment方法中。

1：首先无作用域的问题，通过文档碎片创建一个div的包含容器，让所有的元素都被div元素给包含起来，包括script，style等无作用域的元素，很好的解决了

`tmp = tmp || fragment.appendChild(context.createElement("div"));`

`tmp.innerHTML = elem`

2：针对不支持innerHTML属性的元素，给单独提出来，通过正则抽出来这个节点名字去处理

```
wrapMap = ｛
     tr: [2, "<table><tbody>", "</tbody></table>"],
｝
tag = /<([\w:]+)/.exec(‘<tr>慕课网</tr>’)
wrap = wrapMap[tag] || wrapMap._default;
tmp.innerHTML = wrap[1] + elem.replace(rxhtmlTag, "<$1></$2>") + wrap[2];
```

如果遇到wrapMap[‘tr’]的标签就会自动包装一层节点，这样达到支持。

### 事件体系结构

jQuery事件的流程图

![jQuery事件的流程图](http://img.mukewang.com/54c89def0001c19105810528.jpg)

模拟jQuery的整个事件流程绑定到执行

1. 通过on绑定

2. 通过dispatch派发

3. 通过fix修正事件对象

```
//事件缓存
//用来代替jquery的data缓存
var eventCache = {};

var $$ = ajQuery = function(selector) {
	return new ajQuery.fn.init(selector);
}
ajQuery.fn = ajQuery.prototype = {
	name: 'aaron',
	init: function(selector) {
		this.selector = selector;
		this[0] = document.querySelectorAll(selector)[0]
		return this;
	},
	constructor: ajQuery
}
ajQuery.fn.init.prototype = ajQuery.fn

ajQuery.event = {
	//增加事件
	add:function(elem, types, handler){
		var eventHandle = function(e) {
			return ajQuery.event.dispatch.apply(elem, arguments)
		};
		//把用户的回调，放到缓存中
		eventCache['handler'] = handler
		if (elem.addEventListener) {
			elem.addEventListener(types, eventHandle, false);
		}
	},

	//派发事件
	dispatch:function(event){
		//修正事件对象
		event = ajQuery.event.fix(event);
		//var handlerQueue = ajQuery.event.handlers.call(this, event, eventCache['handler']);
		eventCache['handler'].call(this,event)
	},

	//执行事件句柄
	handlers: function(event, handlers) {
		var handlerQueue = [];
		handlerQueue.push({
			elem: this,
			handlers: handlers.slice(delegateCount)
		});
	},
	//修正事件对象
	fix:function(event){
		//原始事件引用
		var originalEvent = event;
		//鼠标事件对象的属性
		var props= "altKey bubbles cancelable ctrlKey currentTarget eventPhase metaKey relatedTarget shiftKey target timeStamp view which button buttons clientX clientY offsetX offsetY pageX pageY screenX screenY toElement".split(" ");

		//创建事件对象
		var event = new ajQuery.Event(originalEvent);

		//混入事件属性
		i = props.length;
		while (i--) {
			prop = props[i];
			event[prop] = originalEvent[prop];
		}
		return event
	}
}

function returnTrue() {
	return true;
}

function returnFalse() {
	return false;
}

//模拟出事件对象
//增加调用判断方法
ajQuery.Event = function(src, props) {
	if (src && src.type) {
		this.originalEvent = src;
		this.type = src.type;
		this.isDefaultPrevented = src.defaultPrevented ||
			src.defaultPrevented === undefined &&
		src.returnValue === false ?
			returnTrue :
			returnFalse;
	} else {
		this.type = src;
	}
	this.timeStamp = src && src.timeStamp || jQuery.now();
	this[jQuery.expando] = true;
};

ajQuery.Event.prototype = {
	isDefaultPrevented: returnFalse,
	isPropagationStopped: returnFalse,
	isImmediatePropagationStopped: returnFalse,
	preventDefault: function() {
		var e = this.originalEvent;
		this.isDefaultPrevented = returnTrue;
		if (e && e.preventDefault) {
			e.preventDefault();
		}
	},
	stopPropagation: function() {
		var e = this.originalEvent;
		this.isPropagationStopped = returnTrue;
		if (e && e.stopPropagation) {
			e.stopPropagation();
		}
	},
	stopImmediatePropagation: function() {
		var e = this.originalEvent;
		this.isImmediatePropagationStopped = returnTrue;
		if (e && e.stopImmediatePropagation) {
			e.stopImmediatePropagation();
		}
		this.stopPropagation();
	}
};


ajQuery.fn.on = function(types, fn) {
	//参数过滤
	//...............
	ajQuery.event.add(this[0], types, fn);
}
```

![委托处理](http://img.mukewang.com/547d98b9000106a307530410.jpg)
