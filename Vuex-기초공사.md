### Vuex 쓰는이유
```
1. props와 custom event로 데이터 주고받는게 힘들면 씁니다.

왜냐면 Vuex를 설치하면 js 파일하나에다가 모든 데이터를 다 저장할 수 있습니다. 

그럼 모든 컴포넌트들은 그 데이터를 직접 꺼내쓰고 수정할 수 있습니다.

이제 props 그딴거 필요없이 모든 컴포넌트가 데이터에 직접 접근가능합니다.

 

2. Vue파일과 데이터가 너무 많으면 씁니다. 

왜냐면 Vuex 라는 라이브러리를 상태관리 (데이터관리) 라이브러리라고 하는데

예를 들어 name이라는 데이터를 컴포넌트 100만개에서 쓰고 있는데

갑자기 삑나면 어디서 삑났는지 name을 쓰는 곳 100개를 다 뒤져야할텐데..

근데 Vuex를 쓰면 데이터를 한 곳에서 관리해주기 때문에, 

데이터 수정하는 방법도 한 곳에서 관리하기 때문에 디버깅이 쉽습니다.

그래서 큰 프로젝트 만들 땐 필수입니다. 
```

### Vuex 셋팅

- src안에 아무데나 store.js
```
import { createStore } from 'vuex'

const store = createStore({
  state(){
    return {
      name : "Vuex"
    }
  },
})

export default store
```


- main.js

```
(main.js에 추가하셈)

import store from './store.js'
app.use(store).mount('#app')
```

- 사용법

```
  <h1>{{ $store.state.name }}</h1>

  <button @click="$store.state.name = '박'">버튼</button>
  <!-- 직접 변경은 비추.. -->
```