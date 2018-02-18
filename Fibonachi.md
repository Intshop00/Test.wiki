
public class Fibonachi {

	public static void main(String[] args) {

		int a = 10;
		int b=0;
		int c=1;
		int sum=0;
		for (int i =1 ; i<=a ; i++) {
			
			System.out.print(b +" " );
			sum = b+c;
			b=c;
			c=sum;
			
		}

	}

}