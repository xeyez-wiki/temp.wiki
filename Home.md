	public static int pairs(int num_k, String elements) {
		// 문제의 의미는 "입력받은 N개의 숫자들의 각각의 차가 K인 개수를 구한다."와 같다.
		// 1. 검색 속도를 높이기 위해 이진 트리에 비교할 요소들을 추가한다.
		// 2. 이진 트리에 추가한 요소들의 차가 나올 수 있게 하는 값이 이진 트리에 있는 지 선형 검색한다.
		
		StringTokenizer stok = new StringTokenizer(elements, " ");
		
		// 검색속도를 높이기 위해 이진트리 이용. (시간복잡도 log n)
		TreeSet<Integer> ts = new TreeSet<>();
		while(stok.hasMoreTokens()) {
			ts.add(Integer.parseInt(stok.nextToken()));
		}

		// (반복문 시간복잡도 n) * (Tree 검색 시간복잡도 log n)
		int count = 0;
		for(int i : ts) {
			// N개의 요소들을 i, 차(num_k)가 나오게 하는 수를 x라고 할 때
			// i - x = num_k이므로, x = i - num_k. 해당 수가 있는 지 이진 검색하면 된다.
			if(ts.contains(i - num_k))
				count++;
		}
		
		return count;
	}
	

	
	public static String centerOfGravity(int size, String elements) {
		// 1. 절반합을 구한다.
		// 2. 절반합이 될 때까지 좌우 합을 각각 구한다. 이 때 좌우 index를 이동시킨다.
		// 3. 좌우 합이 같고, 좌우 이동한 index 값이 같으면 중앙값이 있다.
		
		
		// elements의 각 값 저장
		int[] arr = new int[size];
		
		StringTokenizer stok = new StringTokenizer(elements, " ");
		int i = 0;
		while(stok.hasMoreTokens()) {
			arr[i] = Integer.parseInt(stok.nextToken());
			i++;
		}
		

		//절반 합 구하기
		int sum = 0;
		for(int j=0 ; j<arr.length ; j++) {
			sum += arr[j];
		} 
		
		int halfSum = sum / 2;
		
		
		// 왼쪽과 오른쪽 index
		int left = 0;
		int right = size - 1;
		
		// 왼쪽합과 오른쪽합
		int leftSum = 0;
		int rightSum = 0;

		//왼쪽부터 절반합만큼 더한다.
		while(leftSum < halfSum) {
			leftSum += arr[left];
			
			left++;
		}
		left -= 1; // 중앙값을 찾기 위한 보정

		//오른쪽부터 절반합만큼 더한다.
		while(rightSum < halfSum) {
			rightSum += arr[right];
			
			right--;
		}
		right += 1; // 중앙값을 찾기 위한 보정
		
		
		//왼쪽과 오른쪽 합이 같고, 왼쪽과 오른쪽의 이동한 index가 같은가? 
		return (leftSum == rightSum) && (left == right) ? "YES" : "NO";
	}
	
	
	
	public static void nineAndZero(String elements) {
		// 1. 정수 N의 배수를 지속적으로 구한다.
		// 2. 문자열로 변환 후 0과 9로만 구성되어 있는 지 선형 검색.
		// 3. 최초 발견이 X와의 최소공배수.
		
		StringTokenizer stok = new StringTokenizer(elements, " ");
		
		//배수 저장 변수
		long element = 0;
		
		while(stok.hasMoreTokens()) {
			element = Long.parseLong(stok.nextToken());
			
			
			//숫자 각 문자가 0과 9로만 이루어져 있는 지 판단하는 변수
			boolean isAvailable = true;
			
			//결과 출력 변수
			String result = "NONE";

			//배수를 저장할 변수
			long i = element;
			
			while(i < Double.MAX_VALUE) {
				String str = String.valueOf(i);
				
				isAvailable = true;
				
				// 문자열이 0과 9로만 이루어져 있는가?
				for(int j=0 ; j<str.length() ; j++) {
					boolean temp = str.charAt(j) == '9' || str.charAt(j) == '0';
					
					//9와 0만 포함되는가? (전체 각 문자가 전부 true일때만 true)
					isAvailable &= temp;
				}
				
				//target의 배수이면서 9와 0으로만 이루어진 수일 때
				if(isAvailable) {
					result = str;
					break;
				}
				
				//배수 구하기
				i += element;
			}
			
			//결과 출력
			System.out.println(result);
		}
	}
	
	public static void main(String[] args) {
		// 첫째 줄에 N, K를 입력받는다.(스페이스로 구분)
		/*Scanner sc = new Scanner(System.in);
		String input = sc.nextLine();
		
		String[] arr1 = input.split(" ");
		
		// 유효성 검사를 하지 않는 한 필요없음.
		// int num_n = Integer.parseInt(arr1[0]);
		
		// 차
		int num_k = Integer.parseInt(arr1[1]);
		
		// 두번째 줄부터 N개의 정수를 입력받는다. 단, 모든정수는 그 값이 서로 달라야 한다.(스페이스로 구분)
		String elements = sc.nextLine();
		
		int result = pairs(num_k, elements);
		
		sc.close();
		
		System.out.println(result);*/
		
		
		
		
		
		/*Scanner sc = new Scanner(System.in);
		int limit = Integer.parseInt(sc.nextLine());
	
		int count = 0;
		
		// "YES" or "NO"를 저장
		StringBuilder sb_results = new StringBuilder();
		
		while(count < limit) {
			int size = Integer.parseInt(sc.nextLine());
			
			String elements = sc.nextLine();
			
			sb_results.append(centerOfGravity(size, elements));
			sb_results.append("\n");
			
			count++;
		}

		sc.close();
		
		//결과 출력
		System.out.println(sb_results.deleteCharAt(sb_results.length() - 1));*/
		
		
		
		
		
		
		Scanner sc = new Scanner(System.in);
		
		// Test case T 입력 받음.
		int count = 0;
		int limit = Integer.parseInt(sc.nextLine());
		
		StringBuilder sb_elements = new StringBuilder();

		// 요소들을 입력받고 저장.
		while(count < limit) {
			sb_elements.append(sc.nextLine());
			sb_elements.append(" ");
			
			count++;
		}
		
		nineAndZero(sb_elements.toString());
		
		sc.close();
	}