public class BubbleSort {

	public static void main(String[] args) {

			int a[] = {5,1,3,6,7,7,4,5,5,8,4,6,6};
			int n = a.length;
			int x = 0;
			
			for (int i = 0 ; i<n ;i++) {
		
				for (int j = 1 ; j<n-1 ;j++) {
					
					if(a[j-1]>a[j] ) {
						
						x = a[j-1];
						a[j-1]=a[j];
						a[j]=x;
						
					}	
											
				}		
				
				System.out.print(a[i]+" ");	
							
				
			}
			
		
		
	}
}
