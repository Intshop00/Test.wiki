public class SumFirst1000PrimeNumbers {

	public static void main(String[] args) {
		

		int number = 2;
	    int count = 0;
	    long sum = 0;
	    while(count < 1000){
	        if(prime(number)){
	            sum += number;
	            count++;
	        }
	        number++;
	    }
	  
		System.out.println("Suma je "+sum);
	}
	public static  boolean prime(int a) {
		
	    for(int i=2; i<=a/2; i++){
            if(a % i == 0){
                return false;
            }
        }
        return true;
    }
		
	
}
