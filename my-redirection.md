### my redirection

![구현 코드](https://github.com/vivi9814/my_shell/blob/master/wiki_image/res%20%EA%B5%AC%ED%98%84%EC%BD%94%EB%93%9C.png?raw=true)

단순하게 [명령어 > 파일]을 입력했을 때 명령어의 출력값이 파일에 출력되도록 구현했다.
fork를 해서 자식프로세스를 만들고
자식프로세스에서(리턴값 0) 세번째 인자로 들어온 파일을 w모드로 열어서(없으면 생성)
dup2를 사용하여 출력값을 작성하고 파일을 닫고 redirection은 마무리된다.

> dup2()는 파일 디스크립터를 복사한다. 에러가 발생하면 -1을 반환한다.


![결과 이미지](https://github.com/vivi9814/my_shell/blob/master/wiki_image/res%EA%B2%B0%EA%B3%BC%EC%B4%9D%EC%A0%95%EB%A6%AC.png?raw=true)

구현 결과 이미지다.