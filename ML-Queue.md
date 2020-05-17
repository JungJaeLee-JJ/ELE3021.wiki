# Multilevel Queue


## 1. 디자인 



### 1) 구현 방법 - proc.c에 정의된 스케줄러 함수가 처음 실행되고 난 뒤에는  context가 넘어왔을때 for(;;;) 반복문을 지속적으로 실행하게 된다. 명세에 의하면 스케줄러는 2개의 큐로 이루어져있고, 각각의 큐는 RR, FCFS의 스케줄링 정책을 따른다. pid가 짝수, 홀수로 구분되어 있기 때문에, 별도의 레벨을 구분하기 위한 자료구조(ex. 프로세스 포인터 큐)를 만들필요 없다고 판단하였다. for(;;;) 함수내에서 기존에 구현되어 있던 인터럽트를 eable 해주는 sti()함수와 lock을 걸기 위한 acquire(&ptable.lock)을 유지한 채로 for문으로 ptable을 돌면서, pid가 짝수인 프로세스를 찾는다. 만약 찾는다면 flag를 설정해주고 break로 반복문을 빠져나간다.  그 다음 설정된 flag 값에 따라 if조건문을 통하여 분기한다. flag가 1 일 때(RUNNABLE상태이고 pid가 짝수인 프로세스가 존재할 때),  전체 ptable을 돌면서, RUNNABLE상태이고 pid가 짝수인 프로세스들에게 context Switch을 해준다. 만약 flag가 0일 때(RUNNABLE상태이고 pid가 짝수인 프로세스가 존재하지 않을 때)에는 전체 ptable을 돌다가, RUNNABLE상태이고 pid가 홀수인 프로세스에게 context Switch를 해주고, context가 다시 스케줄러로 돌아왔을 때 break를 하여 1번의 context Switch만 발생한다. 그 이후에는 for(;;;)에 의해 다시 pid가 짝수인 프로세스를 찾고 flag를 설정해주는 단계로 돌아가 이러한 과정을 반복한다. ptable을 보는 순서가 pid가 작은 것(먼저  생성된 것)부터 보기 때문에, 명세에 제시된 "FCFS 큐는 먼저 생성된 프로세스를 우선적으로 처리합니다" 가 성립한다.




### 2) Flow Chart
<img src="/uploads/b4f1c9d4622c0b0b39ca3cd79b4c0bf8/ml_flowchart.png"  width="1000" height="700">




## 2. 구현



### 1) void scheduler(void) function in proc.c 
<img src="/uploads/296ad5a963affc3630e5aa71833b5eac/스크린샷_2020-05-15_오후_6.01.00.png"  width="1000" height="1000">



## 3. 실행결과


### 1) [ Test 1 ] - RR로 process 4번과 6번이 먼저 수행된다. 그 후에 FCFS 정책인 5번과 7번이 pid가 작은 순으로 수행된다.
<img src="/uploads/67f0e15037f524eb8afe46360311199f/스크린샷_2020-05-15_오후_6.05.08.png"  width="1000" height="1000">
<img src="/uploads/39fbe3dab9f8fedd9323f8b25cf9f2c4/스크린샷_2020-05-15_오후_6.05.27.png"  width="1000" height="1000">



### 2) [ Test 2 ] - yield함수가 system call로 잘 등록되어 있고, 원할히 동작하는 것을 알 수 있다.
<img src="/uploads/edb019c5f9192ac2d36fdbb8c2e7674b/스크린샷_2020-05-15_오후_6.09.24.png"  width="1000" height="200">


### 3) [ Test 3] - sleep함수와 함께 동작하여도, 각큐의 정책과 레벨간의 정책에 따라서 12 -> 14 -> 13 -> 15 의 순서로 반복해서 동작한다.
<img src="/uploads/706b34a24fd6399e0a8315529e3a9db8/스크린샷_2020-05-15_오후_6.13.30.png"  width="1000" height="1000">

## 4. 트러블슈팅

### 1) 쉘의 실행되지 않거나, 실행되었지만 작동하지 않는 문제 :  xv6에서는 init 프로세스가 가장먼저 생성되고, init으로 부터 shell이 fork되어 pid가 2로 수행되게 된다. 그러나 shell에게 context switch가 일어나지 않는다면 이러한 문제를 야기한다. 초반에 전반적인 구현 구조를 잘못 선택하여 발생하였다.
<img src="/uploads/82e791877b056f68d4e2a4ae04fd5139/스크린샷_2020-05-15_오후_11.08.49.png"  width="1000" height="200">

### 2) panic: switchuvm: no stack -  ||과 &&연산자를 잘못 작성하여 RUNNABLE 상태가 아닌 프로세스에게  contextSwitch를 하려고 할때 발생하였던 문제이다. 잘못 사용된 연산자를 고쳐주어 해결하였다.
<img src="/uploads/1e03b7f9a3ef75fb28fc16932fff2388/스크린샷_2020-05-15_오후_6.42.20.png"  width="1000" height="200">

### 3) 그 외에도 다양한 종류의 panic이 발생하였는데, 일일히 기록하지 못하였고 대부분 스케줄러 함수내에서 전반적인 구조나 코드가 잘못된 것이 원인 이였다.