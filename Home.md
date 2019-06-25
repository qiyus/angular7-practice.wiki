# NgModules
## 启动过程
NgModule 用于描述应用的各个部分如何组织在一起。 每个应用有至少一个 Angular 模块，根模块就是你用来启动此应用的模块。 按照惯例，它通常命名为 AppModule。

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
  bootstrap: [AppComponent]
})
export class AppModule { }
```
在 import 语句之后，是一个带有 @NgModule 装饰器的类。

@NgModule 装饰器表明 AppModule 是一个 NgModule 类。 @NgModule 获取一个元数据对象，它会告诉 Angular 如何编译和启动本应用。

* declarations —— 该模块的 declarations 数组告诉 Angular 哪些组件属于该模块。 declarations 数组只能接受可声明对象。可声明对象包括**组件**、**指令**和**管道**。 一个模块的所有可声明对象都必须放在 declarations 数组中。 可声明对象必须只能属于一个模块，如果同一个类被声明在了多个模块中，编译器就会报错。这些可声明的类在当前模块中是可见的，但是对其它模块中的组件是不可见的 —— 除非把它们从当前模块导出， 并让对方模块导入本模块。
* imports —— 模块的 imports 数组只会出现在 @NgModule 元数据对象中。 它告诉 Angular 该模块想要正常工作，还需要哪些模块。
* providers —— providers 数组中列出了该应用所需的服务。
* bootstrap —— 根组件，Angular 创建它并插入 index.html 宿主页面。应用是通过引导根模块 AppModule 来启动的，根模块还引用了 entryComponent。 此外，引导过程还会创建 bootstrap 数组中列出的组件，并把它们逐个插入到浏览器的 DOM 中。

## 常用模块
| NgModule | 为何使用  |
| ---- | ---- |
| BrowserModule | 当你想要在浏览器中运行应用时 |
| CommonModule | 当你想要使用 NgIf 和 NgFor 时 |
| FormsModule | 当要构建模板驱动表单时（它包含 NgModel ）|
| ReactiveFormsModule | 当要构建响应式表单时 |
| RouterModule | 要使用路由功能，并且你要用到 RouterLink,.forRoot() 和 .forChild() 时 |
| HttpClientModule | 当你要和服务器对话时 |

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

