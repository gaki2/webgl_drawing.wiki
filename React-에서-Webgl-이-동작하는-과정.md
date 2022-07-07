1. useEffect [] 를 통해서, 처음 화면이 렌더링 될 때 Webgl 을 init 한다.

2. App 의 state 가 바뀔 때 마다 state 정보를 GLC 에 넘겨준다.

3. 바뀐 state 정보를 가지고, GLC 는 Webgl 화면을 컨트롤 한다.