# package abstract;
public abstract class A {
public void disply()

{

    System.out.println("this is abstract class");

}
 abstract void color ();
void changeColor()
{
    System.out.println("color is changed");
}
}

package abstract;

public class B extends A

{

public void color()

{

 System.out.println("color is chhanged");
}

}

package abstract;

public class Abstract {

public static void main(String[] args) 

{

   A obj = new B();

   obj.color();

   obj.changeColor();

}
}

# interface

public interface Structure

{

public int Sum(int a, int b);

public int Sub(int a, int b);

public int Mul(int a, int b);

}

public class calcu {

public int Sum(int a, int b)

{

int c = a+b;

System.out.println("the Answer is" +c);

return 0;
}

public int Sub(int a, int b)

{

int c = a-b;

System.out.println("the Answer is" +c);

return 0;
}

public int Mul(int a, int b)

{

int c = a*b;

System.out.println("The Answer is" +c);

return 0;
}

public static void main(String[] a)

{

calcu c = new calcu ();

c.Sum(10, 30);

c.Sub(30, 10);

c.Mul(5, 20);

}

}