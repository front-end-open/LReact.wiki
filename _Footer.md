## virtual-element类别
- 原生DOM元素
- 自定义元素(react组件)

## DOM元素
> react里边通过virtual-dom的js对象来描述DOM元素，以js对象的方式，描述dom元素，可以很方便实现复用。这些元素不会真正渲染到页面，而是最终通过原生document方法创建标记的方式，做dom元素的绑定
> 注意没有方法提供对这个js描述对象的访问，他是不可变的描述对象