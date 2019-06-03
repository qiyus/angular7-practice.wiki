#### 依赖注入
##### 创建可注入的服务类
```
    ng generate service heros/hero
```
@Injectable() 是每个 Angular 服务定义中的基本要素。
##### 配置注入器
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
##### 注入服务
* 通过制定带有依赖类型的构造函数参数来要求 Angular 在组件的构造函数中注入依赖项。
```
    constructor(heroService: HeroService)
```
* DOM元素注入
```
    constructor(private mySelf: ElementRef)
```
* 可选依赖 @Optional()
```
  @Optional()
  constructor(private loggerService: LoggerService)
```
@Optional 属性装饰器告诉 Angular 当找不到依赖时就返回 null。
* 查找已知类型父组件
```
constructor(private dashboard: DashboardComponent)
```
* 根据父组件的接口查找它
##### 多级注入器
    1. 注入器冒泡
    2. 禁止在宿主组件以上的搜索@Host()
    3. 注入器只在该组件的注入器中查找提供商@Self()
    4. 跳过局部注入器，并在注入器树中向上查找@SkipSelf()
##### 定义提供商
    1. 依赖注入令牌 Injection Token
    2. 自定义依赖提供商@Inject()
##### 摇树优化
    摇树优化是指一个编译器选项，意思是把应用中未引用过的代码从最终生成的包中移除。 如果提供商是可摇树优化的，Angular 编译器就会从最终的输出内容中移除应用代码中从未用过的服务。 这会显著减小你的打包体积。
##### 前向引用
    在 TypeScript 里面，类声明的顺序是很重要的。如果一个类尚未定义，就不能引用它。这通常不是一个问题，特别是当你遵循一个文件一个类规则的时候。 但是有时候循环引用可能不能避免。当一个类A 引用类 B，同时'B'引用'A'的时候，你就陷入困境了：它们中间的某一个必须要先定义。Angular 的 forwardRef() 函数建立一个间接地引用，Angular 可以随后解析。
    ```
    providers: [{ provide: Parent, useExisting: forwardRef(() => AlexComponent) }]
    ```

