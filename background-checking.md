### background checking

![background checking image](https://github.com/vivi9814/my_shell/blob/master/wiki_image/background%EA%B5%AC%ED%98%84.png?raw=true)

쪼개진 문자열이 &으로 마무리가 된다면 background 프로세스로 실행하기 위해 flag를 활성화 한다.

`		int background = 0;
		if (strcmp(args[args_num-1], "&") == 0) {
			args[args_num - 1] = NULL;
			background = 1;
		}`

background가 어떻게 사용되는지는 아래의 코드로 확인 할 수 있다.

`			if(pid >0) {
				if (!background) {
					//background flag가 활성화되어 있다면, 자식 프로세스의 종료를 기다린다.\n
					//background = 0이므로 !background = 1이고 flag 활성화 
					printf("\n(waiting for child, not a background process)\n");
					//waitpid는 첫번째 인자로 pid를 받고, 그 pid를 갖는 자식 프로세스의 종료를 기다린다. 
					waitpid(pid, &status, 0);
					printf("\n(child process complte)\n");
				}
				else if(background) {
					//부모 프로세스를 바로 종료시킨다.
					printf("(background process)\n\n");
				}`