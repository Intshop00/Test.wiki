public class BrojanjePonovljenih {

	public static void main(String[] args) {
		
		
		     int a[]={1,3,2,4,1,2,4,6,7,5};
		     int n = a.length;
		  	 
		     sortiraj(a);
		   
		     
		     for(int i = 0 ; i<n ; i++) {
		    	 int count = 1;
		    
		    	 for(int j = i +1 ; j<n ; j++) {
		    		 
		    		 if(a[j]==a[i]) {
		    			 
		    			 count++;
		    			 i++;
		    		 }
		    		 
		    	 }
		    	 
		    	 System.out.print(a[i]+"("+ count + ")");
		    	 
		     }

	}
	public static void sortiraj(int[] b ) {
		
		int a[]=b;
		int x = 0;
		
		 for(int i = 0 ; i<b.length ; i++) {
			 for(int j = 1 ; j<b.length-1 ; j++) {
				 
				 if(a[j-1]>a[j]) {
						x = a[j-1];
						a[j-1]=a[j];
						a[j]=x;
						
				 }
				 
			 }
			 
			 
		 }
		
	}
	}
	