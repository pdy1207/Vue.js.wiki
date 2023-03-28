## 컴포넌트.vue 이름은 귀찮게 2단어 이상으로 작명해야함 안그러면 에러로 잡아줌;;

ex) DiscountBanner.vue 이런 식으로 2단어로 작명

싫다? package.json 파일 열어서 "rules"
```
"rules": {
   "vue/multi-word-component-names": "off"
} 
```
끝!