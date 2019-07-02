# 1. 组件与模板
## 1.2 模板语法
HTML 是 Angular 模板的语言。几乎所有的 HTML 语法都是有效的模板语法。 但值得注意的例外是 <script> 元素，它被禁用了，以阻止脚本注入攻击的风险。

### 插值表达式 {{...}}
> 把属性名包裹在双花括号里放进视图模板，如 {{myHero}}。
> Angular 自动从组件中提取 title 和 myHero 属性的值，并且把这些值插入浏览器中。当这些属性发生变化时，Angular 就会自动刷新显示。

### 模板表达式

表达式的上下文可以包括组件之外的对象。 比如模板输入变量 (let customer)和模板引用变量(#customerInput)。
```
<ul>
  <li *ngFor="let customer of customers">{{customer.name}}</li>
</ul>

<label>Type something:
  <input #customerInput>{{customerInput.value}}
</label>
```
模板变量是最优先的，其次是指令的上下文变量，最后是组件的成员。

当使用模板表达式时，请遵循下列指南：
1. 没有可见的副作用

    模板表达式除了目标属性的值以外，不应该改变应用的任何状态。
    这条规则是 Angular “单向数据流”策略的基础。 永远不用担心读取组件值可能改变另外的显示值。 在一次单独的渲染过程中，视图应该总是稳定的。
    最好使用幂等的表达式，因为它没有副作用，并且能提升 Angular 变更检测的性能。

1. 执行迅速
    
    Angular 会在每个变更检测周期后执行模板表达式。 变更检测周期会被多种异步活动触发，比如 Promise 解析、HTTP 结果、定时器时间、按键或鼠标移动。
    表达式应该快速结束，否则用户就会感到拖沓，特别是在较慢的设备上。 当计算代价较高时，应该考虑缓存那些从其它值计算得出的值。

1. 非常简单

    虽然也可以写复杂的模板表达式，不过最好避免那样做。
    属性名或方法调用应该是常态，但偶然使用逻辑取反 ! 也是可以的。 其它情况下，应该把应用程序和业务逻辑限制在组件中，这样它才能更容易开发和测试。

模板表达式应该返回目标属性所需类型的值。 如果目标属性想要个字符串，就返回字符串。 如果目标属性想要个数字，就返回数字。 如果目标属性想要个对象，就返回对象。

### 模板语句

板语句用来响应由绑定目标（如 HTML 元素、组件或指令）触发的事件。
```
<button (click)="deleteHero()">Delete hero</button>
```
语句上下文可以引用模板自身上下文中的属性。 在下面的例子中，就把模板的 $event 对象、模板输入变量 (let hero)和模板引用变量 (#heroForm)传给了组件中的一个事件处理器方法。
```
<button (click)="onSave($event)">Save</button>
<button *ngFor="let hero of heroes" (click)="deleteHero(hero)">{{hero.name}}</button>
<form #heroForm (ngSubmit)="onSubmit(heroForm)"> ... </form>
```
模板上下文中的变量名的优先级高于组件上下文中的变量名。在上面的 deleteHero(hero) 中，hero 是一个模板输入变量，而不是组件中的 hero 属性。
模板语句不能引用全局命名空间的任何东西。比如不能引用 window 或 document，也不能调用 console.log 或 Math.max。

### HTML attribute 与 DOM property 的对比：

```
<button [disabled]="isUnchanged">Save</button>
```
直觉告诉你，你正在绑定按钮的 disabled attribute。 并把它设置为组件的 isUnchanged 属性的当前值。
但你的直觉是错的！日常的 HTML 思维模式在误导着你。 实际上，一旦开始数据绑定，就不再跟 HTML attribute 打交道了。 这里不是设置 attribute，而是设置 DOM 元素、组件和指令的 property。

要想理解 Angular 绑定如何工作，重点是搞清 HTML attribute 和 DOM property 之间的区别。
attribute 是由 HTML 定义的。property 是由 DOM (Document Object Model) 定义的。
   * 少量 HTML attribute 和 property 之间有着 1:1 的映射，如 id。
   * 有些 HTML attribute 没有对应的 property，如 colspan。
   * 有些 DOM property 没有对应的 attribute，如 textContent。
   * 大量 HTML attribute 看起来映射到了 property…… 但却不像你想的那样！

模板绑定是通过 property 和事件来工作的，而不是 attribute。
在 Angular 的世界中，attribute 唯一的作用是用来初始化元素和指令的状态。 当进行数据绑定时，只是在与元素和指令的 property 和事件打交道，而 attribute 就完全靠边站了。

### 绑定目标
#### 属性绑定 ( [属性名] )

最常用的属性绑定是把元素属性设置为组件属性的值:

`<img [src]="heroImageUrl">`

设置指令的属性：

`<div [ngClass]="classes">[ngClass] binding to the classes property</div>`

设置自定义组件的模型属性（这是父子组件之间通讯的重要途径）：

`<app-hero-detail [hero]="currentHero"></app-hero-detail>`

一次性字符串初始化:

* 当满足下列条件时，应该省略括号：
* 目标属性接受字符串值。
* 字符串是个固定值，可以直接合并到模块中。
* 这个初始值永不改变。

`<app-hero-detail prefix="You are my" [hero]="currentHero"></app-hero-detail>`

内容安全

假设下面的恶意内容
```
evilTitle = 'Template <script>alert("evil never sleeps")</script>Syntax';
```
Angular 数据绑定对危险 HTML 有防备。 在显示它们之前，它对内容先进行消毒。 不管是插值还是属性绑定，都不会允许带有 script 标签的 HTML 泄漏到浏览器中。

### attribute、class 和 style 绑定

* 可以通过attribute 绑定来直接设置 attribute 的值。

<td> 元素没有 colspan 属性。 但是插值和属性绑定只能设置属性，不能设置 attribute。
你需要 attribute 绑定来创建和绑定到这样的 attribute。
attribute 绑定的语法与属性绑定类似。 但方括号中的部分不是元素的属性名，而是由attr前缀，一个点 (.) 和 attribute 的名字组成。 可以通过值为字符串的表达式来设置 attribute 的值。

这里把 [attr.colspan] 绑定到一个计算值：
```
<tr><td>Five</td><td>Six</td></tr>
```

* CSS 类绑定

借助 CSS 类绑定，可以从元素的 class attribute 上添加和移除 CSS 类名。
CSS 类绑定绑定的语法与属性绑定类似。 但方括号中的部分不是元素的属性名，而是由class前缀，一个点 (.)和 CSS 类的名字组成， 其中后两部分是可选的。形如：[class.class-name]。
 当模板表达式的求值结果是真值时，Angular 会添加这个类，反之则移除它。
```
<div [class.special]="isSpecial">The class binding is special</div>
```

* 样式绑定

样式绑定的语法与属性绑定类似。 但方括号中的部分不是元素的属性名，而由style前缀，一个点 (.)和 CSS 样式的属性名组成。 形如：[style.style-property]。
```
<button [style.color]="isSpecial ? 'red': 'green'">Red</button>
<button [style.background-color]="canSave ? 'cyan': 'grey'" >Save</button>
```
有些样式绑定中的样式带有单位。在这里，以根据条件用 “em” 和 “%” 来设置字体大小的单位。
```
<button [style.font-size.em]="isSpecial ? 3 : 1" >Big</button>
<button [style.font-size.%]="!isSpecial ? 150 : 50" >Small</button>
```

> 注意，样式属性命名方法可以用中线命名法，像上面的一样 也可以用驼峰式命名法，如 fontSize。

### 事件绑定

事件绑定允许你侦听某些事件，比如按键、鼠标移动、点击和触屏。

元素的事件：
```
<button (click)="onSave()">Save</button>
```

组件的事件：
```
<app-hero-detail (deleteRequest)="deleteHero()"></app-hero-detail>
```

指令的事件：
```
<div (myClick)="clicked=$event" clickable>click me</div>
```

**$event 和事件处理语句**

在事件绑定中，Angular 会为目标事件设置事件处理器。
当事件发生时，这个处理器会执行模板语句。 典型的模板语句通常涉及到响应事件执行动作的接收器，例如从 HTML 控件中取得值，并存入模型。
绑定会通过名叫 $event 的事件对象传递关于此事件的信息（包括数据值）。
事件对象的形态取决于目标事件。如果目标事件是原生 DOM 元素事件， $event 就是 DOM 事件对象，它有像 target 和 target.value 这样的属性。
```
<input [value]="currentItem.name"
       (input)="currentItem.name=$event.target.value" >
```

**使用 EventEmitter 实现自定义事件**

```
// This component makes a request but it can't actually delete a hero.
@Output() deleteRequest = new EventEmitter<Item>();

delete() {
  this.deleteRequest.emit(this.item);
  this.displayNone = this.displayNone ? '' : 'none';
  this.lineThrough = this.lineThrough ? '' : 'line-through';
}
```

宿主的父组件，它绑定了 HeroDetailComponent 的 deleteRequest 事件。
```
<app-item-detail (deleteRequest)="deleteItem($event)" [item]="currentItem"></app-item-detail>
```

### 双向数据绑定

你经常需要显示数据属性，并在用户作出更改时更新该属性。
在元素层面上，既要设置元素属性，又要监听元素事件变化。
Angular 为此提供一种特殊的双向数据绑定语法：[(x)]。 [(x)] 语法结合了属性绑定的方括号 [x] 和事件绑定的圆括号 (x)。
```
<app-sizer [(size)]="fontSizePx"></app-sizer>
<div [style.font-size.px]="fontSizePx">Resizable Text</div>
```

## 内置指令
### 内置属性型指令

属性型指令会监听和修改其它 HTML 元素或组件的行为、元素属性（Attribute）、DOM 属性（Property）。
* NgClass - 添加或移除一组 CSS 类
```
<some-element [ngClass]="'first second'">...</some-element>

<some-element [ngClass]="['first', 'second']">...</some-element>

<some-element [ngClass]="{'first': true, 'second': true, 'third': false}">...</some-element>

<some-element [ngClass]="stringExp|arrayExp|objExp">...</some-element>

<some-element [ngClass]="{'class1 class2 class3' : true}">...</some-element>
```

* NgStyle - 添加或移除一组 CSS 样式

```
<some-element [ngStyle]="{'font-style': styleExp}">...</some-element>

<some-element [ngStyle]="{'max-width.px': widthExp}">...</some-element>

<some-element [ngStyle]="objExp">...</some-element>
```

* NgModel - 双向绑定到 HTML 表单元素
当开发数据输入表单时，你通常都要既显示数据属性又根据用户的更改去修改那个属性。
使用 NgModel 指令进行双向数据绑定可以简化这种工作。例子如下：
```
<input
  [ngModel]="currentHero.name"
  (ngModelChange)="currentHero.name=$event">
```
ngModel 输入属性会设置该元素的值，并通过 ngModelChange 的输出属性来监听元素值的变化。
> 在使用 ngModel 指令进行双向数据绑定之前，你必须导入 FormsModule 并把它添加到 NgModule 的 imports 列表中。

### 内置结构型指令

结构型指令的职责是 HTML 布局。 它们塑造或重塑 DOM 的结构，这通常是通过添加、移除和操纵它们所附加到的宿主元素来实现的。

* NgIf - 根据条件把一个元素添加到 DOM 中或从 DOM 移除
```
<div *ngIf="condition">Content to render when condition is true.</div>
```

```
<div *ngIf="condition; else elseBlock">Content to render when condition is true.</div>
<ng-template #elseBlock>Content to render when condition is false.</ng-template>
```

```
<div *ngIf="condition; then thenBlock else elseBlock"></div>
<ng-template #thenBlock>Content to render when condition is true.</ng-template>
<ng-template #elseBlock>Content to render when condition is false.</ng-template>
```
```
@Component({
  selector: 'ng-if-then-else',
  template: `
    <button (click)="show = !show">{{show ? 'hide' : 'show'}}</button>
    <button (click)="switchPrimary()">Switch Primary</button>
    show = {{show}}
    <br>
    <div *ngIf="show; then thenBlock; else elseBlock">this is ignored</div>
    <ng-template #primaryBlock>Primary text to show</ng-template>
    <ng-template #secondaryBlock>Secondary text to show</ng-template>
    <ng-template #elseBlock>Alternate text while primary text is hidden</ng-template>`
})
export class NgIfThenElse implements OnInit {
  thenBlock: TemplateRef<any>|null = null;
  show: boolean = true;

  @ViewChild('primaryBlock', {static: true})
  primaryBlock: TemplateRef<any>|null = null;
  @ViewChild('secondaryBlock', {static: true})
  secondaryBlock: TemplateRef<any>|null = null;

  switchPrimary() {
    this.thenBlock = this.thenBlock === this.primaryBlock ? this.secondaryBlock : this.primaryBlock;
  }

  ngOnInit() { this.thenBlock = this.primaryBlock; }
}
```
> 隐藏子树和用 NgIf 排除子树是截然不同的。
> 当隐藏子树时，它仍然留在 DOM 中。 子树中的组件及其状态仍然保留着。 即使对于不可见属性，Angular 也会继续检查变更。 子树可能占用相当可观的内存和运算资源。
> 当 NgIf 为 false 时，Angular 从 DOM 中物理地移除了这个元素子树。 它销毁了子树中的组件及其状态，也潜在释放了可观的资源，最终让用户体验到更好的性能。
> 显示/隐藏的技术对于只有少量子元素的元素是很好用的，但要当心别试图隐藏大型组件树。相比之下，NgIf 则是个更安全的选择。



# NgModules

宏观来讲，NgModule 是组织 Angular 应用的一种方式，它们通过 @NgModule 装饰器中的元数据来实现这一点。 这些元数据可以分成三类：
* 静态的：编译器配置，用于告诉编译器指令的选择器并通过选择器匹配的方式决定要把该指令应用到模板中的什么位置。它是通过 declarations 数组来配置的。
* 运行时：通过 providers 数组提供给注入器的配置。
* 组合/分组：通过 imports 和 exports 数组来把多个 NgModule 放在一起，并让它们可用。

## NgModule 结构
```
/* JavaScript imports */
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { HttpClientModule } from '@angular/common/http';

import { AppComponent } from './app.component';

/* the AppModule class with the @NgModule decorator */
@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    FormsModule,
    HttpClientModule
  ],
  providers: [],
  entryComponents： [],
  exports: [],
  schemas: [
    CUSTOM_ELEMENTS_SCHEMA
  ],
  bootstrap: [AppComponent]
})
export class AppModule { }
```


| 属性 | 说明 |
| ---- | ---- |
| declarations | 该模块的 declarations 数组告诉 Angular 哪些组件属于该模块。 declarations 数组只能接受可声明对象。可声明对象包括**组件**、**指令**和**管道**。 一个模块的所有可声明对象都必须放在 declarations 数组中。 可声明对象必须只能属于一个模块，如果同一个类被声明在了多个模块中，编译器就会报错。|
| imports | 要Folded进本模块中的其它模块。|
| providers | 依赖注入提供商的列表。Angular 会使用该模块的注入器注册这些提供商。|
| exports | 可供导入了自己的模块使用的可声明对象（组件、指令、管道类）的列表。只有当其它模块导入了本模块，并且本模块导出了 UserComponent 时，其它模块中的组件才能使用本模块中的 UserComponent。|
| bootstrap | 根组件，Angular 创建它并插入 index.html 宿主页面。应用是通过引导根模块 AppModule 来启动的，根模块还引用了entryComponent。 此外，引导过程还会创建 bootstrap 数组中列出的组件，并把它们逐个插入到浏览器的 DOM 中。|
| schemas | 不属于Angular的组件或者指令的元素或者属性都需要在这里进行声明. |
| entryComponents | 虽然 @NgModule 装饰器具有一个 entryComponents 数组，但大多数情况下你不用显式设置入口组件，因为 Angular 会自动把 @NgModule.bootstrap 中的组件以及路由定义中的组件添加到入口组件中。虽然这两种机制足够自动添加大多数入口组件，但如果你要用其它方式根据类型来命令式的引导或动态加载某个组件，你就必须把它们显式添加到 entryComponents 中了。对于生产环境的应用，你总是希望加载尽可能小的代码。 这些代码应该只包含你实际使用到的类，并且排除那些从未用到的组件。因此，Angular 编译器只会为那些可以从 entryComponents 中直接或间接访问到的组件生成代码。 这意味着，仅仅往 @NgModule.declarations 中添加更多引用，并不能表达出它们在最终的代码包中是必要的。实际上，很多库声明和导出的组件都是你从未用过的。 比如，Material Design 库会导出其中的所有组件，因为它不知道你会用哪一个。然而，显然你也不打算全都用上。 对于那些你没有引用过的，摇树优化工具就会把这些组件从最终的代码包中摘出去。如果一个组件既不是入口组件也不没有在模板中使用过，摇树优化工具就会把它扔出去。 所以，最好只添加那些真正的入口组件，以便让应用尽可能保持精简。|

## 常用模块

| NgModule | 为何使用  |
| ---- | ---- |
| BrowserModule | 当你想要在浏览器中运行应用时 |
| CommonModule | 当你想要使用 NgIf 和 NgFor 时 |
| FormsModule | 当要构建模板驱动表单时（它包含 NgModel ）|
| ReactiveFormsModule | 当要构建响应式表单时 |
| RouterModule | 要使用路由功能，并且你要用到 RouterLink,.forRoot() 和 .forChild() 时 |
| HttpClientModule | 当你要和服务器对话时 |

### 领域特性模块。

特性模块是最佳的组织方式。特性模块提供了聚焦于特定应用需求的一组功能，比如用户工作流、路由或表单。 虽然你也可以用根模块做完所有事情，不过特性模块可以帮助你把应用划分成一些聚焦的功能区。特性模块通过它提供的服务以及共享出的组件、指令和管道来与根模块和其它模块合作。
```
ng generate module CustomerDashboard
```

declarations 数组让你能添加专属于这个模块的可声明对象（组件、指令和管道）。 要添加组件，就在命令行中输入如下命令，这里的 customer-dashboard 是一个目录，CLI 会把特性模块生成在这里，而 CustomerDashboard 就是该组件的名字

```
ng generate component customer-dashboard/CustomerDashboard
```

### 带路由的特性模块。
* 带路由的特性模块是一种特殊的领域特性模块，但它的顶层组件会作为路由导航时的目标组件。
* 根据这个定义，所有惰性加载的模块都是路由特性模块。
* 带路由的特性模块不会导出任何东西，因为它们的组件永远不会出现在外部组件的模板中。
* 惰性加载的路由特性模块不应该被任何模块导入。如果那样做就会导致它被急性加载，破坏了惰性加载的设计用途。 也就是说你应该永远不会看到它们在 AppModule 的 imports 中被引用。 急性加载的路由特性模块必须被其它模块导入，以便编译器能了解它所包含的组件。
* 路由特性模块很少会有服务提供商，原因参见惰性加载的特性模块中的解释。如果那样做，那么它所提供的服务的生命周期必须与该模块的生命周期完全相同。不要在路由特性模块或被路由特性模块所导入的模块中提供全应用级的单例服务。

### 路由模块。
* 路由模块为其它模块提供路由配置，并且把路由这个关注点从它的配套模块中分离出来。
* 路由模块通常会做这些：
* 定义路由。
* 把路由配置添加到该模块的 imports 中。
* 把路由守卫和解析器的服务提供商添加到该模块的 providers 中。
* 路由模块应该与其配套模块同名，但是加上“Routing”后缀。比如，foo.module.ts 中的 FooModule 就有一个位于 foo-routing.module.ts 文件中的 FooRoutingModule 路由模块。 如果其配套模块是根模块 AppModule，AppRoutingModule 就要使用RouterModule.forRoot(routes) 来把路由器配置添加到它的 imports 中。 所有其它路由模块都是子模块，要使用 RouterModule.forChild(routes)。
* 按照惯例，路由模块会重新导出这个 RouterModule，以便其配套模块中的组件可以访问路由器指令，比如 RouterLink 和 RouterOutlet。
* 路由模块没有自己的可声明对象。组件、指令和管道都是特性模块的职责，而不是路由模块的。
* 路由模块只应该被它的配套模块导入。

### 服务特性模块
* 服务模块提供了一些工具服务，比如数据访问和消息。理论上，它们应该是完全由服务提供商组成的，不应该有可声明对象。

### 可视部件特性模块。
* 窗口部件模块为外部模块提供组件、指令和管道。很多第三方 UI 组件库都是窗口部件模块。
* 窗口部件模块应该完全由可声明对象组成，它们中的大部分都应该被导出。
* 窗口部件模块很少会有服务提供商。
* 如果任何模块的组件模板中需要用到这些窗口部件，就请导入相应的窗口部件模块。

### 共享特性模块
* 创建共享模块能让你更好地组织和梳理代码。你可以把常用的指令、管道和组件放进一个模块中，然后在应用中其它需要这些的地方导入该模块。
* 在使用来自其它模块的组件和来自其它模块的服务时，有一个很重要的区别。 当你要使用指令、管道和组件时，导入那些模块就可以了。而导入带有服务的模块意味着你会拥有那个服务的一个新实例，这通常不会是你想要的结果（你通常会想取到现存的服务）。使用模块导入来控制服务的实例化。
获取共享服务的最常见方式是通过 Angular 的依赖注入系统，而不是模块系统（导入模块将导致创建新的服务实例，那不是典型的用法）。

# 依赖注入
## 创建可注入的服务类

* @Injectable() 是每个 Angular 服务定义中的基本要素。
    > ng generate service heros/hero

## 配置注入器
你可以在三种位置之一设置元数据，以便在应用的不同层级使用提供商来配置注入器：
*  在服务本身的 @Injectable() 装饰器中。
   
```
    @Injectable({providedIn: 'root'})
    或
    @Injectable({providedIn: HeroModule})
```

* 在 NgModule 的 @NgModule() 装饰器中。
    
```
    @NgModule({
          providers: [HeroService]
    })
```

* 在组件的 @Component() 装饰器中。

    
```
    @Component({
      providers: [TerminalService]
    })
```

## 注入服务
* 通过制定带有依赖类型的构造函数参数来要求 Angular 在组件的构造函数中注入依赖项。
    
```
constructor(heroService: HeroService)
```

* DOM元素注入
    
```
constructor(private mySelf: ElementRef)
```

* 可选依赖 @Optional()
  >  @Optional 属性装饰器告诉 Angular 当找不到依赖时就返回 null。  
```
  constructor(@Optional() private loggerService: LoggerService)
```
  

* 查找已知类型父组件
    > constructor(private dashboard: DashboardComponent)

* 根据父组件的接口查找它

    ![](https://www.angular.cn/generated/images/guide/dependency-injection-in-action/alex.png)
    
```
    @Component({
      selector: 'alex',
      template: `
        <div class="a">
          <h3>{{name}}</h3>
          <cathy></cathy>
          <craig></craig>
          <carol></carol>
        </div>`,
      providers: [{ provide: Parent, useExisting: forwardRef(() => AlexComponent) }],
    })
    
    export class AlexComponent extends Base
    {
      name = 'Alex';
    }
```
    
    
```
    @Component({
        selector: 'carol',
        template: templateC
    })
    export class CarolComponent {
        name = 'Carol';
        constructor( @Optional() public parent: Parent ) { }
    }

```
    
## 多级注入器
    1. 注入器冒泡
    一个组件申请获得一个依赖时，Angular 先尝试用该组件自己的注入器来满足它。 如果该组件的注入器没有找到对应的提供商，它就把这个申请转给它父组件的注入器来处理。 如果那个注入器也无法满足这个申请，它就继续转给它在注入器树中的父注入器。 这个申请继续往上冒泡 —— 直到 Angular 找到一个能处理此申请的注入器或者超出了组件树中的祖先位置为止。 如果超出了组件树中的祖先还未找到，Angular 就会抛出一个错误。
    
    2. 禁止在宿主组件以上的搜索@Host()
    @Host 属性装饰器会禁止在宿主组件以上的搜索。宿主组件通常就是请求该依赖的那个组件。 不过，当该组件投影进某个父组件时，那个父组件就会变成宿主。下面的例子中介绍了第二种情况。
    
```
constructor(
      @Host()
      @Optional() private loggerService: LoggerService
  ) {  }
```
    3. 注入器只在该组件的注入器中查找提供商@Self()
```
constructor(
      @Self()
      @Optional() private loggerService: LoggerService
  ) {  }
```
    4. 跳过局部注入器，并在注入器树中向上查找@SkipSelf()
```
constructor(
      @SkipSelf()
      @Optional() private loggerService: LoggerService
  ) {  }
```
## 定义提供商
    1. 依赖注入令牌 Injection Token
    
```
export const TITLE = new InjectionToken<string>('title');

export const RUNNERS_UP = new InjectionToken<string>('RunnersUp');

export function runnersUpFactory(take: number) {
  return (winner: Hero, heroService: HeroService): string => {
    /* ... */
    return heroService
          .getAllHeroes()
          .filter((hero) => hero.name !== winner.name)
          .map(hero => hero.name)
          .slice(0, Math.max(0, take))
          .join(', ');
  };
};
```
    2. 自定义依赖提供商@Inject()
    
```
@Component({
  selector: 'app-hero-of-the-month',
  templateUrl: './hero-of-the-month.component.html',
  providers: [
    { provide: Hero,          useValue:    someHero },
    { provide: TITLE,         useValue:   'Hero of the Month' },
    { provide: HeroService,   useClass:    HeroService },
    { provide: LoggerService, useClass:    DateLoggerService },
    { provide: MinimalLogger, useExisting: LoggerService },
    { provide: RUNNERS_UP,    useFactory:  runnersUpFactory(2), deps: [Hero, HeroService] }
  ]
})
export class HeroOfTheMonthComponent {
  logs: string[] = [];

  constructor(
      logger: MinimalLogger,
      public heroOfTheMonth: Hero,
      @Inject(RUNNERS_UP) public runnersUp: string,
      @Inject(TITLE) public title: string)
  {
    this.logs = logger.logs;
    logger.logInfo('starting up');
  }
}
```
## 摇树优化
    摇树优化是指一个编译器选项，意思是把应用中未引用过的代码从最终生成的包中移除。 如果提供商是可摇树优化的，Angular 编译器就会从最终的输出内容中移除应用代码中从未用过的服务。 这会显著减小你的打包体积。
##### 前向引用
    在 TypeScript 里面，类声明的顺序是很重要的。如果一个类尚未定义，就不能引用它。这通常不是一个问题，特别是当你遵循一个文件一个类规则的时候。 但是有时候循环引用可能不能避免。当一个类A 引用类 B，同时'B'引用'A'的时候，你就陷入困境了：它们中间的某一个必须要先定义。Angular 的 forwardRef() 函数建立一个间接地引用，Angular 可以随后解析。
```
    providers: [{ provide: Parent, useExisting: forwardRef(() => AlexComponent) }]
```

