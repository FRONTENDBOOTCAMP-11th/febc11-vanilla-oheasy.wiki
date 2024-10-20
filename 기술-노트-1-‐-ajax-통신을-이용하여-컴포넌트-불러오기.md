## 개요

바닐라 자바스크립트 프로젝트 중 여러 페이지에 걸쳐 사용되는 html 요소를 컴포넌트 처리하여 

코드의 길이를 줄이고 수정 사항 발생 시 한 곳에서 처리하는 등 유지 보수성을 높이고 싶었습니다.

저희가 조사한 컴포넌트화 방식은 iframe 태그 사용, 웹 컴포넌트, ajax 통신이 있었는데,

각 방법마다 특징이 있어서 컴포넌트 기반 구조의 리액트를 배우기 전에 정리해두면 좋을 것 같았습니다.

## 조사했지만 사용하지 않은 방법들

### 1. iframe 태그 사용

#### 설명

iframe 태그는 video를 삽입하는 등 웹 임베딩을에 주로 이용되며,

현재 웹 문서에 다른 웹 문서를 삽입할 때 사용됩니다.

[iframe 자세히 보기](https://developer.mozilla.org/ko/docs/Learn/HTML/Multimedia_and_embedding/Other_embedding_technologies#iframes_%EC%9E%90%EC%84%B8%ED%9E%88_%EB%B3%B4%EA%B8%B0)

#### 사용 예시

iframe 태그의 src 속성의 값으로 불러올 컴포넌트 파일의 경로를 입력해 주었습니다.

```html
<iframe
  style="border: none"
  width="100%"
  src="../../components/header-iframe.html"
></iframe>
```

![image](https://github.com/user-attachments/assets/ac0b4522-0424-4f55-adca-0cec1bb622e6)

header-iframe.html이 잘 불러와진 것 처럼 보이지만

![image](https://github.com/user-attachments/assets/1881421d-c597-458a-a719-d256c254f37b)

웹 문서를 삽입하는 방법이어서 그런지,

삽입된 컴포넌트 파일이 html, body, 태그로 감싸진 것을 확인할 수 있었습니다.

#### 보안 문제

그 외에도 iframe 태그는 해커들에 의해 악용되어 웹페이지를 수정하거나, 사람들을 속이는 용도로 사용될 수 있습니다.

따라서 MDN과 같은 특정 사이트에서는 <iframe>안에 웹 주소를 포함하지 못하도록 설정하기도 합니다. 

[보안문제](https://developer.mozilla.org/ko/docs/Learn/HTML/Multimedia_and_embedding/Other_embedding_technologies#%EB%B3%B4%EC%95%88_%EB%AC%B8%EC%A0%9C)

### 2. 웹 컴포넌트 사용
