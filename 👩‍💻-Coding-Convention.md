# 코딩 컨벤션

## JS

### 변수, 함수, 클래스 명명 규칙

- 창의적인 단어 쓰지 않기 😁 (제일 떠오르기 쉽고 기본적인 단어)
- 변수는 명사형으로 작성
- 함수는 서술형으로 작성

### 기타 코딩 규칙

- html태그 선언 시 최대한 시멘틱한 태그 사용 
- 모두가 approve 한 후에 merge 할 수 있다
- 코드 리뷰는 필수! 꼭 확인하기! 😠

### eslint & prettier

- 기본적으로 eslint airbnb를 따른다
- 추가하고 싶은 룰이 있을 경우 의견을 제시해서 논의 후에 반영 할 수 있다

#### eslint

```javascript
module.exports = {
  plugins: ['react-hooks'],
  extends: [
    'airbnb-base',
    'plugin:react/recommended',
    'plugin:jsx-a11y/recommended',
    'plugin:import/errors',
    'plugin:import/warnings',
    'plugin:prettier/recommended',
  ],
  rules: {
    'linebreak-style': 0,
  },
  settings: {
    'import/resolver': {
      node: {
        extensions: ['.js', '.jsx'],
      },
    },
  },
};
```

#### prettier

```json
{
  "singleQuote": true,
  "semi": true,
  "useTabs": false,
  "tabWidth": 2,
  "trailingComma": "all",
  "printWidth": 100,
  "arrowParens": "always"
}
```


## Swift
- [스위프트 API 가이드라인](https://gist.github.com/godrm/d07ae33973bf71c5324058406dfe42dd)
- [스타일쉐어 스타일 가이드](https://github.com/StyleShare/swift-style-guide)

### 변수 순서 
- IBOutlet  
- 일반 변수  
- lazy, 연산 프로퍼티  

### 함수 순서
- override  
- internal  
- private - 호출 순서  
- IBAction  

### 기타 코딩 규칙
- self는 필요할 때만 사용
- button IBAction 이름 : ~ButtonTouched
- 상수 관련 enum은 해당 클래스 맨 아래에