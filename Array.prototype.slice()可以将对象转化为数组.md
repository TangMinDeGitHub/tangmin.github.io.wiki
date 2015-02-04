Array.prototype.slice()可以将对象转化为数组
//在IE8之前的版本无效
var arrayOfNodes = Array.prototype.slice.call(someNode.childNodes,0); 
 //以下代码在所有的浏览器中都兼容
function convertToArray(nodes){ 
    var array = null; 
    try { 
        array = Array.prototype.slice.call(nodes, 0);
    } catch (ex) {  //针对非ie浏览器
        array = new Array(); 
        for (var i=0, len=nodes.length; i < len; i++){ 
            array.push(nodes[i]); 
        } 
    } 
 
    return array; 
} 