###exit

![exit image](https://github.com/vivi9814/my_shell/blob/master/wiki_image/exit%EA%B5%AC%ED%98%84.png?raw=true)

<사용한 코드>
`		if (strcmp(args[0], "exit") == 0) {
			should_run = 0;
			continue;
		}`

strcmp 문자열 비교
args[0] 첫번째 인자가 exit과 같은지 비교하고
같다면 should_run에 값을 0으로 주고 프로그램을 종료한다.