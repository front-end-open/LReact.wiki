## virtual-element类别
- 原生DOM元素
- 自定义元素(react组件)

## DOM元素
> react里边通过virtual-dom的js对象来描述DOM元素，以js对象的方式，描述dom元素，可以很方便实现复用。这些元素不会真正渲染到页面，而是最终通过原生document方法创建标记的方式，做dom元素的绑定
> 注意没有方法提供对这个js描述对象的访问，他是不可变的描述对象

```js
// 列入对原生dom元素的描述对象
/*
  现在描述这样一个html结构
  <button>
   <em>Confirm</em>
  </button>
*/ 
  
{
  type: 'button',
  props: {
    className: 'btn btn-blue'
    children: [
     {
       type: 'em',
       props: {
         children: 'Confirm'
       }
     }
    ]
  }
}
```
## 组件元素
> 在上述的条件下，对于DOM元素的描述，可以再一次封装一个通用方法，即函数式组件。
```js
function Button({color, text}) {
  return {
    type: 'button',
    props: {
      className: 'btn btn-blue'
      children: [
      {
        type: 'em',
        props: {
          children: 'Confirm'
        }
      }
     ]
   }
 }
}
```
// 此时的方法，又可以作为一个元数而存在,即`Button`类型，再次采用对象方式描述描述这个函数组件
```js
{
  type: Button,
  props: {
   color: 'bule',
   children: 'Confirm'
  }
}
```



