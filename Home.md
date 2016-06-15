public static void pairs() {
		// == 입력받은 N개의 숫자들의 각각의 차가 K인 개수를 구하시오.
		
		// 첫째 줄에 N, K를 입력받는다.(스페이스로 구분)
		Scanner sc = new Scanner(System.in);
		String input = sc.nextLine();
		
		String[] arr1 = input.split(" ");
		
		// int num_n = Integer.parseInt(arr1[0]); // 유효성 검사를 하지 않는 한 필요없음.
		int num_k = Integer.parseInt(arr1[1]);
		
		// 두번째 줄부터 N개의 정수를 입력받는다. 단, 모든정수는 그 값이 서로 달라야 한다.(스페이스로 구분)
		String elements = sc.nextLine();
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
		
		System.out.println(count);
		
		sc.close();
	}
	
	/**
	 * 2. 배열의 무게 중심
	 */
	public static void centerOfGravity() {
		System.out.println();

		
		Scanner sc = new Scanner(System.in);
		
		int count = 0;
		int num_testCase = Integer.parseInt(sc.nextLine());
		
		while(count < num_testCase) {
			int size = Integer.parseInt(sc.nextLine());
			int[] arr = new int[size];
			
			String elements = sc.nextLine();
			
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
			
			
			
			int left = 0;
			int right = size - 1;
			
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
			String result = (leftSum == rightSum) && (left == right) ? "YES" : "NO";
			System.out.println(result);
			
			count++;
		}
		
		sc.close();
	}