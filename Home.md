# 基于DataBinding、MVVM和注解的android快速集成架构
导入步骤
1. 在项目的build.gradle文件里倒入mavenCentral()<br/>
2. 在app的build.gradle中implementation ('io.github.yollpoll:framework:0.0.1@aar')
这个库是base库<br/>
3. 在app的build.gradle中kapt ('io.github.yollpoll:annotationProcessor:0.0.1')
这是项目@OnMessage和@MethodReference注解的处理器<br/>
# 使用方法
1. Activity代码如下<br/>
`@ContentView(R.layout.activity_main)
@ViewModel(TestViewModel.class)
public class MainActivity extends FastActivity<ActivityMainBinding, TestViewModel> {

}`