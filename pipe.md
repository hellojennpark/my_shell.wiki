![pipe 구현 코드](https://github.com/vivi9814/my_shell/blob/master/wiki_image/pipe%EA%B5%AC%ED%98%84%EC%BD%94%EB%93%9C.png?raw=true)

메인이 되는 코드가 아니고 pipe라는 기능을 최대한 단순화해서 보여주기 위해 작성한 코드이기 때문에 ls명령어를 제외한 다른 명령어는 작동하지 않는다. 열고자 하는 파일이 없으면 perror(popen)이 발생한다.
그렇지 않으면 popen함수를 이용해서 자식 프로세스에서 실행이 되는 결과를 출력한다.

![pipe cli 실행 결과 이미지](https://github.com/vivi9814/my_shell/blob/master/wiki_image/pipe%EA%B2%B0%EA%B3%BC%EC%9D%B4%EB%AF%B8%EC%A7%80.png?raw=true)

출력 결과는 위의 이미지와 같다.


***

몇 시간 동안 계속 pipe만 붙잡고 있었는데 코드로 구현을 다 해놓고 고민을 했던 이유가
pipe에 대한 개념 부족이었다는 것을 깨달았다. 
pipe에는 두가지 종류가 있는데
1. 이름 없는 파이프 pipe
> pipe는 부모-자식 프로세스 간에 통신을 하게 해준다.
부모프로세스에서 fork 함수를 통해 자식 프로세스를 생성하고, 부모 프로세스와 자식 프로세스 간에 통신을 할 수 있게 한다.
(이건 이미 구현을 했었는데, 이게 pipe인지 몰랐다.)
2. 이름 있는 파이프 FIFO
이다.
> FIFO는 부모-자식 프로세스가 아닌 각각 독립적인 프로세스들이 파이프를 이용하기 위해 사용한다. 독립적인 프로세스들이 파이프를 이용하려면 이름이 필요하다. 이런 파이프를 특수 파일의 한 종류로 FIFO라고 한다.



