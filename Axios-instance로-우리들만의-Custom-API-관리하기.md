> Axios의 동작을 이해하기 앞서, React가 전반적으로 어떻게 Web과 통신을 하고 비,동기적으로 동작하는지 이해가 있다는 가정에 설명을 할 것이다.
# Axios란 무엇인가
Axios는 HTTP 요청을 처리하기 위해 **비동기** 작업을 수행하는 라이브러리이다. 기본적으로 Axios는 요청마다 설정을 전달할 수 있지만 반복되는 설정을 효율적으로 관리하기 위해 Axios Instance를 제공하고 이를 활용해서 하나의 함수 또는 훅으로 요청이 필요한 곳에 재활용할 수 있게 된다.

# Axios의 instance란?
- axios.create의 콜백함수 속성을 알아보자
 - baseURL : 모든 요청의 기본 URL을 설정한다. 이를 통해 각 요청마다 URL을 반복해서 작성하지 않아도 된다.
 - timeout : 요청이 특정 시간(밀리초 단위) 내에 완료되지 않으면 요청을 중단한다.
 - heards : HTTP 요청에 필요한 헤더를 정의한다. 인증 토큰, 콘텐츠 타입 등을 설정할 때 유용하다.
# 커스텀 훅이란?
React에서 **커스텀 훅(Custom Hook)**은 기존 훅(useState, useEffect 등)을 조합하여 재사용 가능한 로직을 만드는 기능이다. 커스텀 훅을 네이밍할 때는 항상 use로 시작하고 컴포넌트에서 상태 관리와 비즈니스 로직을 깔끔하게 분리할 수 있다.
 ## useFetchAPI의 동작 원리
  > useFetchAPI의 사용 예시는 해당 [링크](https://your-side-front-doc.vercel.app/global.html#useFetchAPI)를 참고하면 된다.

  Axios 호출은 컴포넌트가 마운트된 이후 실행된다. 이는 런타임에 발생하며 CallStack에서 Promise 작업이 생성된다. 이후 Web API와 NetWork 단계를 거쳐서 서버와 통신하고 Promise로 결과를 반환 받는다. 이 결과는 CallBack Queue에 전달되어 EventLoop를 통해 CallStack으로 다시 돌아온다. 아래 다이어그램을 통해 전반적인 동작을 이해할 수 있다.

```
> Promise&Req = await is pendding(request)
> Promise&Res = await is resolved(response)


        Component.jsx
              |
Compile (JSX → JavaScript)                                                                       END
              |                                                                                   |
       Mount(RunTime on)                                                                 UnMount(RunTime off)
              |                                                                                   |
              |                                                                                   |
              └─> CallStack ──────────────── (prev CallStack Task End) ────────── Promise Running (Axios 호출 시작)
                    |                                                                             ↑
                    |                                                       << Promise Result(resolve or reject) >>
                    |                                                                             ↓
   ╔═════════< CallStack >═════════════╗                                                          |
   ║           useEffect Run           ║                                                          |
   ║ fetchData(REACT_APP_API_URL) Call ║                                                          |
   ║       GET/POST/PUT/DELETE Req     ║                                                          |
   ╚═══════════════════════════════════╝                                                          |
                    |                                                                             |
         << Browser is Loading >>                                                                 |
                    |                                                                             |
                  async                                                   EventLoop(Promise) ─────┤
                    |                                                           |      ║          |
                    |                                               Promise/Axios&Res  ║          |
                    |                                                           |      ║          |
                    └─> NetWork ─> Web APIs(Asncy Result → Promise/Axios&Req)   |      ║          |
                                     |                                          |      ║          |
                         << Promise state (Pending) >>                          |      ║          |
                                     |                                          |      ║          |
                                     |                                          |      ║          |
                                     ├────────────> Call(back)Queue ────────────┘      ║          |
                                     ║                                                 ║          |
                                     ║                                                 ║          |
                                     ╚══════<< Browser is Still Loading >>═════════════╝          |
                                                                                                  |
                                                                                                  |
                                                                                      Browser/React Update
                                  (setState → Re-Rendering : <Changed isState value or Props value approve to UI>)

```