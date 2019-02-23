[上一节](https://github.com/FoXZilla/short-night/wiki/手动绘制一个-Component)的代码中我们手动实例化了 axisBody、eventMark、eventBody、eventAxis 4个 Component，可能你已经发现了，它们数据是有依赖次序的，且和它们 `draw()` 方法调用次序没有关系 —— EventBody 和 EventAxis 依赖于 EventMark 的 drawInfo，但是 EventMark 确应该排在最后被 `draw()`。

下边是 Short Night 中`Event/index.ts` 的 apply() 和 draw() 的源码：

```ts
async apply() {
    this.initMark();
    await this.mark.apply();

    this.initBody();
    await this.body.apply();

    this.initAxis();
    if (this.axis) await this.axis.apply();

    this.createBox();

    return super.apply();
}
draw() {
    this.body.draw();
    if (this.axis) this.axis.draw();
    this.mark.draw();

    return super.draw();
}
```

其中调用 Component 的次序是不是印证了我们的猜想？

同时你也可以看到，Short Night 引擎中的代码调用了很多“一看我就知道这个方法是做什么的”的方法。当一个主题想要完成的功能非常复杂，它就需要来重新其中部分的方法，比较常见的是重写`createElement()`来自定义 Component 生成的 DOM 节点。

比如，如果我希望在 EventBody 中，如果事件有截止时间，那么就把它显示出来。此时，我应该重写 EventBody 的 `createElement()`，代码如下：

```diff
import * as Engine from 'short-night';

export default class EventBody extends Engine.EventBody {
    theme = 'polar-day';
+
+   createElement() {
+       const flag = super.createElement();
+       const elt = this.element.querySelector('.date')!;
+
+       if (this.drawInfo.endDate) {
+           elt.innerHTML += `~ ${new Date(this.drawInfo.endDate).toLocaleDateString()}`;
+       }
+
+       return flag;
+   }

    draw() {
        const ctx = this.canvas.getContext('2d')!;
        const box = this.drawInfo.box;

        ctx.beginPath();
        ctx.fillStyle = '#eeeeee';
        ctx.fillRect(box.x, box.y, box.width, box.height);
        ctx.moveTo(
            this.drawInfo.markDrawInfo.target.x,
            this.drawInfo.markDrawInfo.target.y,
        );
        ctx.lineTo(
            this.drawInfo.markDrawInfo.target.x - this.drawInfo.offset.x,
            this.drawInfo.markDrawInfo.target.y,
        );
        ctx.stroke();

        return super.draw();
    }
}
```

显示效果如下：

![Rewrite createElement](https://user-images.githubusercontent.com/13781420/52523456-9ff38d00-2ccc-11e9-898d-2485cb2e3304.png)

`.createElement()`方法的目的是创建一个 DOM 节点填充`this.element`。上边的重写方法中，我们调用了`super.createElement()`保存其返回值并最终返回出去，这是因为 Short Night 中很多方法都要求**子类中必须调用父类的方法，并返回相同的返回值**。你可以通过如下两种方式来实现类似于`beforeCreateElement`和`afterCreateElement`的效果：

```ts
createElement() {
    const flag = super.createElement();
    // 在 this.element 创建后做点什么
    return flag;
}

createElement() {
    // 在 this.element 创建前做点什么
    return super.createElement();
}
```

返回值的校验主要是为了防止 Timeline 开发者忘记调用`super.xxx()`。