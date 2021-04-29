# 基于DataBinding、MVVM和注解的android快速集成架构
导入步骤
1. 在项目的build.gradle文件里倒入mavenCentral()<br/>
2. 在app的build.gradle中implementation ('io.github.yollpoll:framework:0.0.1@aar')
这个库是base库<br/>
3. 在app的build.gradle中kapt ('io.github.yollpoll:annotationProcessor:0.0.1')
这是项目@OnMessage和@MethodReference注解的处理器<br/>
# 使用方法
1. activity代码如下<br/>
`@ContentView(R.layout.activity_main)`<br />
`@ViewModel(TestViewModel.class)`<br/>
`public class MainActivity extends FastActivity<ActivityMainBinding, TestViewModel> {}`<br/>
2. viewModel代码如下<br/>
`public class TestViewModel extends FastViewModel {}`
<br/>
3. xml文件代码如下<br/>
<?xml version="1.0" encoding="utf-8"?>
<layout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools">

    <data>
        <variable
            name="view"
            type="com.yollpoll.testframework.MainActivity" />
        <variable
            name="viewModel"
            type="com.yollpoll.testframework.TestViewModel" />
    </data>

    <androidx.constraintlayout.widget.ConstraintLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        tools:context=".MainActivity">

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Hello World!"
            app:layout_constraintBottom_toBottomOf="parent"
            app:layout_constraintLeft_toLeftOf="parent"
            app:layout_constraintRight_toRightOf="parent"
            app:layout_constraintTop_toTopOf="parent" />

    </androidx.constraintlayout.widget.ConstraintLayout>
</layout>
注意 layout文件中view和viewModel命名不能改
