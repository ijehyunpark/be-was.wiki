##Java Concurrent는 여러 스레드를 활용하여 프로그램을 구현할 때 사용 가능한 적절한 도구입니다.

### Runnable, Callable : 스레드 실행자
- Runnable은 Thread 내에서 동작하는 void 반환값을 가진 java.lang의 인터페이스 입니다.
- Callable은 Runnable의 반환값 기능을 추가하기 위해 개선된 Concurrent package의 인터페이스입니다.
스레드 단위로 실행하고 싶은 메소드를 가진 클래스를 해당 인터페이스를 상속 받은 후 
`public void run(){}` (Runable의 경우 void, Callable의 경우 반환값) 을 통해 구현하면 된다.

---

### Executors : 스레드 풀을 관리하기 위한 유틸리티 클래스

스레드 풀을 생성하고 관리하는 클래스 입니다. 내부적으로 다양한 스레드 풀 전략을 사용할 수 있습니다.
- newFixedThreadPool(int nThreads): 고정 크기의 스레드 풀을 생성합니다.
- newCachedThreadPool(): 유동적인 크기의 스레드 풀을 생성합니다. (작업량에 따라 풀의 크기가 자동으로 증감합니다.)
- newSingleThreadExecutor(): 오직 1개의 스레드만을 가지는 스레드 풀을 생성합니다. 종료되면 추가적인 스레드를 생성하지 않습니다.
- ScheduledExecutorService ...: 주기적으로 실행하거나 일정 시간 지연 후 실행할 수 있는 명령어를 예약하는 스레드 풀 입니다.

executorService.submit(new Runnable())을 통해 스레드에 해당 작업을 할당할 수 있습니다.

---

### Future: 비동기 작업 결과 수령

스레드의 작업사항에 대해 상태를 확인해 볼 수 있습니다
- `boolean cancel(boolean mayInterruptIfRunning)`: 작업을 중단하려고 시도합니다. 작업이 수행되는 중이 아니라면 해당 시도는 실패합니다. mayInterruptIfRunning의 경우 수행하는 canncel 자체의 작업을 취소할 수 있는지 여부를 받습니다.
- `boolean isDone()`: 작업의 완료 여부를 반환합니다.
- `V get()`: 작업이 완료될 떄 까지 기다린 후 결과를 수령합니다.
- V get(long timeout, TimeUnit unit): 주어진 시간동안 기다린 다음 가능한 경우 결과값을 수령합니다.
만약 Callable을 통해 스레드의 반환값을 설정하였다면 해당 작업의 결과를 받아 볼 수 있습니다. 
submit, invoke 등 일부 함수는 해당 Future interface를 반환하므로 이를 활용할 수 있습니다.

---

### Synchronizers: 동시성 제어 모듈

스레드 간의 동기화를 조정하거나 특정 작업이 완료될 때 까지 대기할 수 있도록 도움을 주는 도구를 포함합니다.

- CountDownLatch: `public CountDownLatch(int count)`

  초기 값을 가지고 생성됩니다. `countDown()`를 호출하여 카운트 값을 1씩 감소시킵니다. `await()`를 통해 카운트 
  값이 0이 아닌 경우 해당 스레드는 대기하도록 하여 동기화를 처리할 수 있습니다.

- CyclicBarrier: 일정 수의 스레드가 모일 때 까지 작업을 블락합니다. 동시에 여러 스레드를 다음 작업으로 이동시킬때 유용할 수 있습니다.

- Semaphore, Phaser, etc...

---

### 다양한 자료형들(AutomicInteger,..., ConcurrentHashmap)

- 멀티스레드 환경에서 원자성을 보장하는 변수를 제공하거나 안전하게 사용할 수 있는 컬렉션 클래스 등을 제공합니다.
다만 동기성 문제가 발생할 수 있기 때문에 주의를 요구합니다.

---

### Lock

- lock interface는 lock()과 unlock()을 통해 스레드간의 동기화를 수행할 수 있는 유틸리티입니다.
- 한 번에 하나의 스레드만 잠금을 획득할 수 있습니다.
- 공유 리소스에 대한 모든 엑세스에는 먼저 잠금을 획득해야 합니다.
- 여러 잠금을 획득할 경우 반대 순서로 잠금을 해제하여야 합니다.
- 복수의 리소스에 대한 상호 베제를 달성하기 위한 체인 잠금 기법을 사용하기 적절한 해법 중 하나입니다.

```
Lock l = ...;  
l.lock();  
try {    
  // access the resource protected by this lock  
} finally {    
  l.unlock();  
}
```

- `void lock()` : 잠금을 획득합니다. 만약 획득할 수 없는 경우 해당 스레드는 스레드 스케줄링 목적으로 비활성화되며, 해당 작업은 잠금을 획득할 때 까지 휴면 상태가 됩니다.
- `void unlock()` : 잠금을 해제합니다. 이를 통해 다른 스레드가 잠금을 획득할 수 있습니다.
- `boolean tryLock()` : 잠금을 획득합니다. 다면 실패할 경우 즉시 false를 반환하고 성공할 경우 true를 반환합니다. 추가적인 인자를 통해 해당 잠금을 획득하기 위한 시간을 설정할 수도 있습니다.

```
  Lock lock = ...;  
  if (lock.tryLock()) {    
    try {      
      // manipulate protected state    
    } finally {      
      lock.unlock();    
    }  
  } else {    
    // perform alternative actions  
  }
```

- `void lockInterruptibly()` : 잠금을 획득합니다. lock()과 동일하나 현재 스레드가 메소드에 진입할 때 인터럽트 상태가 설정되어 있거나 잠금을 획득하는 도중 중단되면 에외를 발생하고 현재 스레드의 중단 상태가 해제됩니다.

해당 인터페이스를 사용하는 가장 유용한 구현체는 "ReentrantLock"입니다. 해당 구현체는 재진입이 가능한 잠금을 지원합니다.

### Queue

- BlockingDeque, DelayQueue를 포함한 동시성을 제어하기 위한 다양한 Queue를 지원합니다.* 
