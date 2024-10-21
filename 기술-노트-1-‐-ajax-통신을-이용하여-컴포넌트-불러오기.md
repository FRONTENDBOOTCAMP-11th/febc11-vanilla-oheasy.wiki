## 개요

바닐라 자바스크립트 프로젝트 중 여러 페이지에 걸쳐 사용되는 html 요소를 컴포넌트 처리하여 

코드의 길이를 줄이고 수정 사항 발생 시 한 곳에서 처리하는 등 유지 보수성을 높이고 싶었습니다.

저희가 조사한 컴포넌트화 방식은 iframe 태그 사용, 웹 컴포넌트, Ajax 통신이 있었는데,

각 방법마다 특징이 있어서 컴포넌트 기반 구조의 리액트를 배우기 전에 정리해두면 좋을 것 같았습니다.

## Ajax 통신으로 컴포넌트 불러오기

Ajax를 사용해 서버와 통신하는 것처럼, html 파일에 get 요청을 보내 html 파일 내용을 응답받을 수 있습니다.

```js
// get method로 url의 responseText를 받아온 후 callback 함수를 실행하는 함수
function loadHTML(url, callback) {
  const xhr = new XMLHttpRequest();
  xhr.open('GET', url, true);
  xhr.onload = function () {
    callback(xhr.responseText);
  };
  xhr.send();
}

export { loadHTML };
```

우선 url로 get 요청을 보낸 결과를 callback 함수에 실행하는 함수 loadHTML이 필요합니다.

```js
import { loadHTML } from '../utils/loadHTML.js';

// html 컴포넌트 파일을 불러와 콜백함수를 실행
loadHTML('/src/components/header-mobile.html', function (response) {
  document.getElementById('header-box').innerHTML = response;
});
```

loadHTML 함수에 매개변수로 컴포넌트로 사용할 html 파일과, 

컴포넌트가 사용될 페이지에서 DOM 노드(header-box)의 innerHTML을 응답받은 내용으로 교체하는 함수를 줍니다.

> header-box에 header의 높이만큼 min-height을 주어 header가 불러와지지 않았을 때에도 placeholder가 유지되도록 합니다..

![image](https://github.com/user-attachments/assets/0ec92069-a811-47bb-a16b-b2c2d6632925)

## 조사했지만 사용하지 않은 방법들

### 1. iframe 태그 사용

#### 설명

iframe 태그는 video를 삽입하는 등 웹 임베딩에 주로 이용되며,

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

삽입된 컴포넌트 파일이 html, body, 태그로 다시 감싸진 것을 확인할 수 있었습니다.

#### 보안 문제

그 외에도 iframe 태그는 해커들에 의해 악용되어 웹페이지를 수정하거나, 사람들을 속이는 용도로 사용될 수 있습니다.

따라서 MDN과 같은 사이트에서는 <iframe>안에 웹 주소를 포함하지 못하도록 막기도 합니다. 

[보안문제](https://developer.mozilla.org/ko/docs/Learn/HTML/Multimedia_and_embedding/Other_embedding_technologies#%EB%B3%B4%EC%95%88_%EB%AC%B8%EC%A0%9C)

### 2. 웹 컴포넌트 사용

#### 설명

웹 컴포넌트는 HTMLElement를 상속받는 클래스에 Shadow DOM, HTML 템플릿을 이용하여

캡슐화된 기능을 갖춘 다용도의 커스텀 엘리먼트를 생성하는 기술입니다.

[웹 컴포넌트](https://developer.mozilla.org/ko/docs/Web/API/Web_components)

#### 사용 예시

```js
class HeaderMobile extends HTMLElement {
  constructor() {
    super();
    this.attachShadow({ mode: 'open' });
    this.shadowRoot.innerHTML = `
          <style>
              .header {
                  display: flex;
                  justify-content: space-between;
                  align-items: center;
                  padding-left: 14px;
                  padding-right: 24px;
              }
  
              .header-controls {
                  display: flex;
                  gap: 4px;
              }
  
              .header-controls img {
                  padding: 6px;
              }
          </style>
  
          <header class="header">
              <img src="./icons/logo.svg" alt="nike logo" />
              <div class="header-controls">
                  <img src="../../assets/icons/search.svg" alt="search" />
                  <img src="../../assets/icons/user.svg" alt="user" />
                  <img src="../../assets/icons/bag.svg" alt="bag" />
                  <img src="../../assets/icons/menu.svg" alt="menu" />
              </div>
          </header>
        `;
  }
}

customElements.define('header-mobile', HeaderMobile);
```

먼저 클래스 내부에서 Element.attachShadow() 메소드를 사용해 추가된 Shadow DOM에

사용할 컴포넌트의 스타일과 마크업을 innerHTML로 지정해줍니다.

컴포넌트의 내부 구조, 스타일, 동작은 DOM과 분리되어 shadow DOM 내부에서만 적용됩니다. (캡슐화)

완성된 shadow DOM은 shadow host에 붙여집니다.

![image](https://github.com/user-attachments/assets/4fc38f00-2fc5-4718-becb-48cf24117041)

[Shadow DOM](https://developer.mozilla.org/ko/docs/Web/API/Web_components/Using_shadow_DOM)

마지막으로 customElements.define() 메서드로 클래스를 커스텀 요소로 등록 후 페이지에서 사용합니다

![image](https://github.com/user-attachments/assets/eb8c7bc0-5fec-4382-8ebf-1d3866c57bd3)

적용이 잘 되긴 하지만 커스텀 요소를 사용한 페이지에서 클래스 내부에 데이터 값(font-weight, height 등)을 전달하려면 
추가적인 코드가 필요합니다.

또한 태그 내부 컨텐츠를 기존 방식대로 사용하려면 slot 태그에 대해 더 공부해야했기 때문에 사용을 보류하였습니다.