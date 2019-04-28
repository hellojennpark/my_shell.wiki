### mypwd

![mypwd img](https://github.com/vivi9814/my_shell/blob/master/wiki_image/mypwd.png?raw=true)

		`if (strcmp(args[0], "mypwd") == 0){`

입력받은 첫번째 인자가 'mypwd'이면

		`	int PATH_MAX = 1024;`

출력할 path의 최대 사이즈는 1024(원하는 만큼 수정해도 되고 동적 할당을 하고 싶으면 malloc을 사용하면 된다)

		`	char path[PATH_MAX];`

path는 문자열이고

		`	if (getcwd(path, sizeof(path)) != NULL) {`

현재 위치를 반환하는 시스템콜 getcwd를 사용해서
path 값이 NULL이 아니면

			`	printf("My pwd : %s\n", path);`

현재 위치를 출력한다.

		`	}`


		`}`
