### mycd 로 명령어 수정
기능이나 코드의 수정은 없다.
기존의 cd와 구분을 하기 위해 이름을 mycd로 수정했다.
![mycd img](https://github.com/vivi9814/my_shell/blob/master/wiki_image/mycd.png?raw=true)



### cd

![cd 실행이미지](https://github.com/vivi9814/my_shell/blob/master/wiki_image/cd%EA%B5%AC%ED%98%84(2).png?raw=true)

cd 명령어를 이용해서 wiki_image 폴더로 이동하고
ls 명령어를 사용하여 폴더에 있는 파일을 확인하고
pwd 명령어를 이용해서 현재 위치를 확인했다.
정상적으로 명령어가 사용됨을 알 수 있다.

![확인용 이미지](https://github.com/vivi9814/my_shell/blob/master/wiki_image/cd%ED%99%95%EC%9D%B8%EC%9D%B4%EB%AF%B8%EC%A7%80.png?raw=true)

실제 디렉토리에 my_shell.png밖에 없는 것을 확인한 이미지다.
정상적으로 원하는 폴더로 이동이 되었다는 것을 다시 확인할 수 있다.

사용한 코드

`		if (strcmp(args[0], "cd") == 0){
			chdir(args[1]);
		} `

strcmp를 이용해서 첫번째 명령어가 cd이면 두번째 명령어에 있는 디렉토리로 이동하도록 했다.