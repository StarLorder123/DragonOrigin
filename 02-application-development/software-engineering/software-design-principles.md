# Software Design Principles
- **对扩展开放，对修改关闭**。在程序需要进行拓展的时候，不能去修改原有的代码，实现一个热插拔的效果。简言之，是为了使程序的扩展性好，易于维护和升级。
- 想要达到这样的效果，我们需要使用接口和抽象类。
- 因为抽象灵活性好，适应性广，只要抽象的合理，可以基本保持软件架构的稳定。而软件中易变的细节可以从抽象派生来的实现类来进行扩展，当软件需要发生变化时，只需要根据需求重新派生一个实现类来扩展就可以了。
- 以输入法为例。搜狗输入法 的皮肤是输入法背景图片、窗口颜色和声音等元素的组合。用户可以根据自己的喜爱更换自己的输入法的皮肤，也可以从网上下载新的皮肤。这些皮肤有共同的特点，可以为其定义一个抽象类（AbstractSkin），而每个具体的皮肤（DefaultSpecificSkin和HeimaSpecificSkin）是其子类。用户窗体可以根据需要选择或者增加新的主题，而不需要修改原代码，所以它是满足开闭原则的。
  
  ![](../../assets/software-design-principles/001_1628121102933-ad319589-6a93-47fb-86e9-ff6813acc546.png)
  
  ```
  package OCPrinciple;
  
  /**
  * 抽象皮肤类
  */
  public abstract class AbstractSkin {
  
    public abstract void display();
  }
  ```
  
  ```
  package OCPrinciple;
  
  /**
  * 默认皮肤类
  */
  public class AdminSkin extends AbstractSkin{
  
    public void display() {
        System.out.println("默认皮肤");
    }
  }
  ```
  
  ```
  package OCPrinciple;
  
  /**
  * 我的皮肤类
  */
  public class MineSkin extends AbstractSkin{
  
    public void display() {
        System.out.println("我的皮肤类");
    }
  }
  ```
  
  ```
  package OCPrinciple;
  
  /**
  * 输入法皮肤的调用类
  */
  public class SkinEditor {
  
    private AbstractSkin skin;
  
    public AbstractSkin getSkin() {
        return skin;
    }
  
    public void setSkin(AbstractSkin skin) {
        this.skin = skin;
    }
  
    public void display(){
        skin.display();
    }
  }
  ```
  
  ```
  package OCPrinciple;
  
  public class Client {
    public static void main(String[] args) {
        // 创建输入法对象
        SkinEditor input=new SkinEditor();
        // 创建皮肤对象
        AdminSkin adminSkin=new AdminSkin();
        // 将皮肤对象放入到输入法对象中去
        input.setSkin(adminSkin);
  
        // 显示皮肤
        input.display();
    }
  }
  ```
-
# 2.  依赖倒转原则
- 高层模块不应该依赖低层模块，两者都应该依赖其抽象；抽象不应该依赖细节，细节应该依赖抽象。简单的说就是要求对抽象进行编程，不要对实现进行编程，这样就降低了客户与实现模块间的耦合。
- 下面看一个例子来理解依赖倒转原则
- 【例】组装电脑
	- 现要组装一台电脑，需要配件cpu，硬盘，内存条。只有这些配置都有了，计算机才能正常的运行。选择cpu有很多选择，如Intel，AMD等，硬盘可以选择希捷，西数等，内存条可以选择金士顿，海盗船等。
	- 如果将这些配件直接写死，会导致不灵活。因此可以再实现上一层的接口，这样就可以灵活实现不同的配件。
	  
	  ![](../../assets/software-design-principles/002_1628304022856-8eb1c999-6f25-4e1e-bc45-d5f883fe0563.png)
	  
	  ```
	  package RIPrinciple;
	  
	  public interface CPU {
	  
	   void run();
	  }
	  ```
	  
	  ```
	  package RIPrinciple;
	  
	  /**
	  * 硬盘接口
	  */
	  public interface HardDisk {
	   void save(String data);
	  
	   String get();
	  }
	  ```
	  
	  ```
	  package RIPrinciple;
	  
	  public interface Memory {
	   void run();
	  }
	  ```
	  
	  ```
	  package RIPrinciple;
	  
	  /**
	  * 英特尔CPU
	  */
	  public class IntelCPU implements CPU {
	   public void run() {
	       System.out.println("运行的是英特尔的CPU");
	   }
	  }
	  ```
	  
	  ```
	  package RIPrinciple;
	  
	  /**
	  * 希捷硬盘
	  */
	  public class SeaGateDisk implements HardDisk {
	  
	   String data;
	  
	   public void save(String data) {
	       this.data=data;
	       System.out.println("存储的数据是"+data);
	   }
	  
	   public String get() {
	       return data;
	   }
	  }
	  ```
	  
	  ```
	  package RIPrinciple;
	  
	  public class KingstonMemory implements Memory {
	   public void run() {
	       System.out.println("运行的是金士顿的内存条");
	   }
	  }
	  ```
	  
	  ```
	  package RIPrinciple;
	  
	  public class Computer {
	   private HardDisk hardDisk;
	   private CPU CPU;
	   private Memory memory;
	  
	   public HardDisk getHardDisk() {
	       return hardDisk;
	   }
	  
	   public void setHardDisk(HardDisk hardDisk) {
	       this.hardDisk = hardDisk;
	   }
	  
	   public RIPrinciple.CPU getCPU() {
	       return CPU;
	   }
	  
	   public void setCPU(RIPrinciple.CPU CPU) {
	       this.CPU = CPU;
	   }
	  
	   public Memory getMemory() {
	       return memory;
	   }
	  
	   public void setMemory(Memory memory) {
	       this.memory = memory;
	   }
	  
	   public void run(){
	       System.out.println("运行计算机");
	       String data=hardDisk.get();
	       System.out.println("拿到的数据为："+data);
	       CPU.run();
	       memory.run();
	   }
	  }
	  ```
	  
	  ```
	  package RIPrinciple;
	  
	  public class ComputerDemo {
	   public static void main(String[] args) {
	       HardDisk hardDisk=new SeaGateDisk();
	       hardDisk.save("数据");
	  
	       Computer c=new Computer();
	       c.setCPU(new IntelCPU());
	       c.setHardDisk(hardDisk);
	       c.setMemory(new KingstonMemory());
	  
	       c.run();
	   }
	  }
	  ```
# 3.  里氏代换原则
- 里氏代换原则是面向对象设计的基本原则之一。
- 里氏代换原则：任何基类可以出现的地方，子类一定可以出现。通俗理解：子类可以扩展父类的功能，但不能改变父类原有的功能。换句话说，子类继承父类时，除添加新的方法完成新增功能外，尽量不要重写父类的方法。
- 如果通过重写父类的方法来完成新的功能，这样写起来虽然简单，但是整个继承体系的可复用性会比较差，特别是运用多态比较频繁时，程序运行出错的概率会非常大。
- 下面看一个里氏替换原则中经典的一个例子
	- 【例】正方形不是长方形。
	- 在数学领域里，正方形毫无疑问是长方形，它是一个长宽相等的长方形。所以，我们开发的一个与几何图形相关的软件系统，就可以顺理成章的让正方形继承自长方形。
	- 如果按照上面的图进行设计。假如我们把一个普通长方形作为参数传入resize方法，就会看到长方形宽度逐渐增长的效果，当宽度大于长度,代码就会停止，这种行为的结果符合我们的预期；假如我们再把一个正方形作为参数传入resize方法后，就会看到正方形的宽度和长度都在不断增长，代码会一直运行下去，直至系统产生溢出错误。所以，普通的长方形是适合这段代码的，正方形不适合。我们得出结论：在resize方法中，Rectangle类型的参数是不能被Square类型的参数所代替，如果进行了替换就得不到预期结果。因此，Square类和Rectangle类之间的继承关系违反了里氏代换原则，它们之间的继承关系不成立，正方形不是长方形。
- 因此进行重新设计：
  
  ![](../../assets/software-design-principles/003_1628207466210-5bdf46fb-27d0-4d29-870e-b669c9f131b9.png)
  
  ```
  package RSPrinciple;
  
  /**
  * 四边形接口
  */
  public interface Quadrilateral {
  
    // 获取长
    double getLength();
  
    // 获取宽
    double getWidth();
  }
  ```
  
  ```
  package RSPrinciple;
  
  /**
  * 正方形实现类
  */
  public class Square implements Quadrilateral {
    private double size;
  
    public void setSize(double size) {
        this.size = size;
    }
  
    public double getLength() {
        return size;
    }
  
    public double getWidth() {
        return size;
    }
  
    public double getSize() {
        return size;
    }
  }
  ```
  
  ```
  package RSPrinciple;
  
  /**
  * 长方形实现类
  */
  public class Rectangle implements Quadrilateral {
    private double width;
    private double length;
  
    public void setWidth(double width) {
        this.width = width;
    }
  
    public void setLength(double length) {
        this.length = length;
    }
  
    public double getLength() {
        return length;
    }
  
    public double getWidth() {
        return width;
    }
  }
  ```
  
  ```
  package RSPrinciple;
  
  public class RectangleDemo {
    public static void main(String[] args) {
        // 创建长方形
        Rectangle rectangle=new Rectangle();
        rectangle.setLength(20);
        rectangle.setWidth(16);
        // 进行边长判断操作
        resize(rectangle);
  
        printLengthAndWidth(rectangle);
  
    }
  
    public static void printLengthAndWidth(Quadrilateral quadrilateral){
        System.out.println(quadrilateral.getLength());
        System.out.println(quadrilateral.getWidth());
    }
  
    public static void resize(Rectangle rectangle){
        // 判断如果长方形的长小于宽，就进行加长操作
        while(rectangle.getLength()<=rectangle.getWidth()){
            rectangle.setLength(rectangle.getLength()+1);
        }
    }
  }
  ```
# 4.  接口隔离原则
- 客户端不应该被迫依赖于它不使用的方法；一个类对另一个类的依赖应该建立在最小的接口上。
- 下面看一个例子来理解接口隔离原则
- 【例】安全门案例
	- 我们需要创建一个黑马品牌的安全门，该安全门具有防火、防水、防盗的功能。可以将防火，防水，防盗功能提取成一个接口，形成一套规范。
	- 上面的设计我们发现了它存在的问题，黑马品牌的安全门具有防盗，防水，防火的功能。现在如果我们还需要再创建一个传智品牌的安全门，而该安全门只具有防盗、防水功能呢？很显然如果实现SafetyDoor接口就违背了接口隔离原则，那么我们如何进行修改呢？看如下类图：
	  
	  ![](../../assets/software-design-principles/004_1628383246249-0afb48fd-849a-4157-9b66-c80ab25d0e11.png)
	  
	  ```
	  package IIRule;
	  
	  public interface AntiTheft {
	   void antiTheft();
	  }
	  ```
	  
	  ```
	  package IIRule;
	  
	  public interface FireProof {
	   void fireProof();
	  }
	  ```
	  
	  ```
	  package IIRule;
	  
	  public interface WaterProof {
	   void waterProof();
	  }
	  ```
	  
	  ```
	  package IIRule;
	  
	  public class SafeDoor implements AntiTheft,FireProof,WaterProof {
	  
	   public void antiTheft() {
	       System.out.println("防盗");
	   }
	  
	   public void fireProof() {
	       System.out.println("防火");
	   }
	  
	   public void waterProof() {
	       System.out.println("防水");
	   }
	  }
	  ```
	  
	  ```
	  package IIRule;
	  
	  public class ITSafeDoor implements AntiTheft,FireProof {
	   public void antiTheft() {
	       System.out.println("防盗");
	   }
	  
	   public void fireProof() {
	       System.out.println("防火");
	   }
	  }
	  ```
# 5.  迪米特原则
- 迪米特法则又叫最少知识原则。
- 只和你的直接朋友交谈，不跟“陌生人”说话（Talk only to your immediate friends and not to strangers）。其含义是：如果两个软件实体无须直接通信，那么就不应当发生直接的相互调用，可以通过第三方转发该调用。其目的是降低类之间的耦合度，提高模块的相对独立性。
- 迪米特法则中的“朋友”是指：当前对象本身、当前对象的成员对象、当前对象所创建的对象、当前对象的方法参数等，这些对象同当前对象存在关联、聚合或组合关系，可以直接访问这些对象的方法。
- 下面看一个例子来理解迪米特法则
	- 【例】明星与经纪人的关系实例
	- 明星由于全身心投入艺术，所以许多日常事务由经纪人负责处理，如和粉丝的见面会，和媒体公司的业务洽淡等。这里的经纪人是明星的朋友，而粉丝和媒体公司是陌生人，所以适合使用迪米特法则。
	- 类图如下：
	  
	  ![](../../assets/software-design-principles/005_1628466652930-06286dc3-2139-4b33-9c88-1a8114771515.png)
	  
	  ```
	  package DemeterPrinciple;
	  
	  // 明星类
	  public class Star {
	   private String name;
	  
	   public String getName() {
	       return name;
	   }
	  
	   public void setName(String name) {
	       this.name = name;
	   }
	  }
	  ```
	  
	  ```
	  package DemeterPrinciple;
	  
	  public class Agent {
	  
	   private Star star;
	  
	   private Company company;
	  
	   private Fans fans;
	  
	   public Star getStar() {
	       return star;
	   }
	  
	   public void setStar(Star star) {
	       this.star = star;
	   }
	  
	   public Company getCompany() {
	       return company;
	   }
	  
	   public void setCompany(Company company) {
	       this.company = company;
	   }
	  
	   public Fans getFans() {
	       return fans;
	   }
	  
	   public void setFans(Fans fans) {
	       this.fans = fans;
	   }
	  
	   // 粉丝见面会
	   public void meeting(){
	       System.out.println(star.getName()+"和粉丝"+fans.getName()+"见面");
	   }
	  
	   // 和公司洽谈业务
	   public void business(){
	       System.out.println(star.getName()+"和公司"+company.getName()+"洽谈业务");
	   }
	  }
	  ```
	  
	  ```
	  package DemeterPrinciple;
	  
	  // 粉丝类
	  public class Fans {
	  
	   private String name;
	  
	   public String getName() {
	       return name;
	   }
	  
	   public void setName(String name) {
	       this.name = name;
	   }
	  }
	  ```
	  
	  ```
	  package DemeterPrinciple;
	  
	  // 公司类
	  public class Company {
	   private String name;
	  
	   public String getName() {
	       return name;
	   }
	  
	   public void setName(String name) {
	       this.name = name;
	   }
	  }
	  ```
	  
	  ```
	  package DemeterPrinciple;
	  
	  public class AgentDemo {
	   public static void main(String[] args) {
	       // 创建经纪人对象
	       Agent agent=new Agent();
	  
	       Star star=new Star();
	       star.setName("梁静茹");
	  
	       Company company=new Company();
	       company.setName("经济公司");
	  
	       Fans fans=new Fans();
	       fans.setName("阿伟");
	  
	       agent.setCompany(company);
	       agent.setFans(fans);
	       agent.setStar(star);
	  
	       agent.meeting();
	       agent.business();
	   }
	  }
	  ```
# 6.  合成复用原则
- 合成复用原则是指：尽量先使用组合或者聚合等关联关系来实现，其次才考虑使用继承关系来实现。
- 通常类的复用分为继承复用和合成复用两种。继承复用虽然有简单和易实现的优点，但它也存在以下缺点：
	- 继承复用破坏了类的封装性。因为继承会将父类的实现细节暴露给子类，父类对子类是透明的，所以这种复用又称为“白箱”复用。
	- 子类与父类的耦合度高。父类的实现的任何改变都会导致子类的实现发生变化，这不利于类的扩展与维护。
	- 它限制了复用的灵活性。从父类继承而来的实现是静态的，在编译时已经定义，所以在运行时不可能发生变化。
- 采用组合或聚合复用时，可以将已有对象纳入新对象中，使之成为新对象的一部分，新对象可以调用已有对象的功能，它有以下优点：
	- 它维持了类的封装性。因为成分对象的内部细节是新对象看不见的，所以这种复用又称为“黑箱”复用。
	- 对象间的耦合度低。可以在类的成员位置声明抽象。
	- 复用的灵活性高。这种复用可以在运行时动态进行，新对象可以动态地引用与成分对象类型相同的对象。
- 下面看一个例子来理解合成复用原则
	- 【例】汽车分类管理程序
	- 汽车按“动力源”划分可分为汽油汽车、电动汽车等；按“颜色”划分可分为白色汽车、黑色汽车和红色汽车等。如果同时考虑这两种分类，其组合就很多。类图如下：
	  
	  ![](../../assets/software-design-principles/006_1628552719758-d17e6043-17a9-4224-8fdf-a5c852e7768a.png)
	- 从上面类图我们可以看到使用继承复用产生了很多子类，如果现在又有新的动力源或者新的颜色的话，就需要再定义新的类。我们试着将继承复用改为聚合复用看一下。
	  
	  ![](../../assets/software-design-principles/007_1628552746196-c2d71be9-f293-49ef-b94a-0c82d61ba260.png)
	  
	  ```
	  package CRPrinciple;
	  
	  public interface Color {
	   String getColor();
	  }
	  ```
	  
	  ```
	  package CRPrinciple;
	  
	  public class Red implements Color {
	  
	   private String color;
	  
	   public String getColor() {
	       return color;
	   }
	  
	   public Red() {
	       this.color = "红色";
	   }
	  }
	  ```
	  
	  ```
	  package CRPrinciple;
	  
	  public class White implements Color {
	   private String color;
	  
	   public String getColor() {
	       return color;
	   }
	  
	   public White() {
	       this.color="白色";
	   }
	  }
	  ```
	  
	  ```
	  package CRPrinciple;
	  
	  public class Car {
	  
	   private Color color;
	  
	   public void setColor(Color color) {
	       this.color = color;
	   }
	  
	   public Color getColor() {
	       return color;
	   }
	  
	   public void move(){
	       System.out.println("一辆"+color.getColor()+"车在运作");
	   }
	  }
	  ```
	  
	  ```
	  package CRPrinciple;
	  
	  public class PetrolCar extends Car {
	  
	   public void move(){
	       System.out.println("一辆"+super.getColor().getColor()+"能源动力车在运作");
	   }
	  }
	  ```
	  
	  ```
	  package CRPrinciple;
	  
	  public class ElectricCar extends Car {
	  
	   public void move(){
	       System.out.println("一辆"+super.getColor().getColor()+"电力能源车在运作");
	   }
	  
	  }
	  ```
	-
