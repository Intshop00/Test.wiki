public class Test {
	public static void main(String[] args) {
		
	
		String st = "mb mb tr ty ef mb";
	
		String a[] = st.split(" ");
		Arrays.sort(a);
		
		for(int i=0; i<a.length; i++) {
			
			int count = 1;
			
			for(int j=i+1 ; j<a.length; j++) {
				
				if(a[i].equals(a[j])) {
					
					count++;
					i++;
					
				}
				
			}
			System.out.println(a[i] + " " + count);
		}
		
	}
		
}