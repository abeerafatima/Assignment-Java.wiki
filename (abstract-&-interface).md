## Abstract class in Java

A class that is declared as abstract is known as abstract class. It needs to be extended and its method implemented. It cannot be instantiated.


**code1:**

abstract class cake{

abstract void make();

}

class Rectanglecake extends cake{

void make()
{
System.out.println(" rectangle shape cake is ready");
}
}

class Roundcake extends cake{

void make()
{
System.out.println("round shape cake is ready");
}
}


class TestAbstraction1{

public static void main(String args[]){

cake c=new Roundcake();

cake m=new Rectanglecake();

c.make();

m.make();

}
}


**code 2:**

abstract class Bank{
    
abstract int getRateOfInterest();
    
}    
    
class SBI extends Bank{
    
int getRateOfInterest()

{return 7;}
    
}    
class PNB extends Bank{
    
int getRateOfInterest()

{return 7;}
    
}    
    
class TestBank{ 
   
public static void main(String args[])
{    
Bank b=new SBI();
    
int interest=b.getRateOfInterest();
    
System.out.println("Rate of Interest is: "+interest+" %");
    
}
}    

## interface:

interface printable{

void print();

}

class A6 implements printable{

public void print()

{
int h=2;

 int w=5;

 int area=h*w;

System.out.println(" table area " +area);

}

public static void main(String args[]){

A6 obj = new A6();

obj.print();

 }
}
