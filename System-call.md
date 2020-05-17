# system call 

- void yield() function body in proc.c : 기존에 정의되어 있다. 그러나 유저코드에서 이 함수를 실행할 수 없기 때문에, 시스템콜을 만들어줘야 한다.
<img src="/uploads/04d78a2c6cf2f6af6a0b20ca9d93b275/스크린샷_2020-05-16_오후_1.21.35.png"  width="600" height="200">

- int getlev() function body in proc.c : 프로세스 구조체에 멤버변수인 level을 리턴한다.
<img src="/uploads/86471a799b403766eceba12d6226d53a/스크린샷_2020-05-16_오후_1.23.17.png"  width="600" height="100">

- int setpriority(int pid, int priority) function body in proc.c : ptable에 lock을 걸고, for문으로 탐색하면서 설정하고자 하는 프로세스의 Pid와 일치하는지, 자식프로세스인지 파악하고 2개의 조건을 충족할 때 priority를 설정해준다.
<img src="/uploads/9fa680f3e83bf7653f21335b34460e5e/스크린샷_2020-05-16_오후_1.28.47.png"  width="600" height="400">

## 4. 시스텀콜로 만들기 위해 추가해준 code

- sysproc.c wrapper function
<img src="/uploads/8a5a3670e42b12e6de5e1e6f79f25d45/스크린샷_2020-05-16_오후_1.47.50.png"  width="600" height="400">

- syscall.c
<img src="/uploads/ac50e194b955f490d8689c0f3ba1e2bc/스크린샷_2020-05-16_오후_1.35.28.png"  width="600" height="100">
<img src="/uploads/6d3add38953c2ff58756711189391a0b/스크린샷_2020-05-16_오후_1.36.31.png"  width="600" height="100">

- syscall.h
<img src="/uploads/504c12c94eef7f95d2d8dc442b47878d/스크린샷_2020-05-16_오후_1.38.07.png"  width="600" height="100">

- defs.h
<img src="/uploads/63a148e119b3271eee8be7e15c5267a7/스크린샷_2020-05-16_오후_1.30.46.png"  width="600" height="100">

- user.h 
<img src="/uploads/7b7521b91444ba6778e29e6b4b930e84/스크린샷_2020-05-16_오후_1.38.51.png"  width="600" height="100">

- usys.S
<img src="/uploads/9a2656c8205ccee20db83d45f0b573e3/스크린샷_2020-05-16_오후_1.39.42.png"  width="600" height="100">


## 트러블슈팅 

- setpriority 함수가 test2수행중에 -1을 return 하면서  zombie!가 계속 생성되었다. 그래서 setpriorty 함수내에서 인자로 들어오는 pid와 priority 값을 아래와 같은 cprintf로 출력해보았다. 그 결과 이상한 쓰레기 값이 들어가 있는 것을 알게 되었다. 따라서 wrapper함수를 확인하여, 내가 기존에 구현한 코드가 잘못되었음을 알았다. 기존코드를 위와 같이 수정하였고, 문제를 해결하였다.
<img src="/uploads/9fa680f3e83bf7653f21335b34460e5e/스크린샷_2020-05-16_오후_1.28.47.png"  width="600" height="400">

- 기존코드
<img src="/uploads/4f14f72be48b8084098d33735adf2aca/스크린샷_2020-05-16_오전_11.50.08.png"  width="600" height="100">