package array;

public class StackImplement {

	private static final int length = 5;

	static int [] arr = new int[length];

	static int top= -1;

	public static void push (int pushElement)
	{
		if (top < length-1)
			
		{
			top ++;
			arr[top] = pushElement;
			System.out.println("elemet" + pushElement + "is pushed to stack");
			printElement();
			
		}
		else 
		{
			System.out.println("Stack overflowed");
			
		}
	
	}
	
	public static void pop()
	{
		if (top>0){
			top--;
			System.out.println("pop operation done");
			
		}
		else 
		{
			System.out.println("Stack underflow");
			
		}
			}
	public static void printElement()
	{
		if(top>=0)
		{
			System.out.println("Elements in Stack");
			for(int i=0; i<=top ; i++)
			{
				System.out.print(arr[i]);
				
			}
		}
	}
	public static void  main (String [] args)
	{
		StackImplement obj = new StackImplement();
		StackImplement.pop();
		StackImplement.push(5);
		Println();
		StackImplement.push(45);
		Println();
		StackImplement.push(56);
		Println();
		StackImplement.push(47);
		Println();
		StackImplement.push(98);
		Println();
		StackImplement.pop();
       StackImplement.pop();
       StackImplement.pop();
       StackImplement.pop();
		
		
	}

	private static void Println() {
		
		
	}

}
