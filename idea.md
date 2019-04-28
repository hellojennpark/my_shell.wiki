쉘에서 기본적으로 구현해야하는 기능에 대해 생각해보았다.

getchar 함수를 사용해서 사용자의 입력을 받고
strcmp, strcpy등의 함수를 사용하여 입력을 파싱하고
exec계열의 함수를 사용해 명령어를 올바르게 실행한다.

위의 기능은 기본적으로 쉘이 실행되기 위해서 필요하고

내가 쉘에서 자주 쓰는 기능에는

[pwd](https://github.com/vivi9814/my_shell/wiki/mypwd), [ls](https://github.com/vivi9814/my_shell/wiki/myls), [cd](https://github.com/vivi9814/my_shell/wiki/cd),[cat](https://github.com/vivi9814/my_shell/wiki/mycat(*%EB%B3%84%EB%8F%84)) 의 네가지가 있다.

그래서 나는 이 네가지의 기능을 우선적으로 구현을 하고
그외의 기능은 시간이 되는 한 구현을 하기로 결정했다.