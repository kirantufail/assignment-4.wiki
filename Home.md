what is abstract class in java?
**abstract class**
          A class that is declared as abstract is known as abstract class .
            it needs to be extended and methods implemented.it cannot be instantiated.
syntax:
       Abstract class name{}
 
**abstract method**
        A method that  is declared as abstract and does not have implementations is known as 
        abstract method.the examples of abstract class are given below:
Example: 
          Abstract class shape{

          Abstract void draw();

          }

   class rectangle extends shape{

          void draw(){

           System.out.println("drawing rectangle");

        }
   class circle extends shape{

         void draw(){

           System.out.println("drawing rectangle");

           }

class Test abstraction{

          public static void main (string args[])

            {
           shape s=new circle();

           s.draw();

             }
       }

Q:what is interface in java?
 **java interface**
      in java multiple problems solved with the help of a powerful construct is called interface.
interface can be used to define a generic templates and than one or more abstract classes to define 
implementations of the interface. If a class that implements an interface does not define all the methods of the interface, then it must be declared abstract and the method definitions must be provided by the subclass that extends the abstract class.Examples of java interface are given below.
Example:

     interface shape
{

    public double area();

    public double volume();
}

public class point implement shape{

       static int a,b;

 public point()

  {
     a=0;

     b=0;
   }

public double area()

   {

   return 0;

   }

public double volume ()

{

 return 0;

}

Public static void print()

{

   System.out.println("point:"+a+","+b);

}

Public static void main(string args[])

 {

  point p=new point();

p.print();

 }

}
   
            
         