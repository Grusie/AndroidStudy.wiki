![Screenshot_1634818806.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/74f51427-2e08-40e4-9ea9-5e9117bf5c65/Screenshot_1634818806.png)

---

### XML 이미지 태그들

<shape> 도형을 의미하며 android:shape="rectangle"처럼 shape 속성을 이용해 도형의 타입지정.

                shape값은 rectangle, oval, line, ring 중에서 선택할 수 있음

<corners> 둥근 모서리를 그리는 데 사용. shape값이 rectangle일 때만 적용

<gradient> 그라데이션 색상 지정

<size> 도형의 크기 지정

<stroke>도형의 윤곽선 지정

### 실행 아이콘 리소스 - mipmap 디렉터리

---

앱을 기기에서 설치하면 나타나는 실행 아이콘의 이미지 리소스가 저장되는 디렉터리

> `drawable과 mipmap의 차이점`
drawable에 런처 아이콘을 넣을 경우
- 실행기기의 픽셀밀도에 따라 해상도를 다르게 출력
mipmap 사용 시
- 출력되는 이미지 크기에 따라 해상도를 다르게 출력해 줌 (빅 런처 모드 등)
>