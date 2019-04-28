### mypwd(동적 메모리 할당)
>mypwd 함수를 구현할 때 동적 메모리 할당은 모두를 위한 리눅스 프로그래밍(아오키 미네로 저)의 262쪽을 참조했다.

![malloc](https://github.com/vivi9814/my_shell/blob/master/wiki_image/mypwd%EB%8F%99%EC%A0%81.png?raw=true)

malloc()을 이용해서 버퍼에 메모리 공간을 동적으로 할당해줬다.
버퍼의 공간이 부족할 때는 realloc()을 사용해주었다.
그리고 기능의 작동이 마치고 난 후에는 free()를 해주었다.

### mypwd(정적 메모리 할당)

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
