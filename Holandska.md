public class Test {
	public static void main(String[] args) {
		
		
		String arr[] = {"m","t","t","o","m","o","m"};
		sortiranje(arr);
		System.out.println(Arrays.toString(arr));
	}
				
	public static void sortiranje(String[] arr) {
		int low = 0;
		int mid = 0;
		int high = arr.length-1;
		
		while(mid <= high) {
			
			if(arr[mid].equals("m")) {
				zameni(arr, low , mid);
				low++;
				mid++;
			} else if(arr[mid].equals("o")) {
			mid++;
		
			}else if(arr[mid].equals("t")) {
			
				zameni(arr, mid , high);
				high--;
			}
			
		}
		
		
	}

	
	public static void zameni(String[] arr, int a, int b ) {
		
		String temp;
		
		temp = arr[a];
		arr[a]=arr[b];
		arr[b]=temp;
	
}

}
	