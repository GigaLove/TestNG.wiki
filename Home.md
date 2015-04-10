# TestNG

>TestNG是一个开源自动化测试框架，其灵感来自JUnit和NUnit。


TestNG的特点
* TestNG是一个设计用来简化广泛的测试需求的测试框架，涵盖单元测试到集成测试	
* 支持依赖测试方法，并行测试，异常测试、参数化测试、时限测试、分组测试等测试方法
* 基于Annotation机制，使测试方法更为灵活配置
* 引入xml配置文件，从而使软件测试不仅仅是硬编码到程序中，做到更为灵活

编写TestNG测试基本上包括以下步骤：
1. 编写测试的业务逻辑代码，并在相应代码中插入TestNG的 annotation
2. 将测试信息配置到testng.xml文件或者build.xml中
3. 运行TestNG，TestNG默认情况下，会生产两种类型的测试报告HTML的和XML的。 测试报告位于 "test-output" 目录下。

###   TestNG的实现——Annotation

#### 常用Annotation
1. @BeforeSuite:        被注释的方法将在测试套件所包含的所有测试运行前运行
2. @AfterSuite:        被注释的方法将在所有测试运行后运行
3. @BeforeTest:        被注释的方法将在测试运行前运行
4. @AfterTest:        被注释的方法将在测试运行后运行
5. @BeforeGroups:        被配置的方法将在列表中的gourp前运行。这个方法保证在第一个属于这些组的测试方法调用前立即执行。
6. @AfterGroups:        被配置的方法将在列表中的gourp后运行。这个方法保证在最后一个属于这些组的测试方法调用后立即执行。
7. @BeforeClass:        被注释的方法将在当前类的第一个测试方法调用前运行。
8. @AfterClass:        被注释的方法将在当前类的所有测试方法调用后运行。
9. @BeforeMethod:        被注释的方法将在每一个测试方法调用前运行。
10. @AfterMethod:        被注释的方法将在每一个测试方法调用后运行。
11. @DataProvider	
标志一个方法，用来提供测试数据，标注的方法必须返回一个Object[] []对象。
12. @Listeners	定义一个测试类的监听器。
13. @Parameters	  设置参数，用以传递给测试方法

***整体运行流程如下：***
![Alt text](./1428648081317.png)
备注：如果有beforeSuit的话，则在beforeTestClass之前被运行；同理，afterSuit最后运行
#### @Test方法常用属性
1. alwaysRun    如果设置为true，这个测试方法将总是运行，甚至当它依赖的方法失败时。
2. dataProvider    设定这个测试方法的data provider的名称
3. dataProviderClass   用于查找data provider的类。如果不指定，将在当前测试方法所在的类或者它的基类上查找 dataprovider。如果这个属性被指定, 则 data provider方法需要是指定类的 static方法。
4. value   用于填充这个方法的参数的变量列表
5. dependsOnGroups    当前方法依赖的组列表
6. dependsOnMethods    当前方法依赖的方法列表
7. escription    当前方法的描述
8. enabled    当前类的方法/方法是否被激活
9. expectedExceptions    测试方法期望抛出的异常列表。如果没有异常或者抛出的不是列表中的任何一个，当前方法都将标记为失败.
10. invocationCount    当前方法被调用的次数
11. successPercentage    当前方法期望的成功率
12. sequential  如果设置为true，当前测试类上的所有方法保证按照顺序运行。甚至测试时设置xml为parallel="true"的情况下。这个属性只能用于类级别，如果用于方法级别将被忽略。
13. timeOut    当前方法容许花费的最大时间，单位毫秒。
14. threadPoolSize    当前方法的线程池大小。方法将被多线程调用，次数由 invocationCount参数指定

#### Annotation带来的优势
1. before方法和after方法    带来了足够丰富的测试生命周期控制
2. dependsOnGroups/dependsOnMethods 提供了依赖检查机制，并可以严格控制执行顺序
3. DataProvider 使得对同一个方法的测试覆盖变的非常轻松，非常适合进行边界测试，只要给出多种测试数据就可以针对一个测试方法进行覆盖
4. expectedExceptions 使得异常测试变的非常轻松
5. invocationCount/threadPoolSize 可以简单地设置并行测试的线程数，并开启多线程测试
6. timeOut 用来设定测试方法超时时间，从而对程序的效率和运行时间有了更为直观的控制

### TestNG的灵魂——testng.xml

#### 通用格式
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd">
<suite name="suitename" junit="false" verbose="3" parallel="false" thread-count="5" configfailurepolicy="<span style="font-family:Arial;"><span style="font-size: 14px; line-height: 26px;">skip</span></span>" annotations="javadoc" time-out="10000" skipfailedinvocationcounts="true" data-provider-thread-count="5" object-factory="classname" allow-return-values="true">  <!-- name参数为必须 --> 
	<parameter name="par1" value="value1"></parameter>  <!-- name, value参数为必须 -->
	<test name="testename" junit="false" verbose="3" parallel="false" thread-count="5" annotations="javadoc" time-out="10000" enabled="true" skipfailedinvocationcounts="true" preserve-order="true" allow-return-values="true"> <!-- name参数为必须 -->
		<groups>
			<define name="xxx"> <!-- name参数为必须 -->
				<include name="" description="" invocation-numbers="" />  <!-- name参数为必须 -->
				<include name="" description="" invocation-numbers="" />
			</define>
			<run>
				<include name="" />  <!-- name参数为必须 -->
				<exclude name="" />  <!-- name参数为必须 -->
			</run>
			<dependencies>
				<group name="" depends-on=""></group> <!-- name,depends-on均为参数为必须 -->
				<group name="" depends-on=""></group>
			</dependencies>
		</groups>
		<classes>
			<class name="classname"> <!-- name参数为必须 -->
				<methods>
					<parameter name="par3" value="value3"></parameter>
					<include name="" description="" invocation-numbers=""></include>
					<exclude name=""></exclude>
				</methods>
				<methods></methods>
			</class>
		</classes>	
		<packages>
			<package name="" />  <!-- name参数为必须 -->
			<package name="">
				<include name="" description="" invocation-numbers=""></include>
				<exclude name=""></exclude>
			</package>
		</packages>
		<listeners>
			<listener class-name="classname1" />  <!-- name参数为必须 -->
			<listener class-name="classname2" />
		</listeners>
	</test>
	<test></test>
</suite> 
```
***说明：***
* 标签`<suite>`代表一个测试套件。它可以包含一个或多个测试
* 标签`<test>`代表一个测试，并可以包含一个或多个TestNG测试类
* `<class>`的标签代表一个TestNG的类是一个Java类，它包含至少一个TestNG的注解，也可以包含一个或多个测试方法
* `<package>`制定测试的包名，自动检索当前保重包含TestNG Annotation的类和方法
* `<groups>`用来表明测试用例的分组，有利于针对一类的测试用例进行专门的测试

一个配置文件中只有一个Suite，基本上一个项目写一个配置文件就可以了，当然如果你的项目足够大，可能需要几个配置文件。测试是按照从大到小的顺序进行的，先执行suite，test，class，其中的group和class则是平级的。

#### suite属性说明：
* @name: suite的名称，必须参数    
* @junit：是否以Junit模式运行，可选值(true | false)，默认"false"
* @verbose：命令行信息打印等级，不会影响测试报告输出内容；可选值(1|2|3|4|5) 
* @parallel：是否多线程并发运行测试；可选值(false | methods | tests | classes | instances)，默认 "false"
* @thread-count：当为并发执行时的线程池数量，默认为"5"
* @configfailurepolicy：一旦Before/After Class/Methods这些方法失败后，是继续执行测试还是跳过测试；可选值 (skip | continue)，默认"skip"
* @annotations：获取注解的位置，如果为"javadoc", 则使用javadoc注解，否则使用jdk注解
* @time-out：为具体执行单元设定一个超时时间，具体参照parallel的执行单元设置；单位为毫秒
* @skipfailedinvocationcounts：是否跳过失败的调用，可选值(true | false)，默认"false"
* @data-provider-thread-count：并发执行时data-provider的线程池数量，默认为"10"
* @object-factory：一个实现IObjectFactory接口的类，用来实例测试对象
* @allow-return-values：是否允许返回函数值，可选值(true | false)，默认"false"
* @preserve-order：顺序执行开关，可选值(true | false) "true"
* @group-by-instances：是否按实例分组，可选值(true | false) "false"

#### test属性说明：
* @name：test的名字，必选参数；测试报告中会有体现
* @junit：是否以Junit模式运行，可选值(true | false)，默认"false"
* @verbose：命令行信息打印等级，不会影响测试报告输出内容；可选值(1|2|3|4|5) 
* @parallel：是否多线程并发运行测试；可选值(false | methods | tests | classes | instances)，默认 "false"
* @thread-count：当为并发执行时的线程池数量，默认为"5"
* @annotations：获取注解的位置，如果为"javadoc", 则使用javadoc注解，否则使用jdk5注解
* @time-out：为具体执行单元设定一个超时时间，具体参照parallel的执行单元设置；单位为毫秒
* @enabled：设置当前test是否生效，可选值(true | false)，默认"true" 
* @skipfailedinvocationcounts：是否跳过失败的调用，可选值(true | false)，默认"false"
* @preserve-order：顺序执行开关，可选值(true | false) "true"
* @group-by-instances：是否按实例分组，可选值(true | false) "false"
* @allow-return-values：是否允许返回函数值，可选值(true | false)，默认"false"

### TestNG运行方式
常见运行方式：
* Command line
* ant
* Eclipse
* IntelliJ's IDEA

### 常用测试方法

>  顺序测试
>  异常测试
>  忽略测试
>  时限测试

#### 异常测试
可以检测某一方法检测到某一异常时是否能按预期地抛出

```
import org.testng.annotations.*;
 
/**
 * TestNG Expected Exception Test
 */
 
public class ExceptionTest {

	@Test(expectedExceptions = ArithmeticException.class)
	public void divisionWithZeroTest() {
		int i = 1 / 0;
		System.out.println(i);
	}
	
	@Test(expectedExceptions = ArrayIndexOutOfBoundsException.class)
    public void outOfIndexTest(){
        int[] a = new int[10];
        System.out.println(a[11]);
    }
}
```

#### 忽略测试 
TestNG是通过直接在方法上加标注的方式来进行测试，而这里也可以设置某个测试方法不工作。可以通过如下方式:

```
import org.testng.annotations.*;
 
/**
 * TestNG Ignore Test
 */
public class TestNGTest2 {
 
	@Test(enabled=false)
	public void divisionWithException() {  
	  System.out.println("Method is not ready yet");
	}  
 
}
```

#### 时限测试
可以设置一个特定时长的限制（以毫秒ms为单位），一旦测试的内容运行超过了该 时间长度，那么将会终止，同时标记为failed
```
import org.testng.annotations.*;
 
/**
 * TestNG TimeOut Test
 */
public class TestNGTest3 {
 
	@Test(timeOut = 1000)  
	public void infinity() {  
		while (true);  
	}  
 
}
```

---

### TestNG特有测试机制

> 依赖测试
>  组测试
>  参数化测试
>  并行测试

#### 依赖测试
可以用于解决如何决定一个测试类中各测试方法调用顺序的问题，可以指定某一个方法依赖于另一个方法的预先执行，如果被依赖的方法失败了，则跳过依赖的方法，而不是同样标记为失败。
对于大型测试套件，TestNG 这种不标记为失败，而只是跳过的处理方法可以减轻很多压力。
```
import org.testng.annotations.*;
 
/**
 * TestNG Dependency Test
 */
public class TestNGTest4 {
 
	@Test
	public void method1() {
	   System.out.println("This is method 1");
	}
 
	@Test(dependsOnMethods={"method1"})
	public void method2() {
		System.out.println("This is method 2");
	} 
}
```

#### 组测试
通过定义分组，来执行特定一组测试方法，从而提高用户测试的灵活性，同时在测试配置文件中也可以通过`include`和`exclude`属性的配置，来控制测试用例的执行

```
import org.testng.annotations.Test;

public class GroupTest {
    
    @Test(groups = {"systemtest"})
    public void testLogin(){
        System.out.println("this is test login");
    }
    
    @Test(groups = {"functiontest"})
    public void testOpenPage(){
        System.out.println("this is test Open Page");
    }
    
    @Test(groups = {"functiontest", "systemtest"})
    public void testClosePage(){
        System.out.println("this is test close Page");
    }
}
```

`testng-xml`配置

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd" >
<suite name="GroupSuite" verbose="10">
	<test name="GroupTest">
		<groups>
        	<run>
        		<include name="functiontest" />
        		<exclude name="systemtest" />
        	</run>
    	</groups>
    	
    	<classes>
    		<class name="hit.qa.group.GroupTest"></class>	
    	</classes>
	</test>
</suite>
```

#### 参数测试

##### @Parameters
通过@Parameters传递参数，但是不能够传递复杂数据类型

```
import org.testng.annotations.Parameters;
import org.testng.annotations.Test;

public class ParameterTest {

	@Test
    @Parameters({"a", "b"})
    public void add(int a, int b) {
		System.out.println("a + b:" + (a + b));
	}	
}
```

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd" >
<suite name="ParameterSuite">	
	<parameter name="a" value="20" />
	<parameter name="b" value="30">
	
	<test name="ParameterTest">    	
    	<classes>
    		<class name="hit.qa.parameter.ParameterTest"></class>	
    	</classes>
	</test>
</suite>
```
	
##### @DataProvider
@DataProvider能够提供比较复杂的参数。 (也叫data-driven testing)

```
import org.testng.annotations.DataProvider;
import org.testng.annotations.Test;

public class DataProviderTest {
	
	@DataProvider(name = "user")
	public Object[][] Users() {
		return new Object[][] { { "admin", "admin" },
				{ "Bob", "123456" }, { "Jack", "564799" } };
	}

	@Test(dataProvider = "user")
	public void verifyUser(String userName, String password) {
		System.out.println("Username: " + userName + " Password: " + password);
	}
}
```

#### 并行测试
> TestNG允许我们以并行（多线程）的方式来执行测试。这就意味着基于TestNG测试组件的配置，多个线程可以被同时启动然后分别执行各自的测试方法。

并行（多线程）执行测试可以给用户带来很多好处，主要包括以下两点：
1）减少了执行时间：并行测试也就意味着多个测试可以在同一时间被同时执行，从而减少了整体测试所花费的时间。
2）允许多个线程并行地测试同一个测试组件：有了这个特性，我们就能够写出相应的测试用例来验证应用程序中包含多线程部分的代码的正确性。

并行的级别：
* suite套件级别
* class级别
* method级别
* 自定义并行方式 

#### 失败和重运行机制
一旦 TestNG 中出现失败，它就会创建一个 XML 配置文件，对失败的测试加以说明。如果利用这个文件执行 TestNG 运行程序，TestNG 就只运行失败的测试。运行小的测试套件时，这个特性似乎没什么大不了。但是如果您的测试套件规模较大，您很快就会体会到它的好处。

 `testng-failed.xml`
 ![Alt text](./1428652261718.png)


### TestNG与 JUnit的对比
1. 两个框架的不同在于核心设计。JUnit 一直 是一个单元测试框架，也就是说，其构建目的是促进单个对象的测试，它确实能够极其有效地完成此类任务。而 TestNG 则是用来解决更高 级别的测试问题，因此，它具有 JUnit 中所没有的一些特性。
2. Junit 需要继承相应的接口，来实现测试；TestNG没有继承任何类，甚至接口，基于 Annotation机制
3. Junit是不带任何参数的，不论是测试方法还是配置方法，而TestNG都是可以添加参数的
4. TestNG可以进行依赖测试及并行测试，从而增加测试的灵活性

#### 参考文献
1. [JUnit 4 与 TestNG 的对比](http://www.ibm.com/developerworks/cn/java/j-cq08296/)
2. [TestNG 入门教程](http://www.cnblogs.com/TankXiao/p/3888070.html#groupTest)
3. [TestNG深入了解](http://ju.outofmemory.cn/entry/60681)
4. [testng.xml文件结构组成及节点属性说明](http://blog.csdn.net/five3/article/details/25907693)


