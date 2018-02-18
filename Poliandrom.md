public class Poliandrom {

	public static void main(String[] args) {
		
		  int r;
		  int sum=0; 
		  int n=121;
		  int temp=n;    
		
		  while(n>0){    
		   r=n%10;  
		   sum=(sum*10)+r;    
		   n=n/10;    
		  }    
		  if(temp==sum)    
		   System.out.println("Y ");    
		  else    
		   System.out.println("N");    
		}  
		}  