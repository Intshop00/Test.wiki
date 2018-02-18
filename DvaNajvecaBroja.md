public class DvaNajvecaBroja {

	public static void main(String[] args) {
	
		int a[]= {22,4,65,34,33,50,18};
		int max1 = a[0];
		int max2 = a[0];
		for (int i = 0; i<a.length ; i++) {
			
			if(max1<a[i]) {
				max2=max1;
				max1=a[i];
			}else if(max2<a[i]) {
				max2=a[i];
			}
		}
		 System.out.println(max1);
		 System.out.println(max2);
	}

}
