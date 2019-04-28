### mycat

![mycat 구현코드](https://github.com/vivi9814/my_shell/blob/master/wiki_image/mycat%EA%B5%AC%ED%98%84%EC%BD%94%EB%93%9C.png?raw=true)

strcmp가 mycat과 같으면 cat명령어를 실행한다.
for문을 써서 여러개의 파일도 cat이 되도록 구현하였다.
에러가 생겨서 프로그램을 종료할때는 1을,
정상적으로 프로그램이 종료될때는 0을 리턴하였다.
while문은 ck가 파일의 끝(EOF)전까지 읽도록 하기 위해 사용되었다.


![mycat 결과이미지](https://github.com/vivi9814/my_shell/blob/master/wiki_image/my_cat%EA%B2%B0%EA%B3%BC%EC%9D%B4%EB%AF%B8%EC%A7%80.png?raw=true)

mycat을 실행한 결과다.