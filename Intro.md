이 위키는 CSE4009 System Programming 의 첫번째 Term Project인 [나만의 쉘 만들기]에 대한 내용을 정리하기 위해 만들어졌다.

우선 업로드 된 코드의
Apr 28, 2019 '주석 추가' commit의 전까지는 COM2005 Operating System의 실습 week4에서 구현했던 Unix Shell 의 내용과 동일하고, 그 후 관련 주석을 추가하였다.

week4에서 구현을 한 기능은 다음과 같다.
1. 사용자에게 문자열(shell 명령어)를 입력 받는다.
2. 입력받은 문자열을 '\n'단위로 쪼갠다.
3. 쪼개진 문자열을 비교한다.
4. 현재 process의 자식 프로세스를 생성한다.
5. background를 제어한다.

따라서 이 쉘에서는 부모 프로세스가 실행 될 때 background flag가 활성화 되어있다면 자식 프로세스가 실행되고 종료되는 것을 알려주고, background process가 돌아갈 때 알려주는 기능이 존재한다.([그림1] 참고)

![쉘 실행 화면 예시 1](https://github.com/vivi9814/my_shell/blob/master/wiki_image/my_shell.png?raw=true)
[그림1]

이외 추가한 기능에 대한 자세한 설명은 기능 별 위키 상세 페이지를 참고하길 바란다.
(mycd, mypwd 등의 기능을 구현하였다.)



