## stack code:


package practice;

import java.util.EmptyStackException;


import java.util.Stack;


public class practice {

   static void showpush(Stack s, int a)
     {

      st.push(new Integer(a));

      System.out.println("push(" + a + ")");

      System.out.println("stack: " + s);

   }

   static void showpop(Stack s)
    
 {
      System.out.print("pop -> "); 

      Integer a = (Integer) s.pop();

      System.out.println(a);

      System.out.println("stack: " + s);

   }

   public static void main(String args[]) {

      Stack s = new Stack();

      System.out.println("stack: " + s);

      showpush(s, 15);

      showpush(s, 25);

      showpush(s, 100);

      showpop(s);

      showpop(s);

      showpop(s);

      try {

         showpop(s);

      } 
       catch (EmptyStackException e) 

       {

         System.out.println("empty stack");
      }

   }
}
		
	
		
## Queue Code:


public class queue {

int []que=new int[10];

    int front;

    int rear;
 
  public queue(){

     this.front = -1;

     this.rear =  -1;

      }
  
 void enque(int num){

     if(front == -1)

         front = 0;

         if (rear == (10 - 1))

         System.out.println("queue is full so enque not possible");

     else

         this.que[++rear]=num;

 }

  public int deque(){

    int num = 0;

    if(front == -1)

{

    System.out.print("queue Empty");


}

else

{

    num=que[front++];

    System.out.println("dequeue num is:="+num+"\n");

}

  return num;

}

 void disply(){

       if(this.front == -1 )

         System.out.println("queue is empty");

     else

         for( int i = front ; i < rear ; i++ )

             System.out.print(que[i]+" ");

         }

    public static void main(String[] args) {

         queue obj=new queue();

            obj.enque(4);

            obj.enque(6);

            obj.enque(4);

            obj.enque(4);

            obj.enque(6);

            obj.enque(5);

            obj.enque(8);

            obj.enque(9);

            System.out.println("queue element befor dequeue");

            obj.disply();

            obj.deque();

            obj.deque();

            obj.deque();

            obj.deque();

            System.out.println("stack element after dequeue");

            obj.disply();

    }
       
  
}







   

