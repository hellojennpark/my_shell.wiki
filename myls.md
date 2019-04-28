### myls

![myls 구현 img](https://github.com/vivi9814/my_shell/blob/master/wiki_image/ls%EA%B5%AC%ED%98%84.png?raw=true)

ls 명령어 구현 코드이다.
oepndir()로 ls를 할 디렉토리를 열고, 작업을 마치면 closedir()을 호출하여 directory를 close한다.
더이상 읽을 entry가 없을 때까지(폴더 내의 모든 파일을 읽을 때까지) readdir을 반복해서 파일명을 출력한다.

![myls 실행 이미지](https://github.com/vivi9814/my_shell/blob/master/wiki_image/myls_Sp.png?raw=true)

myls를 실행한 이미지다.