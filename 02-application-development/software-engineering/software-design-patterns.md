# Software Design Patterns
## 1.1.  概述
- 创建型模式的主要关注点是“怎样创建对象？”，它的主要特点是“将对象的创建与使用分离”。
- 这样可以降低系统的耦合度，使用者不需要关注对象的创建细节。
- 创建型模式分为：
	- 单例模式
	- 工厂方法模式
	- 抽象工厂模式
	- 原型模式
	- 建造者模式
## 1.2.  单例模式
- 单例模式（Singleton Pattern）是最简单的设计模式之一。这种类型的设计模式属于创建型模式，它提供了一种创建对象的最佳方式。这种模式涉及到一个单一的类，该类负责创建自己的对象，同时确保只有单个对象被创建。这个类提供了一种访问其唯一的对象的方式，可以直接访问，不需要实例化该类的对象。
- 单例模式的主要有以下角色：
	- 单例类。只能创建一个实例的类
	- 访问类。使用单例类
- 单例模式的实现：
	- 饿汉式：类加载就会导致该单实例对象被创建
	- 懒汉式：类加载不会导致该单实例对象被创建，而是首次使用该对象时才会创建
### 1.2.1.  饿汉模式
  
  ```
  package pattern.singleton.badmash;
  
  public class badmash1 {
  
    private badmash1(){}
  
    private static badmash1 badmash=new badmash1();
  
    public static badmash1 getInstance(){
        return badmash;
    }
  }
  ```
  
  ```
  package pattern.singleton.badmash;
  
  public class badmash2 {
  
    private badmash2(){}
  
    private static badmash2 instance;
  
    static {
        instance=new badmash2();
    }
  
    public static badmash2 getInstance(){
        return instance;
    }
  }
  ```
	- 以上两种就是饿汉模式的实现形式。一种是使用静态变量，另外一种就是使用的静态块。两种方式大同小异。在真实的实现中，因为饿汉模式在类创建的时候就实现了，所以会造成一定程度上的内存浪费。
### 1.2.2.  懒汉模式
  
  ```
  package pattern.singleton.lazy;
  
  public class lazyman {
    //私有构造方法
    private lazyman() {}
  
    //在成员位置创建该类的对象
    private static lazyman instance;
  
    //对外提供静态方法获取该对象
    public static synchronized lazyman getInstance() {
  
        // 判断接口是否为空，如果为空，就说明还没创建对象。这时候就会创建对象，然后返回
        if(instance == null) {
            // 假设有线程1拿到了CPU的控制权，就会进入这里进行判断。此时线程2也进入进行判断。
            // 线程都在等待，谁创建这个对象，这时候就会造成线程不安全。
            instance = new lazyman();
        }
        return instance;
    }
  }
  ```
	- 该方式也实现了懒加载效果，同时又解决了线程安全问题。但是在getInstance()方法上添加了synchronized关键字，导致该方法的执行效果特别低。从上面代码我们可以看出，其实就是在初始化instance的时候才会出现线程安全问题，一旦初始化完成就不存在了。
	- 懒汉模式中加锁的问题，对于 getInstance() 方法来说，绝大部分的操作都是读操作，读操作是线程安全的，所以我们没必让每个线程必须持有锁才能调用该方法，我们需要调整加锁的时机。由此也产生了一种新的实现模式：双重检查锁模式。
	- 双重检查锁模式是一种非常好的单例实现模式，解决了单例、性能、线程安全问题，上面的双重检测锁模式看上去完美无缺，其实是存在问题，在多线程的情况下，可能会出现空指针问题，出现问题的原因是JVM在实例化对象的时候会进行优化和指令重排序操作。要解决双重检查锁模式带来空指针异常的问题，只需要使用 volatile 关键字, volatile 关键字可以保证可见性和有序性。
	  
	  ```
	  package pattern.singleton.lazy;
	  
	  public class lazyman1 {
	   //私有构造方法
	   private lazyman1() {}
	  
	   //在成员位置创建该类的对象
	   private static lazyman1 instance;
	  
	   //对外提供静态方法获取该对象
	   public static lazyman1 getInstance() {
	  
	       // 判断接口是否为空，如果为空，就说明还没创建对象。这时候就会创建对象，然后返回
	       if(instance == null) {
	           // 假设有线程1拿到了CPU的控制权，就会进入这里进行判断。此时线程2也进入进行判断。
	           // 线程都在等待，谁创建这个对象，这时候就会造成线程不安全。
	           // 为了能减少对内存的消耗，可以进行双重检查，也就是首先进行一个检查，然后在同步内进行一个检查，如果有了这个对象就直接返回就行。
	           synchronized (lazyman1.class){
	               if(instance==null){
	                   instance=new lazyman1();
	               }
	           }
	       }
	       return instance;
	   }
	  }
	  ```
	- 静态内部类单例模式中实例由内部类创建，由于 JVM 在加载外部类的过程中, 是不会加载静态内部类的, 只有内部类的属性/方法被调用时才会被加载, 并初始化其静态属性。静态属性由于被 static 修饰，保证只被实例化一次，并且严格保证实例化顺序。
	  
	  ```
	  package pattern.singleton.lazy;
	  
	  public class lazyman2 {
	   //私有构造方法
	   private lazyman2() {}
	  
	   // 静态内部类
	   private static class lazymanHolder{
	       private static final lazyman2 INSTANCE=new lazyman2();
	   }
	  
	   // 获取对象
	   public lazyman2 getInstance(){
	       return lazymanHolder.INSTANCE;
	   }
	  }
	  ```
	- 第一次加载Singleton类时不会去初始化INSTANCE，只有第一次调用getInstance，虚拟机加载SingletonHolder，并初始化INSTANCE，这样不仅能确保线程安全，也能保证 Singleton 类的唯一性。静态内部类单例模式是一种优秀的单例模式，是开源项目中比较常用的一种单例模式。在没有加任何锁的情况下，保证了多线程下的安全，并且没有任何性能影响和空间的浪费。
### 1.2.3.  恶汉模式
	- 枚举类实现单例模式是极力推荐的单例实现模式，因为枚举类型是线程安全的，并且只会装载一次，设计者充分的利用了枚举的这个特性来实现单例模式，枚举的写法非常简单，而且枚举类型是所用单例实现中唯一一种不会被破坏的单例实现模式。枚举类模式属于恶汉模式。
	  
	  ```
	  public enum  lazyman3 {
	   INSTANCE;
	  }
	  ```
### 1.2.4.  破坏单例模式
- 破坏单例模式：使上面定义的单例类（Singleton）可以创建多个对象，枚举方式除外。有两种方式，分别是序列化和反射。
- 序列化和反序列化
	- 将对象序列化之后，存入一个文件中。然后再次读取的时候，会创建出两个不同的对象。
	- 解决方案：在Singleton类中添加readResolve()方法，在反序列化时被反射调用，如果定义了这个方法，就返回这个方法的值，如果没有定义，则返回新new出来的对象。
	- 代码实现
	  
	  ```
	  package pattern.singleton.DestroySingletom.Demo1;
	  
	  public class Singleton {
	   //私有构造方法
	   private Singleton() {}
	  
	   // 静态内部类
	   private static class lazymanHolder{
	       private static final Singleton INSTANCE=new Singleton();
	   }
	  
	   // 获取对象
	   public static Singleton getInstance(){
	       return lazymanHolder.INSTANCE;
	   }
	  
	   /**
	    * 下面是为了解决序列化反序列化破解单例模式
	    */
	   private Object readResolve() {
	       return lazymanHolder.INSTANCE;
	   }
	  }
	  ```
	  
	  ```
	  package pattern.singleton.DestroySingletom.Demo1;
	  
	  import java.io.FileInputStream;
	  import java.io.FileOutputStream;
	  import java.io.ObjectInputStream;
	  import java.io.ObjectOutputStream;
	  
	  public class Client {
	   public static void main(String[] args) throws Exception {
	       //往文件中写对象
	       //writeObject2File();
	       //从文件中读取对象
	       Singleton s1 = readObjectFromFile();
	       Singleton s2 = readObjectFromFile();
	  
	       //判断两个反序列化后的对象是否是同一个对象
	       System.out.println(s1 == s2);
	   }
	  
	   private static Singleton readObjectFromFile() throws Exception {
	       //创建对象输入流对象
	       ObjectInputStream ois = new ObjectInputStream(new FileInputStream("C:\\Users\\Think\\Desktop\\a.txt"));
	       //第一个读取Singleton对象
	       Singleton instance = (Singleton) ois.readObject();
	  
	       return instance;
	   }
	  
	   public static void writeObject2File() throws Exception {
	       //获取Singleton类的对象
	       Singleton instance = Singleton.getInstance();
	       //创建对象输出流
	       ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream("C:\\Users\\Think\\Desktop\\a.txt"));
	       //将instance对象写出到文件中
	       oos.writeObject(instance);
	   }
	  }
	  ```
	- 原因就在于在sio中会对对象是否存在readResovle这个方法进行判断是否存在。
- 反射
	- 反射导致破坏的原因就是反射调用的私有构造函数进行操作，因此会破坏单例模式。
	- 解决方案：这种方式比较好理解。当通过反射方式调用构造方法进行创建创建时，直接抛异常。不运行此中操作。
	- 代码实现
	  
	  ```
	  package pattern.singleton.DestroySingletom.Demo2;
	  
	  public class Singleton {
	  
	   private static boolean flag=false;
	   //私有构造方法
	   private Singleton() {
	       synchronized (Singleton.class){
	           if(flag){
	               throw new RuntimeException("不能重复构造对象");
	           }
	           flag=true;
	       }
	   }
	  
	   // 静态内部类
	   private static class lazymanHolder{
	       private static final Singleton INSTANCE=new Singleton();
	   }
	  
	   // 获取对象
	   public Singleton getInstance(){
	       return lazymanHolder.INSTANCE;
	   }
	  }
	  ```
	  
	  ```
	  package pattern.singleton.DestroySingletom.Demo2;
	  
	  import java.lang.reflect.Constructor;
	  import java.lang.reflect.InvocationTargetException;
	  
	  public class Client {
	   public static void main(String[] args) throws IllegalAccessException, InvocationTargetException, InstantiationException, NoSuchMethodException {
	       //获取Singleton类的字节码对象
	       Class clazz = Singleton.class;
	       //获取Singleton类的私有无参构造方法对象
	       Constructor constructor = clazz.getDeclaredConstructor();
	       //取消访问检查
	       constructor.setAccessible(true);
	  
	       //创建Singleton类的对象s1
	       Singleton s1 = (Singleton) constructor.newInstance();
	       //创建Singleton类的对象s2
	       Singleton s2 = (Singleton) constructor.newInstance();
	  
	       //判断通过反射创建的两个Singleton对象是否是同一个对象
	       System.out.println(s1 == s2);
	   }
	  }
	  ```
## 1.3.  工厂模式
### 1.3.1.  简单工厂模式
- 设计一个咖啡店点餐系统。设计一个咖啡类（Coffee），并定义其两个子类（美式咖啡【AmericanCoffee】和拿铁咖啡【LatteCoffee】）；再设计一个咖啡店类（CoffeeStore），咖啡店具有点咖啡的功能。
  
  ![](../../assets/software-design-patterns/001_1628905586564-ffbe5a42-7f90-458a-85e6-a3c5b8489e4d.png)
- 简单工厂不是一种设计模式，反而比较像是一种编程习惯。
- 简单工厂包含如下角色：
	- 抽象产品 ：定义了产品的规范，描述了产品的主要特性和功能。
	- 具体产品 ：实现或者继承抽象产品的子类
	- 具体工厂 ：提供了创建产品的方法，调用者通过该方法来获取产品。
- 代码实现
  
  ```
  package pattern.factory;
  
  public abstract class Coffee {
    abstract void getName();
  
    public void addMilk(){
        System.out.println("添加牛奶！");
    }
  
    public void addSugar(){
        System.out.println("添加糖！");
    }
  }
  ```
  
  ```
  package pattern.factory;
  
  public class CoffeeStore {
  
    public Coffee orderCoffee(){
        SimpleCoffeeFactory simpleCoffeeFactory=new SimpleCoffeeFactory();
        try {
            Coffee coffee = simpleCoffeeFactory.createCoffee("Latte");
            coffee.addMilk();
            coffee.addSugar();
            return coffee;
        } catch (Exception e) {
            e.printStackTrace();
            return null;
        }
    }
  }
  ```
  
  ```
  package pattern.factory;
  
  public class LatteCoffee extends Coffee {
  
    public void getName() {
        System.out.println("拿铁咖啡");
    }
  }
  ```
  
  ```
  package pattern.factory;
  
  public class AmericanCoffee extends Coffee {
  
    public void getName() {
        System.out.println("美式咖啡");
    }
  }
  ```
  
  ```
  package pattern.factory;
  
  public class SimpleCoffeeFactory {
  
    public Coffee createCoffee(String type) throws Exception {
  
        Coffee coffee=null;
  
        if("American".equals(type)){
            coffee=new AmericanCoffee();
        }else if("Latte".equals(type)){
            coffee=new LatteCoffee();
        }else {
            throw new Exception("对不起，没有你需要的咖啡类型");
        }
  
        return coffee;
    }
  }
  ```
- 工厂（factory）处理创建对象的细节，一旦有了SimpleCoffeeFactory，CoffeeStore类中的orderCoffee()就变成此对象的客户，后期如果需要Coffee对象直接从工厂中获取即可。这样也就解除了和Coffee实现类的耦合，同时又产生了新的耦合，CoffeeStore对象和SimpleCoffeeFactory工厂对象的耦合，工厂对象和商品对象的耦合。
- 后期如果再加新品种的咖啡，我们势必要需求修改SimpleCoffeeFactory的代码，违反了开闭原则。工厂类的客户端可能有很多，比如创建美团外卖等，这样只需要修改工厂类的代码，省去其他的修改操作。
- 优缺点：
	- **优点：**
		- 封装了创建对象的过程，可以通过参数直接获取对象。把对象的创建和业务逻辑层分开，这样以后就避免了修改客户代码，如果要实现新产品直接修改工厂类，而不需要在原代码中修改，这样就降低了客户代码修改的可能性，更加容易扩展。
	- **缺点：**
		- 增加新产品时还是需要修改工厂类的代码，违背了“开闭原则”。
### 1.3.2.  工厂模式
- 定义一个用于创建对象的接口，让子类决定实例化哪个产品类对象。工厂方法使一个产品类的实例化延迟到其工厂的子类。
- 工厂方法模式的主要角色：
	- 抽象工厂（Abstract Factory）：提供了创建产品的接口，调用者通过它访问具体工厂的工厂方法来创建产品。
	- 具体工厂（ConcreteFactory）：主要是实现抽象工厂中的抽象方法，完成具体产品的创建。
	- 抽象产品（Product）：定义了产品的规范，描述了产品的主要特性和功能。
	- 具体产品（ConcreteProduct）：实现了抽象产品角色所定义的接口，由具体工厂来创建，它同具体工厂之间一一对应。
	  
	  ![](../../assets/software-design-patterns/002_1629003777445-ed81f409-e0aa-46cf-a947-811c9036ae64.png)
- 代码实现：
  
  ```
  package pattern.factory.factoryMode;
  
  public abstract class Coffee {
    abstract void getName();
  
    public void addMilk(){
        System.out.println("添加牛奶！");
    }
  
    public void addSugar(){
        System.out.println("添加糖！");
    }
  }
  ```
  
  ```
  package pattern.factory.factoryMode;
  
  public class AmericanCoffee extends Coffee {
  
    public void getName() {
        System.out.println("美式咖啡");
    }
  }
  ```
  
  ```
  package pattern.factory.factoryMode;
  
  public class LatteCoffee extends Coffee {
  
    public void getName() {
        System.out.println("拿铁咖啡");
    }
  }
  ```
  
  ```
  package pattern.factory.factoryMode;
  
  public interface CoffeeFactory {
  
    Coffee createCoffee();
  }
  ```
  
  ```
  package pattern.factory.factoryMode;
  
  public class AmericanCoffeeFactory implements CoffeeFactory {
    public Coffee createCoffee() {
        return new AmericanCoffee();
    }
  }
  ```
  
  ```
  package pattern.factory.factoryMode;
  
  public class LatterCoffeeFactory implements CoffeeFactory {
    public Coffee createCoffee() {
        return new LatteCoffee();
    }
  }
  ```
  
  ```
  package pattern.factory.factoryMode;
  
  public class CoffeeStore {
  
    private CoffeeFactory coffeeFactory;
  
    public CoffeeStore(CoffeeFactory factory) {
        this.coffeeFactory = factory;
    }
  
    public Coffee orderCoffee(String type) {
        Coffee coffee = coffeeFactory.createCoffee();
        coffee.addMilk();
        coffee.addSugar();
        return coffee;
    }
  }
  ```
- 优缺点
	- **优点：**
		- 用户只需要知道具体工厂的名称就可得到所要的产品，无须知道产品的具体创建过程；
		- 在系统增加新的产品时只需要添加具体产品类和对应的具体工厂类，无须对原工厂进行任何修改，满足开闭原则；
	- **缺点：**
		- 每增加一个产品就要增加一个具体产品类和一个对应的具体工厂类，这增加了系统的复杂度。
### 1.3.3.  工厂模式扩展
- 可以通过工厂模式+配置文件的方式解除工厂对象和产品对象的耦合。在工厂类中加载配置文件中的全类名，并创建对象进行存储，客户端如果需要对象，直接进行获取即可。
- 具体实现：
	- 定义配置文件
	  
	  ```
	  american=pattern.factory.ExtendMode
	  latte=pattern.factory.ExtendMode
	  ```
	- 编写工厂类
	  
	  ```
	  package pattern.factory.ExtendMode;
	  
	  import java.io.InputStream;
	  import java.util.HashMap;
	  import java.util.Properties;
	  import java.util.Set;
	  
	  public class CoffeeFactory {
	  
	   private static HashMap<String,Coffee> map=new HashMap();
	  
	   static{
	       Properties p=new Properties();
	       InputStream is=CoffeeFactory.class.getClassLoader().getResourceAsStream("bean.properties");
	       try{
	           p.load(is);
	           // 遍历集合内的所有对象
	           Set<Object> keys=p.keySet();
	           for (Object key : keys) {
	               // 根据key值获取类名
	               String ClassName=p.getProperty((String) key);
	               // 根据全类名通过反射获取类
	               Class clazz=Class.forName(ClassName);
	               Coffee coffee = (Coffee) clazz.newInstance();
	               map.put((String)key,coffee);
	           }
	       }catch (Exception e){
	           e.printStackTrace();
	       }
	   }
	  
	   public static Coffee createCoffee(String name) {
	       return map.get(name);
	   }
	  }
	  ```
- 静态成员变量用来存储创建的对象（键存储的是名称，值存储的是对应的对象），而读取配置文件以及创建对象写在静态代码块中，目的就是只需要执行一次。
### 1.3.4.  JDK源码解析
  
  ```
  public class Demo {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>();
        list.add("令狐冲");
        list.add("风清扬");
        list.add("任我行");
  
        //获取迭代器对象
        Iterator<String> it = list.iterator();
        //使用迭代器遍历
        while(it.hasNext()) {
            String ele = it.next();
            System.out.println(ele);
        }
    }
  }
  ```
- 对上面的代码大家应该很熟，使用迭代器遍历集合，获取集合中的元素。而单列集合获取迭代器的方法就使用到了工厂方法模式。我们看通过类图看看结构：
  
  ![](../../assets/software-design-patterns/003_1629157977422-9242cdac-9039-43f4-bb48-c0ddccb249e3.png)
- Collection接口是抽象工厂类，ArrayList是具体的工厂类；Iterator接口是抽象商品类，ArrayList类中的Iter内部类是具体的商品类。在具体的工厂类中iterator()方法创建具体的商品类的对象。
- 另：
	- 1,DateForamt类中的getInstance()方法使用的是工厂模式；
	- 2,Calendar类中的getInstance()方法使用的是工厂模式；
## 1.4.  抽象工厂模式
- 前面介绍的工厂方法模式中考虑的是一类产品的生产，如畜牧场只养动物、电视机厂只生产电视机等。
- 这些工厂只生产同种类产品，同种类产品称为同等级产品，也就是说：工厂方法模式只考虑生产同等级的产品，但是在现实生活中许多工厂是综合型的工厂，能生产多等级（种类） 的产品，如电器厂既生产电视机又生产洗衣机或空调，大学既有软件专业又有生物专业等。
- 本节要介绍的抽象工厂模式将考虑多等级产品的生产，将同一个具体工厂所生产的位于不同等级的一组产品称为一个产品族，下图所示横轴是产品等级，也就是同一类产品；纵轴是产品族，也就是同一品牌的产品，同一品牌的产品产自同一个工厂。
  
  ![](../../assets/software-design-patterns/004_1629070088887-a4eec02d-845f-425e-a723-609e3686ca8e.png)
- 是一种为访问类提供一个创建一组相关或相互依赖对象的接口，且访问类无须指定所要产品的具体类就能得到同族的不同等级的产品的模式结构。抽象工厂模式是工厂方法模式的升级版本，工厂方法模式只生产一个等级的产品，而抽象工厂模式可生产多个等级的产品。
- 抽象工厂模式的主要角色如下：
	- 抽象工厂（Abstract Factory）：提供了创建产品的接口，它包含多个创建产品的方法，可以创建多个不同等级的产品。
	- 具体工厂（Concrete Factory）：主要是实现抽象工厂中的多个抽象方法，完成具体产品的创建。
	- 抽象产品（Product）：定义了产品的规范，描述了产品的主要特性和功能，抽象工厂模式有多个抽象产品。
	- 具体产品（ConcreteProduct）：实现了抽象产品角色所定义的接口，由具体工厂来创建，它 同具体工厂之间是多对一的关系。
	  
	  ![](../../assets/software-design-patterns/005_1629070238071-b42fced3-abba-4a16-93a8-a146eb335b7d.png)
- 代码实现
  
  ```
  public abstract class Coffee {
    abstract void getName();
  
    public void addMilk(){
        System.out.println("添加牛奶！");
    }
  
    public void addSugar(){
        System.out.println("添加糖！");
    }
  }
  ```
  
  ```
  public class AmericanCoffee extends Coffee {
  
    public void getName() {
        System.out.println("美式咖啡");
    }
  }
  ```
  
  ```
  public class LatteCoffee extends Coffee {
  
    public void getName() {
        System.out.println("拿铁咖啡");
    }
  }
  ```
  
  ```
  public abstract class Dessert {
  
    abstract void show();
  }
  ```
  
  ```
  public class MatchaMousse extends Dessert {
    public void show() {
        System.out.println("这是抹茶慕斯");
    }
  }
  ```
  
  ```
  public class Tiramisu extends Dessert {
    public void show() {
        System.out.println("这是提拉米苏");
    }
  }
  ```
  
  ```
  public class AmericanCoffeeFactory implements CoffeeFactory {
    public Coffee coffee() {
        return new AmericanCoffee();
    }
  
    public Dessert dessert() {
        return new MatchaMousse();
    }
  }
  ```
  
  ```
  public interface CoffeeFactory {
    Coffee coffee();
  
    Dessert dessert();
  
  }
  ```
  
  ```
  public class ItalyCoffeeFactory implements CoffeeFactory {
    public Coffee coffee() {
        return new LatteCoffee();
    }
  
    public Dessert dessert() {
        return new Tiramisu();
    }
  }
  ```
- 优缺点
	- **优点：**
		- 当一个产品族中的多个对象被设计成一起工作时，它能保证客户端始终只使用同一个产品族中的对象。
	- **缺点：**
		- 当产品族中需要增加一个新的产品时，所有的工厂类都需要进行修改。
## 1.5.  原型模式
- 用一个已经创建的实例作为原型，通过复制该原型对象来创建一个和原型对象相同的新对象。
- 原型模式包含如下角色：
	- 抽象原型类：规定了具体原型对象必须实现的的 clone() 方法。
	- 具体原型类：实现抽象原型类的 clone() 方法，它是可被复制的对象。
	- 访问类：使用具体原型类中的 clone() 方法来复制新的对象。
	  
	  ![](../../assets/software-design-patterns/006_1629244084457-d382a2b8-9c7a-4d7d-b3a7-547827d86e33.png)
- 原型模式的克隆分为浅克隆和深克隆。
	- 浅克隆：创建一个新对象，新对象的属性和原来对象完全相同，对于非基本类型属性，仍指向原有属性所指向的对象的内存地址。
	- 深克隆：创建一个新对象，属性中引用的其他对象也会被克隆，不再指向原有对象地址。
- Java中的Object类中提供了 clone() 方法来实现浅克隆。 Cloneable 接口是上面的类图中的抽象原型类，而实现了Cloneable接口的子实现类就是具体的原型类。
- 代码案例
	- Citation
	  
	  ```
	  package pattern.factory.prototype;
	  
	  public class Citation implements Cloneable {
	   private String name;
	  
	   @Override
	   protected Citation clone() throws CloneNotSupportedException {
	       return (Citation)super.clone();
	   }
	  
	   public String getName() {
	       return name;
	   }
	  
	   public void setName(String name) {
	       this.name = name;
	   }
	  
	   public void show() {
	       System.out.println(name + "同学：在2020学年第一学期中表现优秀，被评为三好学生。特发此状！");
	   }
	  
	  }
	  ```
	- CitationTest
	  
	  ```
	  package pattern.factory.prototype;
	  
	  public class CitationTest {
	   public static void main(String[] args) throws CloneNotSupportedException {
	       Citation c1 = new Citation();
	       c1.setName("张三");
	  
	       //复制奖状
	       Citation c2 = c1.clone();
	       //将奖状的名字修改李四
	       c2.setName("李四");
	  
	       c1.show();
	       c2.show();
	   }
	  }
	  ```
- 使用场景
	- 对象的创建非常复杂，可以使用原型模式快捷的创建对象。
	- 性能和安全要求比较高。
- 深克隆
	- stu对象和stu1对象是同一个对象，就会产生将stu1对象中name属性值改为“李四”，两个Citation（奖状）对象中显示的都是李四。这就是浅克隆的效果，对具体原型类（Citation）中的引用类型的属性进行引用的复制。这种情况需要使用深克隆，而进行深克隆需要使用对象流。代码如下：
	  
	  ```
	  public class CitationTest1 {
	   public static void main(String[] args) throws Exception {
	       Citation c1 = new Citation();
	       Student stu = new Student("张三", "西安");
	       c1.setStu(stu);
	  
	       //创建对象输出流对象
	       ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream("C:\\Users\\Think\\Desktop\\b.txt"));
	       //将c1对象写出到文件中
	       oos.writeObject(c1);
	       oos.close();
	  
	       //创建对象出入流对象
	       ObjectInputStream ois = new ObjectInputStream(new FileInputStream("C:\\Users\\Think\\Desktop\\b.txt"));
	       //读取对象
	       Citation c2 = (Citation) ois.readObject();
	       //获取c2奖状所属学生对象
	       Student stu1 = c2.getStu();
	       stu1.setName("李四");
	  
	       //判断stu对象和stu1对象是否是同一个对象
	       System.out.println("stu和stu1是同一个对象？" + (stu == stu1));
	  
	       c1.show();
	       c2.show();
	   }
	  }
	  ```
## 1.6.  建造者模式
- 一个复杂对象的构建与表示分离，使得同样的构建过程可以创建不同的表示。
- 分离了部件的构造(由Builder来负责)和装配(由Director负责)。 从而可以构造出复杂的对象。这个模式适用于：某个对象的构建过程复杂的情况。
- 由于实现了构建和装配的解耦。不同的构建器，相同的装配，也可以做出不同的对象；相同的构建器，不同的装配顺序也可以做出不同的对象。也就是实现了构建算法、装配算法的解耦，实现了更好的复用。
- 建造者模式可以将部件和其组装过程分开，一步一步创建一个复杂的对象。用户只需要指定复杂对象的类型就可以得到该对象，而无须知道其内部的具体构造细节。
- 建造者（Builder）模式包含如下角色：
	- 抽象建造者类（Builder）：这个接口规定要实现复杂对象的那些部分的创建，并不涉及具体的部件对象的创建。
	- 具体建造者类（ConcreteBuilder）：实现 Builder 接口，完成复杂产品的各个部件的具体创建方法。在构造过程完成后，提供产品的实例。
	- 产品类（Product）：要创建的复杂对象。
	- 指挥者类（Director）：调用具体建造者来创建复杂对象的各个部分，在指导者中不涉及具体产品的信息，只负责保证对象各部分完整创建或按某种顺序创建。
- 【例】共享单车
	- 生产自行车是一个复杂的过程，它包含了车架，车座等组件的生产。而车架又有碳纤维，铝合金等材质的，车座有橡胶，真皮等材质。对于自行车的生产就可以使用建造者模式。
	- 这里Bike是产品，包含车架，车座等组件；Builder是抽象建造者，MobikeBuilder和OfoBuilder是具体的建造者；Director是指挥者。类图如下：
	- ![](../../assets/software-design-patterns/007_1629330172014-a878f173-176b-4812-924f-53ec6f275d63.png)
	- 代码实现
	  
	  ```
	  package pattern.factory.builder;
	  
	  // 产品类
	  public class Bike {
	  
	   private String frame;
	   private String seat;
	  
	   public String getFrame() {
	       return frame;
	   }
	  
	   public void setFrame(String frame) {
	       this.frame = frame;
	   }
	  
	   public String getSeat() {
	       return seat;
	   }
	  
	   public void setSeat(String seat) {
	       this.seat = seat;
	   }
	  }
	  ```
	  
	  ```
	  package pattern.factory.builder;
	  
	  // 抽象创建者
	  public abstract class BikeBuilder {
	  
	   protected Bike bike=new Bike();
	  
	   public abstract void buildFrame();
	  
	   public abstract void buildSeat();
	  
	   public abstract Bike createBike();
	  
	  }
	  ```
	  
	  ```
	  package pattern.factory.builder;
	  
	  import java.awt.image.BufferedImage;
	  
	  public class MobileBike extends BikeBuilder {
	  
	   public void buildFrame() {
	       bike.setFrame("铝合金车架");
	   }
	  
	   public void buildSeat() {
	       bike.setSeat("真皮座椅");
	   }
	  
	   public Bike createBike() {
	       return bike;
	   }
	  }
	  ```
	  
	  ```
	  package pattern.factory.builder;
	  
	  public class OFOBuilder extends BikeBuilder {
	   public void buildFrame() {
	       bike.setFrame("碳纤维车架");
	   }
	  
	   public void buildSeat() {
	       bike.setSeat("合成皮座椅");
	   }
	  
	   public Bike createBike() {
	       return bike;
	   }
	  }
	  ```
	  
	  ```
	  package pattern.factory.builder;
	  
	  // 指挥者类
	  public class Director {
	   private BikeBuilder mBikeBuilder;
	  
	   public Director(BikeBuilder mBikeBuilder) {
	       this.mBikeBuilder = mBikeBuilder;
	   }
	  
	   public Bike construct() {
	       mBikeBuilder.buildFrame();
	       mBikeBuilder.buildSeat();
	       return mBikeBuilder.createBike();
	   }
	  }
	  ```
- 优缺点
	- **优点：**
		- 建造者模式的封装性很好。使用建造者模式可以有效的封装变化，在使用建造者模式的场景中，一般产品类和建造者类是比较稳定的，因此，将主要的业务逻辑封装在指挥者类中对整体而言可以取得比较好的稳定性。
		- 在建造者模式中，客户端不必知道产品内部组成的细节，将产品本身与产品的创建过程解耦，使得相同的创建过程可以创建不同的产品对象。
		- 可以更加精细地控制产品的创建过程 。将复杂产品的创建步骤分解在不同的方法中，使得创建过程更加清晰，也更方便使用程序来控制创建过程。
		- 建造者模式很容易进行扩展。如果有新的需求，通过实现一个新的建造者类就可以完成，基本上不用修改之前已经测试通过的代码，因此也就不会对原有功能引入风险。符合开闭原则。
	- **缺点：**
		- 建造者模式所创建的产品一般具有较多的共同点，其组成部分相似，如果产品之间的差异性很大，则不适合使用建造者模式，因此其使用范围受到一定的限制。
- 建造者模式的使用场景
	- 建造者（Builder）模式创建的是复杂对象，其产品的各个部分经常面临着剧烈的变化，但将它们组合在一起的算法却相对稳定，所以它通常在以下场合使用。
		- 创建的对象较复杂，由多个部件构成，各部件面临着复杂的变化，但构件间的建造顺序是稳定的。
		- 创建复杂对象的算法独立于该对象的组成部分以及它们的装配方式，即产品的构建过程和最终的表示是独立的。
- 建造者模式除了上面的用途外，在开发中还有一个常用的使用方式，就是当一个类构造器需要传入很多参数时，如果创建这个类的实例，代码可读性会非常差，而且很容易引入错误，此时就可以利用建造者模式进行重构。
- 代码实现
  
  ```
  public class Phone {
    private String cpu;
    private String screen;
    private String memory;
    private String mainboard;
  
    public Phone(Builder builder){
        cpu=builder.cpu;
        screen=builder.screen;
        memory=builder.memory;
        mainboard=builder.mainboard;
    }
  
    public static class Builder{
        private String cpu;
        private String screen;
        private String memory;
        private String mainboard;
  
        public Builder() {
        }
  
        public Builder cpu(String val) {
            cpu = val;
            return this;
        }
        public Builder screen(String val) {
            screen = val;
            return this;
        }
        public Builder memory(String val) {
            memory = val;
            return this;
        }
        public Builder mainboard(String val) {
            mainboard = val;
            return this;
        }
  
        public Phone build(){
            return new Phone(this);
        }
    }
  
    @Override
    public String toString() {
        return "Phone{" +
                "cpu='" + cpu + '\'' +
                ", screen='" + screen + '\'' +
                ", memory='" + memory + '\'' +
                ", mainboard='" + mainboard + '\'' +
                '}';
    }
  }
  ```
  
  ```
  public class Client {
    public static void main(String[] args) {
        Phone phone = new Phone.Builder()
                .cpu("intel")
                .mainboard("华硕")
                .memory("金士顿")
                .screen("三星")
                .build();
        System.out.println(phone);
    }
  }
  ```
- 创建者模式对比
	- 工厂方法模式VS建造者模式
		- 工厂方法模式注重的是整体对象的创建方式；而建造者模式注重的是部件构建的过程，意在通过一步一步地精确构造创建出一个复杂的对象。
		- 我们举个简单例子来说明两者的差异，如要制造一个超人，如果使用工厂方法模式，直接产生出来的就是一个力大无穷、能够飞翔、内裤外穿的超人；而如果使用建造者模式，则需要组装手、头、脚、躯干等部分，然后再把内裤外穿，于是一个超人就诞生了。
	- 抽象工厂模式VS建造者模式
		- 抽象工厂模式实现对产品家族的创建，一个产品家族是这样的一系列产品：具有不同分类维度的产品组合，采用抽象工厂模式则是不需要关心构建过程，只关心什么产品由什么工厂生产即可。
		- 建造者模式则是要求按照指定的蓝图建造产品，它的主要目的是通过组装零配件而产生一个新产品。
		- 如果将抽象工厂模式看成汽车配件生产工厂，生产一个产品族的产品，那么建造者模式就是一个汽车组装工厂，通过对部件的组装可以返回一辆完整的汽车。
# 2.  结构型模式
## 2.1.  概述
- 结构型模式描述如何将类或对象按某种布局组成更大的结构。它分为类结构型模式和对象结构型模式，前者采用继承机制来组织接口和类，后者釆用组合或聚合来组合对象。
- 由于组合关系或聚合关系比继承关系耦合度低，满足“合成复用原则”，所以对象结构型模式比类结构型模式具有更大的灵活性。
- 结构型模式分为以下 7 种：
	- 代理模式
	- 适配器模式
	- 装饰者模式
	- 桥接模式
	- 外观模式
	- 组合模式
	- 享元模式
## 2.2.  代理模式
### 2.2.1.  代理模式介绍
- 由于某些原因需要给某对象提供一个代理以控制对该对象的访问。这时，访问对象不适合或者不能直接引用目标对象，代理对象作为访问对象和目标对象之间的中介。
- Java中的代理按照代理类生成时机不同又分为静态代理和动态代理。静态代理代理类在编译期就生成，而动态代理代理类则是在Java运行时动态生成。动态代理又有JDK代理和CGLib代理两种。
- 代理（Proxy）模式分为三种角色：
	- 抽象主题（Subject）类： 通过接口或抽象类声明真实主题和代理对象实现的业务方法。
	- 真实主题（Real Subject）类： 实现了抽象主题中的具体业务，是代理对象所代表的真实对象，是最终要引用的对象。
	- 代理（Proxy）类 ： 提供了与真实主题相同的接口，其内部含有对真实主题的引用，它可以访问、控制或扩展真实主题的功能。
- 静态代理示例
	- 【例】火车站卖票
		- 如果要买火车票的话，需要去火车站买票，坐车到火车站，排队等一系列的操作，显然比较麻烦。而火车站在多个地方都有代售点，我们去代售点买票就方便很多了。这个例子其实就是典型的代理模式，火车站是目标对象，代售点是代理对象。类图如下：
		- ![](../../assets/software-design-patterns/008_1629510200569-316023fe-98ba-49a2-a1f8-64663cb2e854.png)
	- 代码实现
	  
	  ```
	  package pattern.StructuralMode.proxy;
	  
	  public interface SellTickets {
	   void sell();
	  }
	  
	  package pattern.StructuralMode.proxy;
	  
	  public class TrainStation implements SellTickets {
	   public void sell() {
	       System.out.println("火车站卖票");
	   }
	  }
	  
	  package pattern.StructuralMode.proxy;
	  
	  public class TicketsProxy implements SellTickets {
	  
	   private TrainStation trainStation=new TrainStation();
	  
	   public void sell() {
	       trainStation.sell();
	       System.out.println("代理点收取一些服务费用");
	   }
	  }
	  
	  package pattern.StructuralMode.proxy;
	  
	  public class Client {
	   public static void main(String[] args) {
	       TicketsProxy tp=new TicketsProxy();
	       tp.sell();
	   }
	  }
	  ```
### 2.2.2.  JDK代理示例
- Java中提供了一个动态代理类Proxy，Proxy并不是我们上述所说的代理对象的类，而是提供了一个创建代理对象的静态方法（newProxyInstance方法）来获取代理对象。
- 代码实现：
  
  ```
  public class ProxyFactory {
  
    private TrainStation station=new TrainStation();
  
    public SellTickets getProxyObject(){
        //使用Proxy获取代理对象
        /*
            newProxyInstance()方法参数说明：
                ClassLoader loader ： 类加载器，用于加载代理类，使用真实对象的类加载器即可
                Class<?>[] interfaces ： 真实对象所实现的接口，代理模式真实对象和代理对象实现相同的接口
                InvocationHandler h ： 代理对象的调用处理程序
         */
        SellTickets sellTickets= (SellTickets) Proxy.newProxyInstance(
                station.getClass().getClassLoader(),
                station.getClass().getInterfaces(),
                new InvocationHandler() {
                    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
                        /*
                        InvocationHandler中invoke方法参数说明：
                            proxy ： 代理对象
                            method ： 对应于在代理对象上调用的接口方法的 Method 实例
                            args ： 代理对象调用接口方法时传递的实际参数
                        */
                        System.out.println("代理点收取一些服务费用(JDK动态代理方式)");
                        //执行真实对象
                        Object result = method.invoke(station, args);
                        return result;
                    }
                }
        );
        return sellTickets;
    }
  }
  ```
- ProxyFactory不是代理模式中所说的代理类，而代理类是程序在运行过程中动态的在内存中生成的类。
- 执行流程如下：
	- 在测试类中通过代理对象调用sell()方法
	- 根据多态的特性，执行的是代理类（$Proxy0）中的sell()方法
	- 代理类（$Proxy0）中的sell()方法中又调用了InvocationHandler接口的子实现类对象的invoke方法
	- invoke方法通过反射执行了真实对象所属类(TrainStation)中的sell()方法
- 下面是摘取的重点代码：
  
  ```
  //程序运行过程中动态生成的代理类
  public final class $Proxy0 extends Proxy implements SellTickets {
    private static Method m3;
  
    public $Proxy0(InvocationHandler invocationHandler) {
        super(invocationHandler);
    }
  
    static {
        m3 = Class.forName("com.itheima.proxy.dynamic.jdk.SellTickets").getMethod("sell", new Class[0]);
    }
  
    public final void sell() {
        this.h.invoke(this, m3, null);
    }
  }
  
  //Java提供的动态代理相关类
  public class Proxy implements java.io.Serializable {
  protected InvocationHandler h;
  
  protected Proxy(InvocationHandler h) {
        this.h = h;
    }
  }
  
  //代理工厂类
  public class ProxyFactory {
  
    private TrainStation station = new TrainStation();
  
    public SellTickets getProxyObject() {
        SellTickets sellTickets = (SellTickets) Proxy.newProxyInstance(station.getClass().getClassLoader(),
                station.getClass().getInterfaces(),
                new InvocationHandler() {
                    
                    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
  
                        System.out.println("代理点收取一些服务费用(JDK动态代理方式)");
                        Object result = method.invoke(station, args);
                        return result;
                    }
                });
        return sellTickets;
    }
  }
  
  //测试访问类
  public class Client {
    public static void main(String[] args) {
        //获取代理对象
        ProxyFactory factory = new ProxyFactory();
        SellTickets proxyObject = factory.getProxyObject();
        proxyObject.sell();
    }
  }
  ```
### 2.2.3.  CGLib代理示例
- 如果没有定义SellTickets接口，只定义了TrainStation(火车站类)。很显然JDK代理是无法使用了，因为JDK动态代理要求必须定义接口，对接口进行代理。
- CGLIB是一个功能强大，高性能的代码生成包。它为没有实现接口的类提供代理，为JDK的动态代理提供了很好的补充。
- CGLIB是第三方提供的包，所以需要引入jar包的坐标：
  
  ```
  <dependency>
    <groupId>cglib</groupId>
    <artifactId>cglib</artifactId>
    <version>2.2.2</version>
  </dependency>
  ```
- 代码实现
  
  ```
  package pattern.StructuralMode.CGLibProxy;
  
  import pattern.StructuralMode.proxy.SellTickets;
  
  public class TrainStation implements SellTickets {
    public void sell() {
        System.out.println("火车站卖票");
    }
  }
  
  package pattern.StructuralMode.CGLibProxy;
  
  import net.sf.cglib.proxy.Enhancer;
  import net.sf.cglib.proxy.MethodInterceptor;
  import net.sf.cglib.proxy.MethodProxy;
  
  import java.lang.reflect.Method;
  
  public class ProxyFactory implements MethodInterceptor {
  
    private TrainStation station=new TrainStation();
  
    public TrainStation getProxyObject(){
        //创建Enhancer对象，类似于JDK动态代理的Proxy类，下一步就是设置几个参数
        Enhancer enhancer =new Enhancer();
        //设置父类的字节码对象
        enhancer.setSuperclass(station.getClass());
        //设置回调函数
        enhancer.setCallback(this);
        //创建代理对象
        TrainStation obj = (TrainStation) enhancer.create();
        return obj;
    }
  
    /*
    intercept方法参数说明：
        o ： 代理对象
        method ： 真实对象中的方法的Method实例
        args ： 实际参数
        methodProxy ：代理对象中的方法的method实例
  */
    public Object intercept(Object o, Method method, Object[] objects, MethodProxy methodProxy) throws Throwable {
        System.out.println("代理点收取一些服务费用(CGLIB动态代理方式)");
        TrainStation result = (TrainStation) methodProxy.invokeSuper(o, objects);
        return result;
    }
  }
  ```
### 2.2.4.  代理模式小结
#### 2.2.4.1.  代理方式的区别
- jdk代理和CGLIB代理
	- 使用CGLib实现动态代理，CGLib底层采用ASM字节码生成框架，使用字节码技术生成代理类，在JDK1.6之前比使用Java反射效率要高。唯一需要注意的是，CGLib不能对声明为final的类或者方法进行代理，因为CGLib原理是动态生成被代理类的子类。在JDK1.6、JDK1.7、JDK1.8逐步对JDK动态代理优化之后，在调用次数较少的情况下，JDK代理效率高于CGLib代理效率，只有当进行大量调用的时候，JDK1.6和JDK1.7比CGLib代理效率低一点，但是到JDK1.8的时候，JDK代理效率高于CGLib代理。所以如果有接口使用JDK动态代理，如果没有接口使用CGLIB代理。
- 动态代理和静态代理
	- 动态代理与静态代理相比较，最大的好处是接口中声明的所有方法都被转移到调用处理器一个集中的方法中处理（InvocationHandler.invoke）。这样，在接口方法数量比较多的时候，我们可以进行灵活处理，而不需要像静态代理那样每一个方法进行中转。如果接口增加一个方法，静态代理模式除了所有实现类需要实现这个方法外，所有代理类也需要实现此方法。增加了代码维护的复杂度。而动态代理不会出现该问题
#### 2.2.4.2.  代理方式的优缺点
- **优点：**
	- 代理模式在客户端与目标对象之间起到一个中介作用和保护目标对象的作用；
	- 代理对象可以扩展目标对象的功能；
	- 代理模式能将客户端与目标对象分离，在一定程度上降低了系统的耦合度；
- **缺点：**
	- 增加了系统的复杂度；
#### 2.2.4.3.  使用场景
- 远程（Remote）代理
	- 本地服务通过网络请求远程服务。为了实现本地到远程的通信，我们需要实现网络通信，处理其中可能的异常。为良好的代码设计和可维护性，我们将网络通信部分隐藏起来，只暴露给本地服务一个接口，通过该接口即可访问远程服务提供的功能，而不必过多关心通信部分的细节。
- 防火墙（Firewall）代理
	- 当你将浏览器配置成使用代理功能时，防火墙就将你的浏览器的请求转给互联网；当互联网返回响应时，代理服务器再把它转给你的浏览器。
- 保护（Protect or Access）代理
	- 控制对一个对象的访问，如果需要，可以给不同的用户提供不同级别的使用权限。
## 2.3.  适配器模式
### 2.3.1.  适配器模式说明
- 将一个类的接口转换成客户希望的另外一个接口，使得原本由于接口不兼容而不能一起工作的那些类能一起工作。
- 适配器模式分为类适配器模式和对象适配器模式，前者类之间的耦合度比后者高，且要求程序员了解现有组件库中的相关组件的内部结构，所以应用相对较少些。
- 适配器模式（Adapter）包含以下主要角色：
	- 目标（Target）接口：当前系统业务所期待的接口，它可以是抽象类或接口。
	- 适配者（Adaptee）类：它是被访问和适配的现存组件库中的组件接口。
	- 适配器（Adapter）类：它是一个转换器，通过继承或引用适配者的对象，把适配者接口转换成目标接口，让客户按目标接口的格式访问适配者。
### 2.3.2.  类适配器模式
- 实现方式：定义一个适配器类来实现当前系统的业务接口，同时又继承现有组件库中已经存在的组件。
- 【例】读卡器
	- 现有一台电脑只能读取SD卡，而要读取TF卡中的内容的话就需要使用到适配器模式。创建一个读卡器，将TF卡中的内容读取出来。
	- 类图如下：
	- ![](../../assets/software-design-patterns/009_1629762822703-fa85bd80-1d91-4cb6-89e3-bdc0a02fd18f.png)
- 代码如下：
  
  ```
  package pattern.Adapter.classAdapter;
  
  public interface SDCard {
    //读取SD卡方法
    String readSD();
    //写入SD卡功能
    void writeSD(String msg);
  }
  
  package pattern.Adapter.classAdapter;
  
  public class SDCardImpl implements SDCard {
  
    public String readSD() {
        String msg="sd card read a msg :hello word SD";
        return msg;
    }
  
    public void writeSD(String msg) {
        System.out.println("sd card write msg : " + msg);
    }
  }
  
  package pattern.Adapter.classAdapter;
  
  public interface TFCard {
    //读取TF卡方法
    String readTF();
    //写入TF卡功能
    void writeTF(String msg);
  }
  
  package pattern.Adapter.classAdapter;
  
  public class TFCardImpl implements TFCard {
    public String readTF() {
        String msg ="tf card read msg : hello word tf card";
        return msg;
    }
  
    public void writeTF(String msg) {
        System.out.println("tf card write a msg : " + msg);
    }
  }
  
  package pattern.Adapter.classAdapter;
  
  public class SDAdapterTF extends TFCardImpl implements SDCard {
    public String readSD() {
        System.out.println("adapter read tf card ");
        return readTF();
    }
  
    public void writeSD(String msg) {
        System.out.println("adapter write tf card");
        writeTF(msg);
    }
  }
  
  package pattern.Adapter.classAdapter;
  
  public class Computer {
    public String readSD(SDCard sdCard) {
        if(sdCard == null) {
            throw new NullPointerException("sd card null");
        }
        return sdCard.readSD();
    }
  }
  
  package pattern.Adapter.classAdapter;
  
  public class Client {
    public static void main(String[] args) {
        Computer computer = new Computer();
        SDCard sdCard = new SDCardImpl();
        System.out.println(computer.readSD(sdCard));
  
        System.out.println("------------");
  
        SDAdapterTF adapter = new SDAdapterTF();
        System.out.println(computer.readSD(adapter));
    }
  }
  ```
### 2.3.3.  对象适配器模式
- 实现方式：对象适配器模式可釆用将现有组件库中已经实现的组件引入适配器类中，该类同时实现当前系统的业务接口。
- 【例】读卡器
	- 我们使用对象适配器模式将读卡器的案例进行改写。类图如下：
	- ![](../../assets/software-design-patterns/010_1629847505540-a577fc59-d191-4c11-98de-b573e24b1a28.png)
	- 代码如下：
		- 类适配器模式的代码，我们只需要修改适配器类（SDAdapterTF）和测试类。
		  
		  ```
		  package pattern.Adapter.objectAdapter;
		  
		  public class SDAdapterTF implements SDCard {
		  
		  private TFCard tfCard;
		  
		  public SDAdapterTF(TFCard tfCard) {
		      this.tfCard = tfCard;
		  }
		  
		  public String readSD() {
		      System.out.println("adapter read tf card ");
		      return tfCard.readTF();
		  }
		  
		  public void writeSD(String msg) {
		      System.out.println("adapter write tf card");
		      tfCard.writeTF(msg);
		  }
		  }
		  
		  package pattern.Adapter.objectAdapter;
		  
		  public class Client {
		  public static void main(String[] args) {
		      Computer computer = new Computer();
		      SDCard sdCard = new SDCardImpl();
		      System.out.println(computer.readSD(sdCard));
		  
		      System.out.println("------------");
		  
		      SDAdapterTF adapter = new SDAdapterTF(new TFCardImpl());
		      System.out.println(computer.readSD(adapter));
		  }
		  }
		  ```
	- 注意：还有一个适配器模式是接口适配器模式。当不希望实现一个接口中所有的方法时，可以创建一个抽象类Adapter ，实现所有方法。而此时我们只需要继承该抽象类即可。
- 应用场景
	- 以前开发的系统存在满足新系统功能需求的类，但其接口同新系统的接口不一致。
	- 使用第三方提供的组件，但组件接口定义和自己要求的接口定义不同。
### 2.3.4.  JDK源码解析
- Reader（字符流）、InputStream（字节流）的适配使用的是InputStreamReader。InputStreamReader继承自java.io包中的Reader，对他中的抽象的未实现的方法给出实现。
- 如上代码中的sd（StreamDecoder类对象），在Sun的JDK实现中，实际的方法实现是对sun.nio.cs.StreamDecoder类的同名方法的调用封装。类结构图如下：
- ![](../../assets/software-design-patterns/011_1629847744123-5b1fc3f0-e087-4f64-b151-a28e0f884ce1.png)
	- 从上图可以看出：
	- InputStreamReader是对同样实现了Reader的StreamDecoder的封装。
	- StreamDecoder不是Java SE API中的内容，是Sun JDK给出的自身实现。但我们知道他们对构造方法中的字节流类（InputStream）进行封装，并通过该类进行了字节流和字符流之间的解码转换。
- 结论：
	- 从表层来看，InputStreamReader做了InputStream字节流类到Reader字符流之间的转换。而从如上Sun JDK中的实现类关系结构中可以看出，是StreamDecoder的设计实现在实际上采用了适配器模式。
## 2.4.  装饰者模式
### 2.4.1.  装饰者模式说明
- 指在不改变现有对象结构的情况下，动态地给该对象增加一些职责（即增加其额外功能）的模式。
- 装饰（Decorator）模式中的角色：
	- 抽象构件（Component）角色 ：定义一个抽象接口以规范准备接收附加责任的对象。
	- 具体构件（Concrete Component）角色 ：实现抽象构件，通过装饰角色为其添加一些职责。
	- 抽象装饰（Decorator）角色 ： 继承或实现抽象构件，并包含具体构件的实例，可以通过其子类扩展具体构件的功能。
	- 具体装饰（ConcreteDecorator）角色 ：实现抽象装饰的相关方法，并给具体构件对象添加附加的责任。
- 【例】
	- 快餐店有炒面、炒饭这些快餐，可以额外附加鸡蛋、火腿、培根这些配菜，当然加配菜需要额外加钱，每个配菜的价钱通常不太一样，那么计算总价就会显得比较麻烦。
	  
	  ![](../../assets/software-design-patterns/012_1629935836191-83f94c4d-f59e-4790-b632-01ea0ff16189.png)
	  
	  ```
	  package pattern.Decorator;
	  
	  public abstract class FastFood {
	  
	   private float price;
	  
	   private String desc;
	  
	   public FastFood(float price, String desc) {
	       this.price = price;
	       this.desc = desc;
	   }
	  
	   public FastFood() {
	   }
	  
	   public float getPrice() {
	       return price;
	   }
	  
	   public void setPrice(float price) {
	       this.price = price;
	   }
	  
	   public String getDesc() {
	       return desc;
	   }
	  
	   public void setDesc(String desc) {
	       this.desc = desc;
	   }
	  
	   public abstract float cost();
	  }
	  
	  package pattern.Decorator;
	  
	  public class FiedNoodles extends FastFood{
	  
	   public FiedNoodles(float price, String desc) {
	       super(price, desc);
	   }
	  
	   public FiedNoodles() {
	       super(15, "炒面");
	   }
	  
	   public float cost() {
	       return getPrice();
	   }
	  }
	  
	  package pattern.Decorator;
	  
	  public class FiredRice extends FastFood {
	  
	   public FiredRice() {
	       super(10,"炒饭");
	   }
	  
	   public float cost() {
	       return getPrice();
	   }
	  }
	  
	  package pattern.Decorator;
	  
	  public abstract class Garnish extends FastFood {
	  
	   private FastFood fastFood;
	  
	   public Garnish(float price, String desc, FastFood fastFood) {
	       super(price, desc);
	       this.fastFood = fastFood;
	   }
	  
	   public FastFood getFastFood() {
	       return fastFood;
	   }
	  
	   public void setFastFood(FastFood fastFood) {
	       this.fastFood = fastFood;
	   }
	  }
	  
	  package pattern.Decorator;
	  
	  public class Bacon extends Garnish {
	  
	   public Bacon(FastFood fastFood) {
	       super(2,"培根",fastFood);
	   }
	  
	   public float cost() {
	       return getPrice() + getFastFood().getPrice();
	   }
	  
	   @Override
	   public String getDesc() {
	       return super.getDesc() + getFastFood().getDesc();
	   }
	  }
	  
	  package pattern.Decorator;
	  
	  public class Egg extends Garnish {
	  
	   public Egg(FastFood fastFood) {
	       super(1, "鸡蛋", fastFood);
	   }
	  
	   public float cost() {
	       return getPrice() + getFastFood().getPrice();
	   }
	  
	   @Override
	   public String getDesc() {
	       return super.getDesc() + getFastFood().getDesc();
	   }
	  }
	  
	  //测试类
	  public class Client {
	   public static void main(String[] args) {
	       //点一份炒饭
	       FastFood food = new FriedRice();
	       //花费的价格
	       System.out.println(food.getDesc() + " " + food.cost() + "元");
	  
	       System.out.println("========");
	       //点一份加鸡蛋的炒饭
	       FastFood food1 = new FriedRice();
	  
	       food1 = new Egg(food1);
	       //花费的价格
	       System.out.println(food1.getDesc() + " " + food1.cost() + "元");
	  
	       System.out.println("========");
	       //点一份加培根的炒面
	       FastFood food2 = new FriedNoodles();
	       food2 = new Bacon(food2);
	       //花费的价格
	       System.out.println(food2.getDesc() + " " + food2.cost() + "元");
	   }
	  }
	  ```
### 2.4.2.  装饰者模式小结
- 优势：
	- 饰者模式可以带来比继承更加灵活性的扩展功能，使用更加方便，可以通过组合不同的装饰者对象来获取具有不同行为状态的多样化的结果。装饰者模式比继承更具良好的扩展性，完美的遵循开闭原则，继承是静态的附加责任，装饰者则是动态的附加责任。
	- 装饰类和被装饰类可以独立发展，不会相互耦合，装饰模式是继承的一个替代模式，装饰模式可以动态扩展一个实现类的功能。
- 使用场景
	- 当不能采用继承的方式对系统进行扩充或者采用继承不利于系统扩展和维护时。不能采用继承的情况主要有两类：
		- 第一类是系统中存在大量独立的扩展，为支持每一种组合将产生大量的子类，使得子类数目呈爆炸性增长；
		- 第二类是因为类定义不能继承（如final类）
	- 在不影响其他对象的情况下，以动态、透明的方式给单个对象添加职责。
	- 当对象的功能要求可以动态地添加，也可以再动态地撤销时。
- 代理和装饰者模式的区别
	- 静态代理和装饰者模式的区别：
		- 相同点：
			- 都要实现与目标类相同的业务接口
			- 在两个类中都要声明目标对象
			- 都可以在不修改目标类的前提下增强目标方法
		- 不同点：
			- 目的不同装饰者是为了增强目标对象静态代理是为了保护和隐藏目标对象
			- 获取目标对象构建的地方不同装饰者是由外界传递进来，可以通过构造方法传递静态代理是在代理类内部创建，以此来隐藏目标对象
## 2.5.  桥接模式
- 将抽象与实现分离，使它们可以独立变化。它是用组合关系代替继承关系来实现，从而降低了抽象和实现这两个可变维度的耦合度。
- 桥接（Bridge）模式包含以下主要角色：
	- 抽象化（Abstraction）角色 ：定义抽象类，并包含一个对实现化对象的引用。
	- 扩展抽象化（Refined Abstraction）角色 ：是抽象化角色的子类，实现父类中的业务方法，并通过组合关系调用实现化角色中的业务方法。
	- 实现化（Implementor）角色 ：定义实现化角色的接口，供扩展抽象化角色调用。
	- 具体实现化（Concrete Implementor）角色 ：给出实现化角色接口的具体实现。
- 【例】视频播放器
	- 需要开发一个跨平台视频播放器，可以在不同操作系统平台（如Windows、Mac、Linux等）上播放多种格式的视频文件，常见的视频格式包括RMVB、AVI、WMV等。该播放器包含了两个维度，适合使用桥接模式。
	- ![](../../assets/software-design-patterns/013_1630022234615-5ec2ef55-b20e-49ed-8b7d-55b0206430a8.png)
- 代码实现
  
  ```
  package pattern.Bridge;
  
  public interface VideoFile {
    void decode(String fileName);
  }
  
  package pattern.Bridge;
  
  public class AVIFile implements VideoFile {
  
    public void decode(String fileName) {
        System.out.println("avi视频文件："+ fileName);
    }
  }
  
  package pattern.Bridge;
  
  public class REVBBFile implements VideoFile {
  
    public void decode(String fileName) {
        System.out.println("rmvb文件：" + fileName);
    }
  }
  
  package pattern.Bridge;
  
  public abstract class OperatingSystemVersion {
  
    protected VideoFile videoFile;
  
    public OperatingSystemVersion(VideoFile videoFile) {
        this.videoFile = videoFile;
    }
  
    public abstract void play(String fileName);
  }
  
  package pattern.Bridge;
  
  public class Windows extends OperatingSystemVersion {
  
    public Windows(VideoFile videoFile) {
        super(videoFile);
    }
  
    public void play(String fileName) {
        videoFile.decode(fileName);
    }
  }
  
  package pattern.Bridge;
  
  public class Mac extends OperatingSystemVersion {
  
    public Mac(VideoFile videoFile) {
        super(videoFile);
    }
  
    public void play(String fileName) {
        videoFile.decode(fileName);
    }
  }
  ```
- **好处：**
	- 桥接模式提高了系统的可扩充性，在两个变化维度中任意扩展一个维度，都不需要修改原有系统。如：如果现在还有一种视频文件类型wmv，我们只需要再定义一个类实现VideoFile接口即可，其他类不需要发生变化。
	- 实现细节对客户透明
- **使用场景**
	- 当一个类存在两个独立变化的维度，且这两个维度都需要进行扩展时。
	- 当一个系统不希望使用继承或因为多层次继承导致系统类的个数急剧增加时。
	- 当一个系统需要在构件的抽象化角色和具体化角色之间增加更多的灵活性时。避免在两个层次之间建立静态的继承联系，通过桥接模式可以使它们在抽象层建立一个关联关系。
## 2.6.  外观模式
- 又名门面模式，是一种通过为多个复杂的子系统提供一个一致的接口，而使这些子系统更加容易被访问的模式。该模式对外有一个统一接口，外部应用程序不用关心内部子系统的具体的细节，这样会大大降低应用程序的复杂度，提高了程序的可维护性。
- 外观（Facade）模式是“迪米特法则”的典型应用
- 外观（Facade）模式包含以下主要角色：
	- 外观（Facade）角色：为多个子系统对外提供一个共同的接口。
	- 子系统（Sub System）角色：实现系统的部分功能，客户可以通过外观角色访问它。
- 【例】智能家电控制
	- 小明的爷爷已经60岁了，一个人在家生活：每次都需要打开灯、打开电视、打开空调；睡觉时关闭灯、关闭电视、关闭空调；操作起来都比较麻烦。所以小明给爷爷买了智能音箱，可以通过语音直接控制这些智能家电的开启和关闭。类图如下：
	- ![](../../assets/software-design-patterns/014_1630132230076-ca53e1f9-2de0-440e-a867-c1cee9f81184.png)
	  
	  ```
	  package pattern.Facade;
	  
	  public class TV {
	  
	   public void on(){
	       System.out.println("打开电视机......");
	   }
	  
	   public void off(){
	       System.out.println("关闭电视机......");
	   }
	  
	  }
	  
	  package pattern.Facade;
	  
	  public class Light {
	  
	   public void on(){
	       System.out.println("打开电灯......");
	   }
	  
	   public void off(){
	       System.out.println("关闭电灯......");
	   }
	  
	  }
	  
	  package pattern.Facade;
	  
	  public class AirCondition {
	  
	   public void on(){
	       System.out.println("打开空调......");
	   }
	  
	   public void off(){
	       System.out.println("关闭空调......");
	   }
	  
	  }
	  
	  package pattern.Facade;
	  
	  public class SmartApplicationFacade {
	   //智能音箱
	  
	   private Light light;
	   private TV tv;
	   private AirCondition airCondition;
	  
	   public SmartApplicationFacade() {
	       light = new Light();
	       tv = new TV();
	       airCondition = new AirCondition();
	   }
	  
	   public void say(String message) {
	       if (message.contains("打开")) {
	           on();
	       } else if (message.contains("关闭")) {
	           off();
	       } else {
	           System.out.println("我还听不懂你说的！！！");
	       }
	   }
	  
	   //起床后一键开电器
	   private void on() {
	       System.out.println("起床了");
	       light.on();
	       tv.on();
	       airCondition.on();
	   }
	  
	   //睡觉一键关电器
	   private void off() {
	       System.out.println("睡觉了");
	       light.off();
	       tv.off();
	       airCondition.off();
	   }
	  
	  }
	  ```
- **好处：**
	- 降低了子系统与客户端之间的耦合度，使得子系统的变化不会影响调用它的客户类。
	- 对客户屏蔽了子系统组件，减少了客户处理的对象数目，并使得子系统使用起来更加容易。
- **缺点：**
	- 不符合开闭原则，修改很麻烦
- 使用场景
	- 对分层结构系统构建时，使用外观模式定义子系统中每层的入口点可以简化子系统之间的依赖关系。
	- 当一个复杂系统的子系统很多时，外观模式可以为系统设计一个简单的接口供外界访问。
	- 当客户端与多个子系统之间存在很大的联系时，引入外观模式可将它们分离，从而提高子系统的独立性和可移植性。
## 2.7.  组合模式
- 又名部分整体模式，是用于把一组相似的对象当作一个单一的对象。组合模式依据树形结构来组合对象，用来表示部分以及整体层次。这种类型的设计模式属于结构型模式，它创建了对象组的树形结构。
- 组合模式主要包含三种角色：
	- 抽象根节点（Component）：定义系统各层次对象的共有方法和属性，可以预先定义一些默认行为和属性。
	- 树枝节点（Composite）：定义树枝节点的行为，存储子节点，组合树枝节点和叶子节点形成一个树形结构。
	- 叶子节点（Leaf）：叶子节点对象，其下再无分支，是系统层次遍历的最小单位。
- 【例】软件菜单
	- 如下图，我们在访问别的一些管理系统时，经常可以看到类似的菜单。一个菜单可以包含菜单项（菜单项是指不再包含其他内容的菜单条目），也可以包含带有其他菜单项的菜单，因此使用组合模式描述菜单就很恰当，我们的需求是针对一个菜单，打印出其包含的所有菜单以及菜单项的名称。
	- ![](../../assets/software-design-patterns/015_1630200226161-43c13212-bda6-46fd-ad81-4f7d2fd3d8ef.png)
	  
	  ```
	  public abstract class MenuComponent {
	   protected String name;
	   protected int level;
	  
	   //添加菜单
	   public void add(MenuComponent menuComponent){
	       throw new UnsupportedOperationException();
	   }
	  
	   //移除菜单
	   public void remove(MenuComponent menuComponent){
	       throw new UnsupportedOperationException();
	   }
	  
	   //获取指定的子菜单
	   public MenuComponent getChild(int i){
	       throw new UnsupportedOperationException();
	   }
	  
	   //获取菜单名称
	   public String getName(){
	       return name;
	   }
	  
	   public void print(){
	       throw new UnsupportedOperationException();
	   }
	  }
	  
	  package pattern.Component;
	  
	  import java.util.ArrayList;
	  import java.util.List;
	  
	  public class Menu extends MenuComponent {
	   private List<MenuComponent> menuComponentList;
	  
	   public Menu(String name,int level){
	       this.level = level;
	       this.name = name;
	       menuComponentList = new ArrayList<MenuComponent>();
	   }
	  
	   @Override
	   public void add(MenuComponent menuComponent) {
	       menuComponentList.add(menuComponent);
	   }
	  
	   @Override
	   public void remove(MenuComponent menuComponent) {
	       menuComponentList.remove(menuComponent);
	   }
	  
	   @Override
	   public MenuComponent getChild(int i) {
	       return menuComponentList.get(i);
	   }
	  
	   @Override
	   public void print() {
	  
	       for (int i = 1; i < level; i++) {
	           System.out.print("--");
	       }
	       System.out.println(name);
	       for (MenuComponent menuComponent : menuComponentList) {
	           menuComponent.print();
	       }
	   }
	  }
	  
	  package pattern.Component;
	  
	  public class MenuItem extends MenuComponent {
	  
	   public MenuItem(String name,int level) {
	       this.name = name;
	       this.level = level;
	   }
	  
	   @Override
	   public void print() {
	       for (int i = 1; i < level; i++) {
	           System.out.print("--");
	       }
	       System.out.println(name);
	   }
	  }
	  ```
- 组合模式
	- 透明组合模式
		- 透明组合模式中，抽象根节点角色中声明了所有用于管理成员对象的方法，比如在示例中 MenuComponent 声明了 add、remove 、getChild 方法，这样做的好处是确保所有的构件类都有相同的接口。透明组合模式也是组合模式的标准形式。透明组合模式的缺点是不够安全，因为叶子对象和容器对象在本质上是有区别的，叶子对象不可能有下一个层次的对象，即不可能包含成员对象，因此为其提供 add()、remove() 等方法是没有意义的，这在编译阶段不会出错，但在运行阶段如果调用这些方法可能会出错（如果没有提供相应的错误处理代码）
	- 安全组合模式
		- 在安全组合模式中，在抽象构件角色中没有声明任何用于管理成员对象的方法，而是在树枝节点 Menu 类中声明并实现这些方法。安全组合模式的缺点是不够透明，因为叶子构件和容器构件具有不同的方法，且容器构件中那些用于管理成员对象的方法没有在抽象构件类中定义，因此客户端不能完全针对抽象编程，必须有区别地对待叶子构件和容器构件。
- 优点
	- 组合模式可以清楚地定义分层次的复杂对象，表示对象的全部或部分层次，它让客户端忽略了层次的差异，方便对整个层次结构进行控制。
	- 客户端可以一致地使用一个组合结构或其中单个对象，不必关心处理的是单个对象还是整个组合结构，简化了客户端代码。
	- 在组合模式中增加新的树枝节点和叶子节点都很方便，无须对现有类库进行任何修改，符合“开闭原则”。
	- 组合模式为树形结构的面向对象实现提供了一种灵活的解决方案，通过叶子节点和树枝节点的递归组合，可以形成复杂的树形结构，但对树形结构的控制却非常简单。
- 使用场景
	- 组合模式正是应树形结构而生，所以组合模式的使用场景就是出现树形结构的地方。比如：文件目录显示，多级目录呈现等树形结构数据的操作。
## 2.8.  享元模式
- 运用共享技术来有效地支持大量细粒度对象的复用。它通过共享已经存在的对象来大幅度减少需要创建的对象数量、避免大量相似对象的开销，从而提高系统资源的利用率。
- 享元（Flyweight ）模式中存在以下两种状态：
	- 内部状态，即不会随着环境的改变而改变的可共享部分。
	- 外部状态，指随环境改变而改变的不可以共享的部分。享元模式的实现要领就是区分应用中的这两种状态，并将外部状态外部化。
- 享元模式的主要有以下角色：
	- 抽象享元角色（Flyweight）：通常是一个接口或抽象类，在抽象享元类中声明了具体享元类公共的方法，这些方法可以向外界提供享元对象的内部数据（内部状态），同时也可以通过这些方法来设置外部数据（外部状态）。
	- 具体享元（Concrete Flyweight）角色 ：它实现了抽象享元类，称为享元对象；在具体享元类中为内部状态提供了存储空间。通常我们可以结合单例模式来设计具体享元类，为每一个具体享元类提供唯一的享元对象。
	- 非享元（Unsharable Flyweight)角色 ：并不是所有的抽象享元类的子类都需要被共享，不能被共享的子类可设计为非共享具体享元类；当需要一个非共享具体享元类的对象时可以直接通过实例化创建。
	- 享元工厂（Flyweight Factory）角色 ：负责创建和管理享元角色。当客户对象请求一个享元对象时，享元工厂检査系统中是否存在符合要求的享元对象，如果存在则提供给客户；如果不存在的话，则创建一个新的享元对象。
- 【例】俄罗斯方块
	- 下面的图片是众所周知的俄罗斯方块中的一个个方块，如果在俄罗斯方块这个游戏中，每个不同的方块都是一个实例对象，这些对象就要占用很多的内存空间，下面利用享元模式进行实现。
	  
	  ![](../../assets/software-design-patterns/016_1630280646273-3d35649d-75c7-472e-b190-0d19ae9f1093.png)
	  
	  ```
	  package pattern.Flyweight;
	  
	  public abstract class AbstractBox {
	   public abstract String getShape();
	  
	   public void display(String color) {
	       System.out.println("方块形状：" + this.getShape() + " 颜色：" + color);
	   }
	  }
	  
	  package pattern.Flyweight;
	  
	  public class Ibox extends AbstractBox {
	  
	   public String getShape() {
	       return "I";
	   }
	  }
	  
	  package pattern.Flyweight;
	  
	  public class LBox extends AbstractBox {
	   public String getShape() {
	       return "L";
	   }
	  }
	  
	  package pattern.Flyweight;
	  
	  public class OBox extends AbstractBox {
	   public String getShape() {
	       return "O";
	   }
	  }
	  
	  package pattern.Flyweight;
	  
	  import java.util.HashMap;
	  
	  public class BoxFactory {
	   private static HashMap<String, AbstractBox> map;
	  
	   private BoxFactory() {
	       map = new HashMap<String, AbstractBox>();
	       AbstractBox iBox = new Ibox();
	       AbstractBox lBox = new LBox();
	       AbstractBox oBox = new OBox();
	       map.put("I", iBox);
	       map.put("L", lBox);
	       map.put("O", oBox);
	   }
	  
	   public static final BoxFactory getInstance() {
	       return SingletonHolder.INSTANCE;
	   }
	  
	   private static class SingletonHolder {
	       private static final BoxFactory INSTANCE = new BoxFactory();
	   }
	  
	   public AbstractBox getBox(String key) {
	       return map.get(key);
	   }
	  }
	  ```
- **优点：**
	- 极大减少内存中相似或相同对象数量，节约系统资源，提供系统性能
	- 享元模式中的外部状态相对独立，且不影响内部状态
- **缺点：**
	- 为了使对象可以共享，需要将享元对象的部分状态外部化，分离内部状态和外部状态，使程序逻辑复杂
- **使用场景：**
	- 一个系统有大量相同或者相似的对象，造成内存的大量耗费。
	- 对象的大部分状态都可以外部化，可以将这些外部状态传入对象中。
	- 在使用享元模式时需要维护一个存储享元对象的享元池，而这需要耗费一定的系统资源，因此，应当在需要多次重复使用享元对象时才值得使用享元模式。
# 3.  行为型模式
## 3.1.  概述
- 行为型模式(Behavioral Pattern)是对在不同的对象之间划分责任和算法的抽象化。
- 行为型模式不仅仅关注类和对象的结构，而且重点关注它们之间的相互作用。
- 通过行为型模式，可以更加清晰地划分类与对象的职责，并研究系统在运行时实例对象 之间的交互。在系统运行时，对象并不是孤立的，它们可以通过相互通信与协作完成某些复杂功能，一个对象在运行时也将影响到其他对象的运行。
- 行为型模式分为类行为型模式和对象行为型模式两种：
	- 类行为型模式：类的行为型模式使用继承关系在几个类之间分配行为，类行为型模式主要通过多态等方式来分配父类与子类的职责。
	- 对象行为型模式：对象的行为型模式则使用对象的聚合关联关系来分配行为，对象行为型模式主要是通过对象关联等方式来分配两个或多个类的职责。根据“合成复用原则”，系统中要尽量使用关联关系来取代继承关系，因此大部分行为型设计模式都属于对象行为型设计模式。
## 3.2.  模版模式
- 定义一个操作中的算法骨架，而将算法的一些步骤延迟到子类中，使得子类可以不改变该算法结构的情况下重定义该算法的某些特定步骤。
- 模板方法（Template Method）模式包含以下主要角色：
	- 抽象类（Abstract Class）：负责给出一个算法的轮廓和骨架。它由一个模板方法和若干个基本方法构成。
	- 模板方法：定义了算法的骨架，按某种顺序调用其包含的基本方法。
	- 基本方法：是实现算法各个步骤的方法，是模板方法的组成部分。基本方法又可以分为三种：
		- 抽象方法(Abstract Method) ：一个抽象方法由抽象类声明、由其具体子类实现。
		- 具体方法(Concrete Method) ：一个具体方法由一个抽象类或具体类声明并实现，其子类可以进行覆盖也可以直接继承。
		- 钩子方法(Hook Method) ：在抽象类中已经实现，包括用于判断的逻辑方法和需要子类重写的空方法两种。一般钩子方法是用于判断的逻辑方法，这类方法名一般为isXxx，返回值类型为boolean类型。
- 具体子类（Concrete Class）：实现抽象类中所定义的抽象方法和钩子方法，它们是一个顶级逻辑的组成步骤。
- 【例】炒菜
	- 炒菜的步骤是固定的，分为倒油、热油、倒蔬菜、倒调料品、翻炒等步骤。现通过模板方法模式来用代码模拟。类图如下：
	  
	  ![](../../assets/software-design-patterns/017_1630464272843-937cffb2-78f0-456c-8896-e2de9e1ece4a.png)
	  
	  ```
	  public abstract class AbstractClass {
	   
	   public final void cookProcess() {
	       //第一步：倒油
	       this.pourOil();
	       //第二步：热油
	       this.heatOil();
	       //第三步：倒蔬菜
	       this.pourVegetable();
	       //第四步：倒调味料
	       this.pourSauce();
	       //第五步：翻炒
	       this.fry();
	   }
	  
	   public void pourOil() {
	       System.out.println("倒油");
	   }
	  
	   //第二步：热油是一样的，所以直接实现
	   public void heatOil() {
	       System.out.println("热油");
	   }
	  
	   //第三步：倒蔬菜是不一样的（一个下包菜，一个是下菜心）
	   public abstract void pourVegetable();
	  
	   //第四步：倒调味料是不一样
	   public abstract void pourSauce();
	  
	   //第五步：翻炒是一样的，所以直接实现
	   public void fry(){
	       System.out.println("炒啊炒啊炒到熟啊");
	   }
	  }
	  
	  public class ConcreteClass_BaoCai extends AbstractClass {
	  
	   @Override
	   public void pourVegetable() {
	       System.out.println("下锅的蔬菜是包菜");
	   }
	  
	   @Override
	   public void pourSauce() {
	       System.out.println("下锅的酱料是辣椒");
	   }
	  }
	  
	  public class ConcreteClass_CaiXin extends AbstractClass {
	   @Override
	   public void pourVegetable() {
	       System.out.println("下锅的蔬菜是菜心");
	   }
	  
	   @Override
	   public void pourSauce() {
	       System.out.println("下锅的酱料是蒜蓉");
	   }
	  }
	  
	  public class Client {
	   public static void main(String[] args) {
	       //炒手撕包菜
	       ConcreteClass_BaoCai baoCai = new ConcreteClass_BaoCai();
	       baoCai.cookProcess();
	  
	       //炒蒜蓉菜心
	       ConcreteClass_CaiXin caiXin = new ConcreteClass_CaiXin();
	       caiXin.cookProcess();
	   }
	  }
	  ```
- **优点：**
	- 提高代码复用性将相同部分的代码放在抽象的父类中，而将不同的代码放入不同的子类中。
	- 实现了反向控制通过一个父类调用其子类的操作，通过对子类的具体实现扩展不同的行为，实现了反向控制 ，并符合“开闭原则”。
- **缺点：**
	- 对每个不同的实现都需要定义一个子类，这会导致类的个数增加，系统更加庞大，设计也更加抽象。
	- 父类中的抽象方法由子类实现，子类执行的结果会影响父类的结果，这导致一种反向的控制结构，它提高了代码阅读的难度。
- **适用场景：**
	- 算法的整体步骤很固定，但其中个别部分易变时，这时候可以使用模板方法模式，将容易变的部分抽象出来，供子类实现。
	- 需要通过子类来决定父类算法中某个步骤是否执行，实现子类对父类的反向控制。
## 3.3.  策略模式
- 该模式定义了一系列算法，并将每个算法封装起来，使它们可以相互替换，且算法的变化不会影响使用算法的客户。策略模式属于对象行为模式，它通过对算法进行封装，把使用算法的责任和算法的实现分割开来，并委派给不同的对象对这些算法进行管理。
- 策略模式的主要角色如下：
	- 抽象策略（Strategy）类：这是一个抽象角色，通常由一个接口或抽象类实现。此角色给出所有的具体策略类所需的接口。
	- 具体策略（Concrete Strategy）类：实现了抽象策略定义的接口，提供具体的算法实现或行为。
	- 环境（Context）类：持有一个策略类的引用，最终给客户端调用。
- 【例】促销活动
	- 一家百货公司在定年度的促销活动。针对不同的节日（春节、中秋节、圣诞节）推出不同的促销活动，由促销员将促销活动展示给客户。类图如下：
	  
	  ![](../../assets/software-design-patterns/018_1630540674412-ef9998ee-52ad-41fb-ac17-56aa5af8fb84.png)
	  
	  ```
	  package pattern.Strategy;
	  
	  public interface Strategy {
	   void Show();
	  }
	  
	  package pattern.Strategy;
	  
	  public class StratgyA implements Strategy {
	  
	   public void Show() {
	       System.out.println("买一送一");
	   }
	  }
	  
	  package pattern.Strategy;
	  
	  public class StratgyB implements Strategy {
	  
	   public void Show() {
	       System.out.println("买100减30");
	   }
	  }
	  
	  package pattern.Strategy;
	  
	  public class StratgyC implements Strategy {
	  
	   public void Show() {
	       System.out.println("买200送80");
	   }
	  }
	  
	  package pattern.Strategy;
	  
	  public class Saleman {
	   public class SalesMan {
	       //持有抽象策略角色的引用
	       private Strategy strategy;
	  
	       public SalesMan(Strategy strategy) {
	           this.strategy = strategy;
	       }
	  
	       //向客户展示促销活动
	       public void salesManShow(){
	           strategy.Show();
	       }
	   }
	  }
	  ```
- **优点：**
	- 策略类之间可以自由切换由于策略类都实现同一个接口，所以使它们之间可以自由切换。
	- 易于扩展增加一个新的策略只需要添加一个具体的策略类即可，基本不需要改变原有的代码，符合“开闭原则“
	- 避免使用多重条件选择语句（if else），充分体现面向对象设计思想。
- **缺点：**
	- 客户端必须知道所有的策略类，并自行决定使用哪一个策略类。
	- 策略模式将造成产生很多策略类，可以通过使用享元模式在一定程度上减少对象的数量。
- 使用场景
	- 一个系统需要动态地在几种算法中选择一种时，可将每个算法封装到策略类中。
	- 一个类定义了多种行为，并且这些行为在这个类的操作中以多个条件语句的形式出现，可将每个条件分支移入它们各自的策略类中以代替这些条件语句。
	- 系统中各算法彼此完全独立，且要求对客户隐藏具体算法的实现细节时。
	- 系统要求使用算法的客户不应该知道其操作的数据时，可使用策略模式来隐藏与算法相关的数据结构。
	- 多个类只区别在表现行为不同，可以使用策略模式，在运行时动态选择具体要执行的行为。
## 3.4.  命令模式
- 将一个请求封装为一个对象，使发出请求的责任和执行请求的责任分割开。这样两者之间通过命令对象进行沟通，这样方便将命令对象进行存储、传递、调用、增加与管理。
- 命令模式包含以下主要角色：
	- 抽象命令类（Command）角色： 定义命令的接口，声明执行的方法。
	- 具体命令（Concrete Command）角色：具体的命令，实现命令接口；通常会持有接收者，并调用接收者的功能来完成命令要执行的操作。
	- 实现者/接收者（Receiver）角色： 接收者，真正执行命令的对象。任何类都可能成为一个接收者，只要它能够实现命令要求实现的相应功能。
	- 调用者/请求者（Invoker）角色： 要求命令对象执行请求，通常会持有命令对象，可以持有很多的命令对象。这个是客户端真正触发命令并要求命令执行相应操作的地方，也就是说相当于使用命令对象的入口。
- 【例】
	- 将上面的案例用代码实现，那我们就需要分析命令模式的角色在该案例中由谁来充当。
	- 服务员： 就是调用者角色，由她来发起命令。
	- 资深大厨： 就是接收者角色，真正命令执行的对象。
	- 订单： 命令中包含订单。
	  
	  ![](../../assets/software-design-patterns/019_1630625136837-73cc8615-7ef8-4f9f-928d-af465928c5e9.png)
	  
	  ```
	  package pattern.command;
	  
	  public interface Command {
	   void execute();//只需要定义一个统一的执行方法
	  }
	  
	  package pattern.command;
	  
	  import java.util.HashMap;
	  import java.util.Map;
	  
	  public class Order {
	   // 餐桌号码
	   private int diningTable;
	  
	   // 用来存储餐名并记录份数
	   private Map<String, Integer> foodDic = new HashMap<String, Integer>();
	  
	   public int getDiningTable() {
	       return diningTable;
	   }
	  
	   public void setDiningTable(int diningTable) {
	       this.diningTable = diningTable;
	   }
	  
	   public Map<String, Integer> getFoodDic() {
	       return foodDic;
	   }
	  
	   public void setFoodDic(String name, int num) {
	       foodDic.put(name,num);
	   }
	  }
	  
	  package pattern.command;
	  
	  import java.util.Set;
	  
	  public class OrderCommand implements Command {
	  
	   //持有接受者对象
	   private SeniorChef receiver;
	   private Order order;
	  
	   public OrderCommand(SeniorChef receiver, Order order){
	       this.receiver = receiver;
	       this.order = order;
	   }
	  
	   public void execute()  {
	       System.out.println(order.getDiningTable() + "桌的订单：");
	       Set<String> keys = order.getFoodDic().keySet();
	       for (String key : keys) {
	           receiver.makeFood(order.getFoodDic().get(key),key);
	       }
	  
	       try {
	           Thread.sleep(100);//停顿一下 模拟做饭的过程
	       } catch (InterruptedException e) {
	           e.printStackTrace();
	       }
	  
	       System.out.println(order.getDiningTable() + "桌的饭弄好了");
	   }
	  }
	  
	  package pattern.command;
	  
	  public class SeniorChef {
	   public void makeFood(int num,String foodName) {
	       System.out.println(num + "份" + foodName);
	   }
	  }
	  
	  package pattern.command;
	  
	  import java.util.ArrayList;
	  
	  public class Waitor {
	   private ArrayList<Command> commands;//可以持有很多的命令对象
	  
	   public Waitor() {
	       commands = new ArrayList();
	   }
	  
	   public void setCommand(Command cmd){
	       commands.add(cmd);
	   }
	  
	   // 发出命令 喊 订单来了，厨师开始执行
	   public void orderUp() {
	       System.out.println("美女服务员：叮咚，大厨，新订单来了.......");
	       for (int i = 0; i < commands.size(); i++) {
	           Command cmd = commands.get(i);
	           if (cmd != null) {
	               cmd.execute();
	           }
	       }
	   }
	  }
	  ```
- **优点：**
	- 降低系统的耦合度。命令模式能将调用操作的对象与实现该操作的对象解耦。
	- 增加或删除命令非常方便。采用命令模式增加与删除命令不会影响其他类，它满足“开闭原则”，对扩展比较灵活。
	- 可以实现宏命令。命令模式可以与组合模式结合，将多个命令装配成一个组合命令，即宏命令。
	- 方便实现 Undo 和 Redo 操作。命令模式可以与后面介绍的备忘录模式结合，实现命令的撤销与恢复。
- **缺点：**
	- 使用命令模式可能会导致某些系统有过多的具体命令类。
	- 系统结构更加复杂。
- **使用场景**
	- 系统需要将请求调用者和请求接收者解耦，使得调用者和接收者不直接交互。
	- 系统需要在不同的时间指定请求、将请求排队和执行请求。
	- 系统需要支持命令的撤销(Undo)操作和恢复(Redo)操作。
## 3.5.  责任链模式
- 为了避免请求发送者与多个请求处理者耦合在一起，将所有请求的处理者通过前一对象记住其下一个对象的引用而连成一条链；当有请求发生时，可将请求沿着这条链传递，直到有对象处理它为止。
- 职责链模式主要包含以下角色:
	- 抽象处理者（Handler）角色：定义一个处理请求的接口，包含抽象处理方法和一个后继连接。
	- 具体处理者（Concrete Handler）角色：实现抽象处理者的处理方法，判断能否处理本次请求，如果可以处理请求则处理，否则将该请求转给它的后继者。
	- 客户类（Client）角色：创建处理链，并向链头的具体处理者对象提交请求，它不关心处理细节和请求的传递过程。
- 【例】请假流程
	- 现需要开发一个请假流程控制系统。请假一天以下的假只需要小组长同意即可；请假1天到3天的假还需要部门经理同意；请求3天到7天还需要总经理同意才行。
	  
	  ![](../../assets/software-design-patterns/020_1630708842077-88dc6779-e35c-4add-bcf5-64497298988d.png)
	  
	  ```
	  //请假条
	  public class LeaveRequest {
	   private String name;//姓名
	   private int num;//请假天数
	   private String content;//请假内容
	  
	   public LeaveRequest(String name, int num, String content) {
	       this.name = name;
	       this.num = num;
	       this.content = content;
	   }
	  
	   public String getName() {
	       return name;
	   }
	  
	   public int getNum() {
	       return num;
	   }
	  
	   public String getContent() {
	       return content;
	   }
	  }
	  
	  //处理者抽象类
	  public abstract class Handler {
	   protected final static int NUM_ONE = 1;
	   protected final static int NUM_THREE = 3;
	   protected final static int NUM_SEVEN = 7;
	  
	   //该领导处理的请假天数区间
	   private int numStart;
	   private int numEnd;
	  
	   //领导上面还有领导
	   private Handler nextHandler;
	  
	   //设置请假天数范围 上不封顶
	   public Handler(int numStart) {
	       this.numStart = numStart;
	   }
	  
	   //设置请假天数范围
	   public Handler(int numStart, int numEnd) {
	       this.numStart = numStart;
	       this.numEnd = numEnd;
	   }
	  
	   //设置上级领导
	   public void setNextHandler(Handler nextHandler){
	       this.nextHandler = nextHandler;
	   }
	  
	   //提交请假条
	   public final void submit(LeaveRequest leave){
	       if(0 == this.numStart){
	           return;
	       }
	  
	       //如果请假天数达到该领导者的处理要求
	       if(leave.getNum() >= this.numStart){
	           this.handleLeave(leave);
	  
	           //如果还有上级 并且请假天数超过了当前领导的处理范围
	           if(null != this.nextHandler && leave.getNum() > numEnd){
	               this.nextHandler.submit(leave);//继续提交
	           } else {
	               System.out.println("流程结束");
	           }
	       }
	   }
	  
	   //各级领导处理请假条方法
	   protected abstract void handleLeave(LeaveRequest leave);
	  }
	  
	  //小组长
	  public class GroupLeader extends Handler {
	   public GroupLeader() {
	       //小组长处理1-3天的请假
	       super(Handler.NUM_ONE, Handler.NUM_THREE);
	   }
	  
	   @Override
	   protected void handleLeave(LeaveRequest leave) {
	       System.out.println(leave.getName() + "请假" + leave.getNum() + "天," + leave.getContent() + "。");
	       System.out.println("小组长审批：同意。");
	   }
	  }
	  
	  //部门经理
	  public class Manager extends Handler {
	   public Manager() {
	       //部门经理处理3-7天的请假
	       super(Handler.NUM_THREE, Handler.NUM_SEVEN);
	   }
	  
	   @Override
	   protected void handleLeave(LeaveRequest leave) {
	       System.out.println(leave.getName() + "请假" + leave.getNum() + "天," + leave.getContent() + "。");
	       System.out.println("部门经理审批：同意。");
	   }
	  }
	  
	  //总经理
	  public class GeneralManager extends Handler {
	   public GeneralManager() {
	       //部门经理处理7天以上的请假
	       super(Handler.NUM_SEVEN);
	   }
	  
	   @Override
	   protected void handleLeave(LeaveRequest leave) {
	       System.out.println(leave.getName() + "请假" + leave.getNum() + "天," + leave.getContent() + "。");
	       System.out.println("总经理审批：同意。");
	   }
	  }
	  
	  //测试类
	  public class Client {
	   public static void main(String[] args) {
	       //请假条来一张
	       LeaveRequest leave = new LeaveRequest("小花",5,"身体不适");
	  
	       //各位领导
	       GroupLeader groupLeader = new GroupLeader();
	       Manager manager = new Manager();
	       GeneralManager generalManager = new GeneralManager();
	  
	       groupLeader.setNextHandler(manager);//小组长的领导是部门经理
	       manager.setNextHandler(generalManager);//部门经理的领导是总经理
	       //之所以在这里设置上级领导，是因为可以根据实际需求来更改设置，如果实战中上级领导人都是固定的，则可以移到领导实现类中。
	  
	       //提交申请
	       groupLeader.submit(leave);
	   }
	  }
	  ```
- **优点：**
	- 降低了对象之间的耦合度该模式降低了请求发送者和接收者的耦合度。
	- 增强了系统的可扩展性可以根据需要增加新的请求处理类，满足开闭原则。
	- 增强了给对象指派职责的灵活性当工作流程发生变化，可以动态地改变链内的成员或者修改它们的次序，也可动态地新增或者删除责任。
	- 责任链简化了对象之间的连接一个对象只需保持一个指向其后继者的引用，不需保持其他所有处理者的引用，这避免了使用众多的 if 或者 if···else 语句。
	- 责任分担每个类只需要处理自己该处理的工作，不能处理的传递给下一个对象完成，明确各类的责任范围，符合类的单一职责原则。
- **缺点：**
	- 不能保证每个请求一定被处理。由于一个请求没有明确的接收者，所以不能保证它一定会被处理，该请求可能一直传到链的末端都得不到处理。
	- 对比较长的职责链，请求的处理可能涉及多个处理对象，系统性能将受到一定影响。
	- 职责链建立的合理性要靠客户端来保证，增加了客户端的复杂性，可能会由于职责链的错误设置而导致系统出错，如可能会造成循环调用。
## 3.6.  状态模式
- 对有状态的对象，把复杂的“判断逻辑”提取到不同的状态对象中，允许状态对象在其内部状态发生改变时改变其行为。
- 状态模式包含以下主要角色。
	- 环境（Context）角色：也称为上下文，它定义了客户程序需要的接口，维护一个当前状态，并将与状态相关的操作委托给当前状态对象来处理。
	- 抽象状态（State）角色：定义一个接口，用以封装环境对象中的特定状态所对应的行为。
	- 具体状态（Concrete State）角色：实现抽象状态所对应的行为。
- 【例】
	- 通过按钮来控制一个电梯的状态，一个电梯有开门状态，关门状态，停止状态，运行状态。每一种状态改变，都有可能要根据其他状态来更新处理。例如，如果电梯门现在处于运行时状态，就不能进行开门操作，而如果电梯门是停止状态，就可以执行开门操作。
	  
	  ![](../../assets/software-design-patterns/021_1630803821976-e2f35ee3-689f-41f3-bd62-a9b4466cedd3.png)
	  
	  ```
	  //抽象状态类
	  public abstract class LiftState {
	   //定义一个环境角色，也就是封装状态的变化引起的功能变化
	   protected Context context;
	  
	   public void setContext(Context context) {
	       this.context = context;
	   }
	  
	   //电梯开门动作
	   public abstract void open();
	  
	   //电梯关门动作
	   public abstract void close();
	  
	   //电梯运行动作
	   public abstract void run();
	  
	   //电梯停止动作
	   public abstract void stop();
	  }
	  
	  //开启状态
	  public class OpenningState extends LiftState {
	  
	   //开启当然可以关闭了，我就想测试一下电梯门开关功能
	   @Override
	   public void open() {
	       System.out.println("电梯门开启...");
	   }
	  
	   @Override
	   public void close() {
	       //状态修改
	       super.context.setLiftState(Context.closeingState);
	       //动作委托为CloseState来执行，也就是委托给了ClosingState子类执行这个动作
	       super.context.getLiftState().close();
	   }
	  
	   //电梯门不能开着就跑，这里什么也不做
	   @Override
	   public void run() {
	       //do nothing
	   }
	  
	   //开门状态已经是停止的了
	   @Override
	   public void stop() {
	       //do nothing
	   }
	  }
	  
	  //运行状态
	  public class RunningState extends LiftState {
	  
	   //运行的时候开电梯门？你疯了！电梯不会给你开的
	   @Override
	   public void open() {
	       //do nothing
	   }
	  
	   //电梯门关闭？这是肯定了
	   @Override
	   public void close() {//虽然可以关门，但这个动作不归我执行
	       //do nothing
	   }
	  
	   //这是在运行状态下要实现的方法
	   @Override
	   public void run() {
	       System.out.println("电梯正在运行...");
	   }
	  
	   //这个事绝对是合理的，光运行不停止还有谁敢做这个电梯？！估计只有上帝了
	   @Override
	   public void stop() {
	       super.context.setLiftState(Context.stoppingState);
	       super.context.stop();
	   }
	  }
	  
	  //停止状态
	  public class StoppingState extends LiftState {
	  
	   //停止状态，开门，那是要的！
	   @Override
	   public void open() {
	       //状态修改
	       super.context.setLiftState(Context.openningState);
	       //动作委托为CloseState来执行，也就是委托给了ClosingState子类执行这个动作
	       super.context.getLiftState().open();
	   }
	  
	   @Override
	   public void close() {//虽然可以关门，但这个动作不归我执行
	       //状态修改
	       super.context.setLiftState(Context.closeingState);
	       //动作委托为CloseState来执行，也就是委托给了ClosingState子类执行这个动作
	       super.context.getLiftState().close();
	   }
	  
	   //停止状态再跑起来，正常的很
	   @Override
	   public void run() {
	       //状态修改
	       super.context.setLiftState(Context.runningState);
	       //动作委托为CloseState来执行，也就是委托给了ClosingState子类执行这个动作
	       super.context.getLiftState().run();
	   }
	  
	   //停止状态是怎么发生的呢？当然是停止方法执行了
	   @Override
	   public void stop() {
	       System.out.println("电梯停止了...");
	   }
	  }
	  
	  //关闭状态
	  public class ClosingState extends LiftState {
	  
	   @Override
	   //电梯门关闭，这是关闭状态要实现的动作
	   public void close() {
	       System.out.println("电梯门关闭...");
	   }
	  
	   //电梯门关了再打开，逗你玩呢，那这个允许呀
	   @Override
	   public void open() {
	       super.context.setLiftState(Context.openningState);
	       super.context.open();
	   }
	  
	   //电梯门关了就跑，这是再正常不过了
	   @Override
	   public void run() {
	       super.context.setLiftState(Context.runningState);
	       super.context.run();
	   }
	  
	   //电梯门关着，我就不按楼层
	   @Override
	   public void stop() {
	       super.context.setLiftState(Context.stoppingState);
	       super.context.stop();
	   }
	  }
	  
	  //环境角色
	  public class Context {
	   //定义出所有的电梯状态
	   public final static OpenningState openningState = new OpenningState();//开门状态，这时候电梯只能关闭
	   public final static ClosingState closeingState = new ClosingState();//关闭状态，这时候电梯可以运行、停止和开门
	   public final static RunningState runningState = new RunningState();//运行状态，这时候电梯只能停止
	   public final static StoppingState stoppingState = new StoppingState();//停止状态，这时候电梯可以开门、运行
	  
	   //定义一个当前电梯状态
	   private LiftState liftState;
	  
	   public LiftState getLiftState() {
	       return this.liftState;
	   }
	  
	   public void setLiftState(LiftState liftState) {
	       //当前环境改变
	       this.liftState = liftState;
	       //把当前的环境通知到各个实现类中
	       this.liftState.setContext(this);
	   }
	  
	   public void open() {
	       this.liftState.open();
	   }
	  
	   public void close() {
	       this.liftState.close();
	   }
	  
	   public void run() {
	       this.liftState.run();
	   }
	  
	   public void stop() {
	       this.liftState.stop();
	   }
	  }
	  
	  //测试类
	  public class Client {
	   public static void main(String[] args) {
	       Context context = new Context();
	       context.setLiftState(new ClosingState());
	  
	       context.open();
	       context.close();
	       context.run();
	       context.stop();
	   }
	  }
	  ```
- **优点：**
	- 将所有与某个状态有关的行为放到一个类中，并且可以方便地增加新的状态，只需要改变对象状态即可改变对象的行为。
	- 允许状态转换逻辑与状态对象合成一体，而不是某一个巨大的条件语句块。
- **缺点：**
	- 状态模式的使用必然会增加系统类和对象的个数。
	- 状态模式的结构与实现都较为复杂，如果使用不当将导致程序结构和代码的混乱。
	- 状态模式对"开闭原则"的支持并不太好。
- **使用场景**
	- 当一个对象的行为取决于它的状态，并且它必须在运行时根据状态改变它的行为时，就可以考虑使用状态模式。
	- 一个操作中含有庞大的分支结构，并且这些分支决定于对象的状态时。
## 3.7.  观察者模式
- 又被称为发布-订阅（Publish/Subscribe）模式，它定义了一种一对多的依赖关系，让多个观察者对象同时监听某一个主题对象。这个主题对象在状态变化时，会通知所有的观察者对象，使他们能够自动更新自己。
- 在观察者模式中有如下角色：
	- Subject：抽象主题（抽象被观察者），抽象主题角色把所有观察者对象保存在一个集合里，每个主题都可以有任意数量的观察者，抽象主题提供一个接口，可以增加和删除观察者对象。
	- ConcreteSubject：具体主题（具体被观察者），该角色将有关状态存入具体观察者对象，在具体主题的内部状态发生改变时，给所有注册过的观察者发送通知。
	- Observer：抽象观察者，是观察者的抽象类，它定义了一个更新接口，使得在得到主题更改通知时更新自己。
	- ConcrereObserver：具体观察者，实现抽象观察者定义的更新接口，以便在得到主题更改通知时更新自身的状态。
- 【例】微信公众号
	- 在使用微信公众号时，大家都会有这样的体验，当你关注的公众号中有新内容更新的话，它就会推送给关注公众号的微信用户端。我们使用观察者模式来模拟这样的场景，微信用户就是观察者，微信公众号是被观察者，有多个的微信用户关注了程序猿这个公众号。
	  
	  ![](../../assets/software-design-patterns/022_1630903452926-cb2ab35e-0411-42b7-a1cf-05d91bbaf929.png)
	  
	  ```
	  public interface Observer {
	   void update(String message);
	  }
	  
	  public class WeixinUser implements Observer {
	   // 微信用户名
	   private String name;
	  
	   public WeixinUser(String name) {
	       this.name = name;
	   }
	   @Override
	   public void update(String message) {
	       System.out.println(name + "-" + message);
	   }
	  }
	  
	  public interface Subject {
	   //增加订阅者
	   public void attach(Observer observer);
	  
	   //删除订阅者
	   public void detach(Observer observer);
	   
	   //通知订阅者更新消息
	   public void notify(String message);
	  }
	  
	  public class SubscriptionSubject implements Subject {
	   //储存订阅公众号的微信用户
	   private List<Observer> weixinUserlist = new ArrayList<Observer>();
	  
	   @Override
	   public void attach(Observer observer) {
	       weixinUserlist.add(observer);
	   }
	  
	   @Override
	   public void detach(Observer observer) {
	       weixinUserlist.remove(observer);
	   }
	  
	   @Override
	   public void notify(String message) {
	       for (Observer observer : weixinUserlist) {
	           observer.update(message);
	       }
	   }
	  }
	  
	  public class Client {
	   public static void main(String[] args) {
	       SubscriptionSubject mSubscriptionSubject=new SubscriptionSubject();
	       //创建微信用户
	       WeixinUser user1=new WeixinUser("孙悟空");
	       WeixinUser user2=new WeixinUser("猪悟能");
	       WeixinUser user3=new WeixinUser("沙悟净");
	       //订阅公众号
	       mSubscriptionSubject.attach(user1);
	       mSubscriptionSubject.attach(user2);
	       mSubscriptionSubject.attach(user3);
	       //公众号更新发出消息给订阅的微信用户
	       mSubscriptionSubject.notify("传智黑马的专栏更新了");
	   }
	  }
	  ```
- **优点：**
	- 降低了目标与观察者之间的耦合关系，两者之间是抽象耦合关系。
	- 被观察者发送通知，所有注册的观察者都会收到信息【可以实现广播机制】
- **缺点：**
	- 如果观察者非常多的话，那么所有的观察者收到被观察者发送的通知会耗时
	- 如果被观察者有循环依赖的话，那么被观察者发送通知会使观察者循环调用，会导致系统崩溃
- **使用场景**
	- 对象间存在一对多关系，一个对象的状态发生改变会影响其他对象。
	- 当一个抽象模型有两个方面，其中一个方面依赖于另一方面时。
## 3.8.  中介者模式
- 又叫调停模式，定义一个中介角色来封装一系列对象之间的交互，使原有对象之间的耦合松散，且可以独立地改变它们之间的交互。
- 中介者模式包含以下主要角色：
	- 抽象中介者（Mediator）角色：它是中介者的接口，提供了同事对象注册与转发同事对象信息的抽象方法。
	- 具体中介者（ConcreteMediator）角色：实现中介者接口，定义一个 List 来管理同事对象，协调各个同事角色之间的交互关系，因此它依赖于同事角色。
	- 抽象同事类（Colleague）角色：定义同事类的接口，保存中介者对象，提供同事对象交互的抽象方法，实现所有相互影响的同事类的公共功能。
	- 具体同事类（Concrete Colleague）角色：是抽象同事类的实现者，当需要与其他同事对象交互时，由中介者对象负责后续的交互。
- 【例】租房
	- 现在租房基本都是通过房屋中介，房主将房屋托管给房屋中介，而租房者从房屋中介获取房屋信息。房屋中介充当租房者与房屋所有者之间的中介者。
	  
	  ![](../../assets/software-design-patterns/023_1630970709772-d3fbf0b8-dc2f-4aae-887d-524786d08f18.png)
	  
	  ```
	  package pattern.Mediator;
	  
	  public abstract class Mediator {
	   //申明一个联络方法
	   public abstract void constact(String message,Person person);
	  }
	  
	  package pattern.Mediator;
	  
	  public abstract class Person {
	   protected String name;
	   protected Mediator mediator;
	  
	   public Person(String name,Mediator mediator){
	       this.name = name;
	       this.mediator = mediator;
	   }
	  }
	  
	  package pattern.Mediator;
	  
	  public class MediatorStructure extends Mediator {
	  
	   //首先中介结构必须知道所有房主和租房者的信息
	   private HouseOwner houseOwner;
	   private Tenant tenant;
	  
	   public HouseOwner getHouseOwner() {
	       return houseOwner;
	   }
	  
	   public void setHouseOwner(HouseOwner houseOwner) {
	       this.houseOwner = houseOwner;
	   }
	  
	   public Tenant getTenant() {
	       return tenant;
	   }
	  
	   public void setTenant(Tenant tenant) {
	       this.tenant = tenant;
	   }
	  
	   public void constact(String message, Person person) {
	       if (person == houseOwner) {          //如果是房主，则租房者获得信息
	           tenant.getMessage(message);
	       } else {       //反正则是房主获得信息
	           houseOwner.getMessage(message);
	       }
	   }
	  
	  }
	  
	  package pattern.Mediator;
	  
	  public class HouseOwner extends Person {
	  
	   public HouseOwner(String name, Mediator mediator) {
	       super(name, mediator);
	   }
	  
	   //与中介者联系
	   public void constact(String message){
	       mediator.constact(message, this);
	   }
	  
	   //获取信息
	   public void getMessage(String message){
	       System.out.println("房主" + name +"获取到的信息：" + message);
	   }
	  
	  }
	  
	  package pattern.Mediator;
	  
	  public class Tenant extends Person {
	  
	   public Tenant(String name, Mediator mediator) {
	       super(name, mediator);
	   }
	  
	   //与中介者联系
	   public void constact(String message){
	       mediator.constact(message, this);
	   }
	  
	   //获取信息
	   public void getMessage(String message){
	       System.out.println("租房者" + name +"获取到的信息：" + message);
	   }
	  
	  }
	  ```
- **优点：**
	- 松散耦合中介者模式通过把多个同事对象之间的交互封装到中介者对象里面，从而使得同事对象之间松散耦合，基本上可以做到互补依赖。这样一来，同事对象就可以独立地变化和复用，而不再像以前那样“牵一处而动全身”了。
	- 集中控制交互多个同事对象的交互，被封装在中介者对象里面集中管理，使得这些交互行为发生变化的时候，只需要修改中介者对象就可以了，当然如果是已经做好的系统，那么就扩展中介者对象，而各个同事类不需要做修改。
	- 一对多关联转变为一对一的关联没有使用中介者模式的时候，同事对象之间的关系通常是一对多的，引入中介者对象以后，中介者对象和同事对象的关系通常变成双向的一对一，这会让对象的关系更容易理解和实现。
- **缺点：**
	- 当同事类太多时，中介者的职责将很大，它会变得复杂而庞大，以至于系统难以维护
- **使用场景**
	- 系统中对象之间存在复杂的引用关系，系统结构混乱且难以理解。
	- 当想创建一个运行于多个类之间的对象，又不想生成新的子类时。
## 3.9.  迭代器模式
- 提供一个对象来顺序访问聚合对象中的一系列数据，而不暴露聚合对象的内部表示。
- 迭代器模式主要包含以下角色：
	- 抽象聚合（Aggregate）角色：定义存储、添加、删除聚合元素以及创建迭代器对象的接口。
	- 具体聚合（ConcreteAggregate）角色：实现抽象聚合类，返回一个具体迭代器的实例。
	- 抽象迭代器（Iterator）角色：定义访问和遍历聚合元素的接口，通常包含 hasNext()、next() 等方法。
	- 具体迭代器（Concretelterator）角色：实现抽象迭代器接口中所定义的方法，完成对聚合对象的遍历，记录遍历的当前位置。
- 【例】
	- 定义一个可以存储学生对象的容器对象，将遍历该容器的功能交由迭代器实现，涉及到的类如下：
	  
	  ![](../../assets/software-design-patterns/024_1631058249920-f085f328-5f5e-4bc8-8a4a-8b094e74408c.png)
	  
	  ```
	  package pattern.Iterator;
	  
	  public class Student {
	  
	   private String Name;
	   private int Number;
	  
	   public String getName() {
	       return Name;
	   }
	  
	   public void setName(String name) {
	       Name = name;
	   }
	  
	   public int getNumber() {
	       return Number;
	   }
	  
	   public void setNumber(int number) {
	       Number = number;
	   }
	  
	   @Override
	   public String toString() {
	       return "Student{" +
	               "Name='" + Name + '\'' +
	               ", Number=" + Number +
	               '}';
	   }
	  }
	  
	  package pattern.Iterator;
	  
	  public interface StudentIterator {
	   boolean hasNext();
	   Student next();
	  }
	  
	  package pattern.Iterator;
	  
	  import java.util.List;
	  
	  public class StudentIteratorImpl implements StudentIterator {
	  
	   private List<Student> list;
	   private int position = 0;
	  
	   public StudentIteratorImpl(List<Student> list) {
	       this.list = list;
	   }
	  
	   public boolean hasNext() {
	       return position < list.size();
	   }
	  
	   public Student next() {
	       Student currentStudent = list.get(position);
	       position ++;
	       return currentStudent;
	   }
	  }
	  
	  package pattern.Iterator;
	  
	  public interface StudentAggregate {
	   void addStudent(Student student);
	  
	   void removeStudent(Student student);
	  
	   StudentIterator getStudentIterator();
	  }
	  
	  package pattern.Iterator;
	  
	  import java.util.ArrayList;
	  import java.util.List;
	  
	  public class StudentAggregateImpl implements StudentAggregate {
	   private List<Student> list = new ArrayList<Student>();  // 学生列表
	  
	   public void addStudent(Student student) {
	       this.list.add(student);
	   }
	  
	   public void removeStudent(Student student) {
	       this.list.remove(student);
	   }
	  
	   public StudentIterator getStudentIterator() {
	       return new StudentIteratorImpl(list);
	   }
	  }
	  ```
- **优点：**
	- 它支持以不同的方式遍历一个聚合对象，在同一个聚合对象上可以定义多种遍历方式。在迭代器模式中只需要用一个不同的迭代器来替换原有迭代器即可改变遍历算法，我们也可以自己定义迭代器的子类以支持新的遍历方式。
	- 迭代器简化了聚合类。由于引入了迭代器，在原有的聚合对象中不需要再自行提供数据遍历等方法，这样可以简化聚合类的设计。
	- 在迭代器模式中，由于引入了抽象层，增加新的聚合类和迭代器类都很方便，无须修改原有代码，满足 “开闭原则” 的要求。
- **缺点：**
	- 增加了类的个数，这在一定程度上增加了系统的复杂性。
- **使用场景**
	- 当需要为聚合对象提供多种遍历方式时。
	- 当需要为遍历不同的聚合结构提供一个统一的接口时。
	- 当访问一个聚合对象的内容而无须暴露其内部细节的表示时。
## 3.10.  访问者模式
- 封装一些作用于某种数据结构中的各元素的操作，它可以在不改变这个数据结构的前提下定义作用于这些元素的新的操作。
- 访问者模式包含以下主要角色:
	- 抽象访问者（Visitor）角色：定义了对每一个元素（Element）访问的行为，它的参数就是可以访问的元素，它的方法个数理论上来讲与元素类个数（Element的实现类个数）是一样的，从这点不难看出，访问者模式要求元素类的个数不能改变。
	- 具体访问者（ConcreteVisitor）角色：给出对每一个元素类访问时所产生的具体行为。
	- 抽象元素（Element）角色：定义了一个接受访问者的方法（accept），其意义是指，每一个元素都要可以被访问者访问。
	- 具体元素（ConcreteElement）角色： 提供接受访问方法的具体实现，而这个具体的实现，通常情况下是使用访问者提供的访问该元素类的方法。
	- 对象结构（Object Structure）角色：定义当中所提到的对象结构，对象结构是一个抽象表述，具体点可以理解为一个具有容器性质或者复合对象特性的类，它会含有一组元素（Element），并且可以迭代这些元素，供访问者访问。
- 【例】给宠物喂食
	- 现在养宠物的人特别多，我们就以这个为例，当然宠物还分为狗，猫等，要给宠物喂食的话，主人可以喂，其他人也可以喂食。
		- 访问者角色：给宠物喂食的人
		- 具体访问者角色：主人、其他人
		- 抽象元素角色：动物抽象类
		- 具体元素角色：宠物狗、宠物猫
		- 结构对象角色：主人家
		  
		  ![](../../assets/software-design-patterns/025_1631142532666-7be3db4a-20a9-4938-a3fd-1841ececfa7d.png)
		  
		  ```
		  package pattern.Visitor;
		  
		  public interface Animal {
		  void accept(Person person);
		  }
		  
		  package pattern.Visitor;
		  
		  public class Cat implements Animal {
		  
		  public void accept(Person person) {
		      person.feed(this);
		      System.out.println("好好吃，喵喵喵！！！");
		  }
		  }
		  
		  package pattern.Visitor;
		  
		  public class Dog implements Animal {
		  
		  public void accept(Person person) {
		      person.feed(this);
		      System.out.println("好好吃，汪汪汪！！！");
		  }
		  }
		  
		  package pattern.Visitor;
		  
		  public interface Person {
		  void feed(Cat cat);
		  
		  void feed(Dog dog);
		  }
		  
		  package pattern.Visitor;
		  
		  public class Owner implements Person {
		  public void feed(Cat cat) {
		      System.out.println("主人喂食猫");
		  }
		  
		  public void feed(Dog dog) {
		      System.out.println("主人喂食狗");
		  }
		  }
		  
		  package pattern.Visitor;
		  
		  public class SomeOne implements Person {
		  public void feed(Cat cat) {
		      System.out.println("其他人喂食猫");
		  }
		  
		  public void feed(Dog dog) {
		      System.out.println("其他人喂食狗");
		  }
		  }
		  
		  package pattern.Visitor;
		  
		  import java.util.ArrayList;
		  import java.util.List;
		  
		  public class Home {
		  private List<Animal> nodeList = new ArrayList<Animal>();
		  
		  public void action(Person person) {
		      for (Animal node : nodeList) {
		          node.accept(person);
		      }
		  }
		  
		  //添加操作
		  public void add(Animal animal) {
		      nodeList.add(animal);
		  }
		  }
		  ```
- **优点：**
	- 扩展性好在不修改对象结构中的元素的情况下，为对象结构中的元素添加新的功能。
	- 复用性好通过访问者来定义整个对象结构通用的功能，从而提高复用程度。
	- 分离无关行为通过访问者来分离无关的行为，把相关的行为封装在一起，构成一个访问者，这样每一个访问者的功能都比较单一。
- **缺点：**
	- 对象结构变化很困难在访问者模式中，每增加一个新的元素类，都要在每一个具体访问者类中增加相应的具体操作，这违背了“开闭原则”。
	- 违反了依赖倒置原则访问者模式依赖了具体类，而没有依赖抽象类。
- **使用场景**
	- 对象结构相对稳定，但其操作算法经常变化的程序。
	- 对象结构中的对象需要提供多种不同且不相关的操作，而且要避免让这些操作的变化影响对象的结构。
- 访问者模式用到了一种双分派的技术。
- **分派**
	- 变量被声明时的类型叫做变量的静态类型，有些人又把静态类型叫做明显类型；而变量所引用的对象的真实类型又叫做变量的实际类型。比如 Map map = new HashMap() ，map变量的静态类型是 Map ，实际类型是 HashMap 。根据对象的类型而对方法进行的选择，就是分派(Dispatch)，分派(Dispatch)又分为两种，即静态分派和动态分派。
	- **静态分派(Static Dispatch)** 发生在编译时期，分派根据静态类型信息发生。静态分派对于我们来说并不陌生，方法重载就是静态分派。
	- **动态分派(Dynamic Dispatch)** 发生在运行时期，动态分派动态地置换掉某个方法。Java通过方法的重写支持动态分派。
- **动态分派**
	- 通过方法的重写支持动态分派。
	  
	  ```
	  public class Animal {
	   public void execute() {
	       System.out.println("Animal");
	   }
	  }
	  
	  public class Dog extends Animal {
	   @Override
	   public void execute() {
	       System.out.println("dog");
	   }
	  }
	  
	  public class Cat extends Animal {
	    @Override
	   public void execute() {
	       System.out.println("cat");
	   }
	  }
	  
	  public class Client {
	  	public static void main(String[] args) {
	       Animal a = new Dog();
	       a.execute();
	       
	       Animal a1 = new Cat();
	       a1.execute();
	   }
	  }
	  ```
	- Java编译器在编译时期并不总是知道哪些代码会被执行，因为编译器仅仅知道对象的静态类型，而不知道对象的真实类型；而方法的调用则是根据对象的真实类型，而不是静态类型。
- **静态分派**
	- 通过方法重载来进行静态分派
	  
	  ```
	  public class Animal {
	  }
	  
	  public class Dog extends Animal {
	  }
	  
	  public class Cat extends Animal {
	  }
	  
	  public class Execute {
	   public void execute(Animal a) {
	       System.out.println("Animal");
	   }
	  
	   public void execute(Dog d) {
	       System.out.println("dog");
	   }
	  
	   public void execute(Cat c) {
	       System.out.println("cat");
	   }
	  }
	  
	  public class Client {
	   public static void main(String[] args) {
	       Animal a = new Animal();
	       Animal a1 = new Dog();
	       Animal a2 = new Cat();
	  
	       Execute exe = new Execute();
	       exe.execute(a);
	       exe.execute(a1);
	       exe.execute(a2);
	   }
	  }
	  ```
- 双分派
	- 所谓双分派技术就是在选择一个方法的时候，不仅仅要根据消息接收者（receiver）的运行时区别，还要根据参数的运行时区别。
	  
	  ```
	  public class Animal {
	   public void accept(Execute exe) {
	       exe.execute(this);
	   }
	  }
	  
	  public class Dog extends Animal {
	   public void accept(Execute exe) {
	       exe.execute(this);
	   }
	  }
	  
	  public class Cat extends Animal {
	   public void accept(Execute exe) {
	       exe.execute(this);
	   }
	  }
	  
	  public class Execute {
	   public void execute(Animal a) {
	       System.out.println("animal");
	   }
	  
	   public void execute(Dog d) {
	       System.out.println("dog");
	   }
	  
	   public void execute(Cat c) {
	       System.out.println("cat");
	   }
	  }
	  
	  public class Client {
	   public static void main(String[] args) {
	       Animal a = new Animal();
	       Animal d = new Dog();
	       Animal c = new Cat();
	  
	       Execute exe = new Execute();
	       a.accept(exe);
	       d.accept(exe);
	       c.accept(exe);
	   }
	  }
	  ```
	- 在上面代码中，客户端将Execute对象做为参数传递给Animal类型的变量调用的方法，这里完成第一次分派，这里是方法重写，所以是动态分派，也就是执行实际类型中的方法，同时也将自己this作为参数传递进去，这里就完成了第二次分派，这里的Execute类中有多个重载的方法，而传递进行的是this，就是具体的实际类型的对象。
## 3.11.  备忘录模式
- 又叫快照模式，在不破坏封装性的前提下，捕获一个对象的内部状态，并在该对象之外保存这个状态，以便以后当需要时能将该对象恢复到原先保存的状态。
- 备忘录模式的主要角色如下：
	- 发起人（Originator）角色：记录当前时刻的内部状态信息，提供创建备忘录和恢复备忘录数据的功能，实现其他业务功能，它可以访问备忘录里的所有信息。
	- 备忘录（Memento）角色：负责存储发起人的内部状态，在需要的时候提供这些内部状态给发起人。
	- 管理者（Caretaker）角色：对备忘录进行管理，提供保存与获取备忘录的功能，但其不能对备忘录的内容进行访问与修改。
- 备忘录有两个等效的接口：
	- **窄接口**：管理者(Caretaker)对象（和其他发起人对象之外的任何对象）看到的是备忘录的窄接口(narror Interface)，这个窄接口只允许他把备忘录对象传给其他的对象。
	- **宽接口**：与管理者看到的窄接口相反，发起人对象可以看到一个宽接口(wide Interface)，这个宽接口允许它读取所有的数据，以便根据这些数据恢复这个发起人对象的内部状态。
### 3.11.1.  白箱备忘录
- 【例】游戏挑战BOSS
	- 游戏中的某个场景，一游戏角色有生命力、攻击力、防御力等数据，在打Boss前和后一定会不一样的，我们允许玩家如果感觉与Boss决斗的效果不理想可以让游戏恢复到决斗之前的状态。
	  
	  ![](../../assets/software-design-patterns/026_1631320443651-5420d239-1aa5-4fc3-9f68-7243627bb0d9.png)
	  
	  ```
	  package pattern.Memo;
	  
	  public class GameRole {
	   private int vit; //生命力
	   private int atk; //攻击力
	   private int def; //防御力
	  
	   //初始化状态
	   public void initState() {
	       this.vit = 100;
	       this.atk = 100;
	       this.def = 100;
	   }
	  
	   //战斗
	   public void fight() {
	       this.vit = 0;
	       this.atk = 0;
	       this.def = 0;
	   }
	  
	   //保存角色状态
	   public RoleStateMemento saveState() {
	       return new RoleStateMemento(vit, atk, def);
	   }
	  
	   //回复角色状态
	   public void recoverState(RoleStateMemento roleStateMemento) {
	       this.vit = roleStateMemento.getVit();
	       this.atk = roleStateMemento.getAtk();
	       this.def = roleStateMemento.getDef();
	   }
	  
	   public void stateDisplay() {
	       System.out.println("角色生命力：" + vit);
	       System.out.println("角色攻击力：" + atk);
	       System.out.println("角色防御力：" + def);
	   }
	  
	   public int getVit() {
	       return vit;
	   }
	  
	   public void setVit(int vit) {
	       this.vit = vit;
	   }
	  
	   public int getAtk() {
	       return atk;
	   }
	  
	   public void setAtk(int atk) {
	       this.atk = atk;
	   }
	  
	   public int getDef() {
	       return def;
	   }
	  
	   public void setDef(int def) {
	       this.def = def;
	   }
	  }
	  
	  package pattern.Memo;
	  
	  public class RoleStateCaretaker {
	   private RoleStateMemento roleStateMemento;
	  
	   public RoleStateMemento getRoleStateMemento() {
	       return roleStateMemento;
	   }
	  
	   public void setRoleStateMemento(RoleStateMemento roleStateMemento) {
	       this.roleStateMemento = roleStateMemento;
	   }
	  }
	  
	  package pattern.Memo;
	  
	  public class RoleStateMemento {
	   private int vit;
	   private int atk;
	   private int def;
	  
	   public RoleStateMemento(int vit, int atk, int def) {
	       this.vit = vit;
	       this.atk = atk;
	       this.def = def;
	   }
	  
	   public int getVit() {
	       return vit;
	   }
	  
	   public void setVit(int vit) {
	       this.vit = vit;
	   }
	  
	   public int getAtk() {
	       return atk;
	   }
	  
	   public void setAtk(int atk) {
	       this.atk = atk;
	   }
	  
	   public int getDef() {
	       return def;
	   }
	  
	   public void setDef(int def) {
	       this.def = def;
	   }
	  }
	  ```
### 3.11.2.  黑箱备忘录
- 【例】游戏挑战BOSS
	- 游戏中的某个场景，一游戏角色有生命力、攻击力、防御力等数据，在打Boss前和后一定会不一样的，我们允许玩家如果感觉与Boss决斗的效果不理想可以让游戏恢复到决斗之前的状态。
	- ![](../../assets/software-design-patterns/027_1631410229808-eb0e7bae-5014-4f3a-861e-f857052c0cfb.png)
	- 备忘录角色对发起人对象提供一个宽接口，而为其他对象提供一个窄接口。在Java语言中，实现双重接口的办法就是将**备忘录类**设计成**发起人类**的内部成员类。
	- 将 RoleStateMemento 设为 GameRole 的内部类，从而将 RoleStateMemento 对象封装在 GameRole 里面；在外面提供一个标识接口 Memento 给 RoleStateCaretaker 及其他对象使用。这样 GameRole 类看到的是 RoleStateMemento 所有的接口，而RoleStateCaretaker 及其他对象看到的仅仅是标识接口 Memento 所暴露出来的接口，从而维护了封装型。
	- 代码实现：
	  
	  ```
	  public interface Memento {
	  }
	  
	  //游戏角色类
	  public class GameRole {
	   private int vit; //生命力
	   private int atk; //攻击力
	   private int def; //防御力
	  
	   //初始化状态
	   public void initState() {
	       this.vit = 100;
	       this.atk = 100;
	       this.def = 100;
	   }
	  
	   //战斗
	   public void fight() {
	       this.vit = 0;
	       this.atk = 0;
	       this.def = 0;
	   }
	  
	   //保存角色状态
	   public Memento saveState() {
	       return new RoleStateMemento(vit, atk, def);
	   }
	  
	   //回复角色状态
	   public void recoverState(Memento memento) {
	       RoleStateMemento roleStateMemento = (RoleStateMemento) memento;
	       this.vit = roleStateMemento.getVit();
	       this.atk = roleStateMemento.getAtk();
	       this.def = roleStateMemento.getDef();
	   }
	  
	   public void stateDisplay() {
	       System.out.println("角色生命力：" + vit);
	       System.out.println("角色攻击力：" + atk);
	       System.out.println("角色防御力：" + def);
	  
	   }
	  
	   public int getVit() {
	       return vit;
	   }
	  
	   public void setVit(int vit) {
	       this.vit = vit;
	   }
	  
	   public int getAtk() {
	       return atk;
	   }
	  
	   public void setAtk(int atk) {
	       this.atk = atk;
	   }
	  
	   public int getDef() {
	       return def;
	   }
	  
	   public void setDef(int def) {
	       this.def = def;
	   }
	  
	   private class RoleStateMemento implements Memento {
	       private int vit;
	       private int atk;
	       private int def;
	  
	       public RoleStateMemento(int vit, int atk, int def) {
	           this.vit = vit;
	           this.atk = atk;
	           this.def = def;
	       }
	  
	       public int getVit() {
	           return vit;
	       }
	  
	       public void setVit(int vit) {
	           this.vit = vit;
	       }
	  
	       public int getAtk() {
	           return atk;
	       }
	  
	       public void setAtk(int atk) {
	           this.atk = atk;
	       }
	  
	       public int getDef() {
	           return def;
	       }
	  
	       public void setDef(int def) {
	           this.def = def;
	       }
	   }
	  }
	  
	  //角色状态管理者类
	  public class RoleStateCaretaker {
	   private Memento memento;
	  
	   public Memento getMemento() {
	       return memento;
	   }
	  
	   public void setMemento(Memento memento) {
	       this.memento = memento;
	   }
	  }
	  ```
### 3.11.3.  备忘录模式小结
- **优点：**
	- 提供了一种可以恢复状态的机制。当用户需要时能够比较方便地将数据恢复到某个历史的状态。
	- 实现了内部状态的封装。除了创建它的发起人之外，其他对象都不能够访问这些状态信息。
	- 简化了发起人类。发起人不需要管理和保存其内部状态的各个备份，所有状态信息都保存在备忘录中，并由管理者进行管理，这符合单一职责原则。
- **缺点：**
	- 资源消耗大。如果要保存的内部状态信息过多或者特别频繁，将会占用比较大的内存资源。
- **使用场景**
	- 需要保存与恢复数据的场景，如玩游戏时的中间结果的存档功能。
	- 需要提供一个可回滚操作的场景，如 Word、记事本、Photoshop，idea等软件在编辑时按 Ctrl+Z 组合键，还有数据库中事务操作。
## 3.12.  解释器模式
- 给定一个语言，定义它的文法表示，并定义一个解释器，这个解释器使用该标识来解释语言中的句子。
- 在解释器模式中，我们需要将待解决的问题，提取出规则，抽象为一种“语言”。比如加减法运算，规则为：由数值和+-符号组成的合法序列，“1+3-2” 就是这种语言的句子。解释器就是要解析出来语句的含义。
- 解释器模式包含以下主要角色。
	- 抽象表达式（Abstract Expression）角色：定义解释器的接口，约定解释器的解释操作，主要包含解释方法 interpret()。
	- 终结符表达式（Terminal Expression）角色：是抽象表达式的子类，用来实现文法中与终结符相关的操作，文法中的每一个终结符都有一个具体终结表达式与之相对应。
	- 非终结符表达式（Nonterminal Expression）角色：也是抽象表达式的子类，用来实现文法中与非终结符相关的操作，文法中的每条规则都对应于一个非终结符表达式。
	- 环境（Context）角色：通常包含各个解释器需要的数据或是公共的功能，一般用来传递被所有解释器共享的数据，后面的解释器可以从这里获取这些值。
	- 客户端（Client）：主要任务是将需要分析的句子或表达式转换成使用解释器对象描述的抽象语法树，然后调用解释器的解释方法，当然也可以通过环境角色间接访问解释器的解释方法。
- 【例】设计实现加减法的软件
  
  ![](../../assets/software-design-patterns/028_1631490368352-5c64cec4-4ff7-4a9d-88d6-bd102a0df94d.png)
  
  ```
  //抽象角色AbstractExpression
  public abstract class AbstractExpression {
    public abstract int interpret(Context context);
  }
  
  //终结符表达式角色
  public class Value extends AbstractExpression {
    private int value;
  
    public Value(int value) {
        this.value = value;
    }
  
    @Override
    public int interpret(Context context) {
        return value;
    }
  
    @Override
    public String toString() {
        return new Integer(value).toString();
    }
  }
  
  //非终结符表达式角色  加法表达式
  public class Plus extends AbstractExpression {
    private AbstractExpression left;
    private AbstractExpression right;
  
    public Plus(AbstractExpression left, AbstractExpression right) {
        this.left = left;
        this.right = right;
    }
  
    @Override
    public int interpret(Context context) {
        return left.interpret(context) + right.interpret(context);
    }
  
    @Override
    public String toString() {
        return "(" + left.toString() + " + " + right.toString() + ")";
    }
  }
  
  ///非终结符表达式角色 减法表达式
  public class Minus extends AbstractExpression {
    private AbstractExpression left;
    private AbstractExpression right;
  
    public Minus(AbstractExpression left, AbstractExpression right) {
        this.left = left;
        this.right = right;
    }
  
    @Override
    public int interpret(Context context) {
        return left.interpret(context) - right.interpret(context);
    }
  
    @Override
    public String toString() {
        return "(" + left.toString() + " - " + right.toString() + ")";
    }
  }
  
  //终结符表达式角色 变量表达式
  public class Variable extends AbstractExpression {
    private String name;
  
    public Variable(String name) {
        this.name = name;
    }
  
    @Override
    public int interpret(Context ctx) {
        return ctx.getValue(this);
    }
  
    @Override
    public String toString() {
        return name;
    }
  }
  
  //环境类
  public class Context {
    private Map<Variable, Integer> map = new HashMap<Variable, Integer>();
  
    public void assign(Variable var, Integer value) {
        map.put(var, value);
    }
  
    public int getValue(Variable var) {
        Integer value = map.get(var);
        return value;
    }
  }
  
  //测试类
  public class Client {
    public static void main(String[] args) {
        Context context = new Context();
  
        Variable a = new Variable("a");
        Variable b = new Variable("b");
        Variable c = new Variable("c");
        Variable d = new Variable("d");
        Variable e = new Variable("e");
        //Value v = new Value(1);
  
        context.assign(a, 1);
        context.assign(b, 2);
        context.assign(c, 3);
        context.assign(d, 4);
        context.assign(e, 5);
  
        AbstractExpression expression = new Minus(new Plus(new Plus(new Plus(a, b), c), d), e);
  
        System.out.println(expression + "= " + expression.interpret(context));
    }
  }
  ```
- **优点：**
	- 易于改变和扩展文法。由于在解释器模式中使用类来表示语言的文法规则，因此可以通过继承等机制来改变或扩展文法。每一条文法规则都可以表示为一个类，因此可以方便地实现一个简单的语言。
	- 实现文法较为容易。在抽象语法树中每一个表达式节点类的实现方式都是相似的，这些类的代码编写都不会特别复杂。
	- 增加新的解释表达式较为方便。如果用户需要增加新的解释表达式只需要对应增加一个新的终结符表达式或非终结符表达式类，原有表达式类代码无须修改，符合 "开闭原则"。
- **缺点：**
	- 对于复杂文法难以维护。在解释器模式中，每一条规则至少需要定义一个类，因此如果一个语言包含太多文法规则，类的个数将会急剧增加，导致系统难以管理和维护。
	- 执行效率较低。由于在解释器模式中使用了大量的循环和递归调用，因此在解释较为复杂的句子时其速度很慢，而且代码的调试过程也比较麻烦。
- **使用场景**
	- 当语言的文法较为简单，且执行效率不是关键问题时。
	- 当问题重复出现，且可以用一种简单的语言来进行表达时。
	- 当一个语言需要解释执行，并且语言中的句子可以表示为一个抽象语法树的时候。
