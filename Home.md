# 09. 리소스 활용하기

## 09-1 리소스의 종류와 특징

---

리소스란 정적인 자원을 나타낸다.

### 리소스의 종류

---

- 앱 리소스
- 플랫폼 리소스

### 앱 리소스 사용하기

---

**앱 리소스**

- 개발자가 직접 추가한 리소스
- **리소스 파일 생성**
    - 모듈을 만들면 res라는 디렉터리가 생성이 된다.
    - 안드로이드 앱의 리소스 목록
    
    **`animator`**	속성 애니메이션 XML
    **`anim`**	트윈 애니메이션 XML
    **`color`**	색상 상태 목록 정의 XML
    **`drawable`**	이미지 리소스
    **mipmap**	앱 실행 아이콘 리소스
    **layout**	레이아웃 XML
    **menu**	메뉴 구성XML
    **raw**	        원시 형태로 이용되는 리소스 파일
    **values**	단순 값으로 이용되는 리소스
    **xml**	        특정 디렉터리가 정의되지 않은 나머지 XML 파일
    **font**	        글꼴 리소스
    
    - 리소스 파일 규칙
    1. 리소스 디렉토리명은 고정이며, 개발자가 임의로 이름을 붙인 디렉터리를 만들 수 없다.
    2. 파일명은 values에 추가하는 파일을 제외하고는 모두 자바의 이름 작성 규칙을 지켜야 한다.
    3. 알파벳 대문자를 사용할 수 없다.
    
    이런 규칙이 있는 이유는, 리소스 디렉터리와 파일을 코드에 직접 사용하지 않고, R 파일에 식별자로 등록해서 사용하기 때문
    

### 레이아웃 리소스 - layout 디렉터리

---

화면을 구성하는 레이아웃XML파일을 저장하는 디렉터리이다.

### 이미지 리소스 - drawble 디렉터리

---

이미지 리소스를 저장하는 디렉터리이다.

이곳에 저장할 수 있는 이미지는 PNG, JPG, GIF, 9.PNG(동적비트맵) 파일, XML로 작성한 이미지 

```xml
<?xml version="1.0" encoding="utf-8"?>
<shape xmlns:android="http://schemas.android.com/apk/res/android"
    android:shape = "rectangle">
    <gradient
        android:startColor="#fff000"
        android:endColor="#80ff00ff"
        android:angle="45"/>
        <corners android:radius="8dp" />

</shape>
```

```xml
<ImageView
        android:layout_width="300dp"
        android:layout_height="300dp"
        android:src="@drawable/gradient_box"/>
```

![Screenshot_1634818806.png](09%20%E1%84%85%E1%85%B5%E1%84%89%E1%85%A9%E1%84%89%E1%85%B3%20%E1%84%92%E1%85%AA%E1%86%AF%E1%84%8B%E1%85%AD%E1%86%BC%E1%84%92%E1%85%A1%E1%84%80%E1%85%B5%20d799f5e1cf28482880456b430d0d8215/Screenshot_1634818806.png)

---

### XML 이미지 태그들

**<shape>**	shape값은 rectangle oval line ring 중에서 선택할 수 있음,도형을 의미하며  android:shape="rectangle"처럼 shape 속성을 이용해 도형의 타입을 지정.                                                
**<corners>**	shape값이 rectangle일 때만 적용,동근 모서리를 그리는 데 사용.
**<gradient>**	그라데이션 색상 지원
**<size>**	도형의 크기 지정
**<solid>**	도형의 색상 지정
**<stroke>**	도형의 윤곽선 지정

### 실행 아이콘 리소스 - mipmap 디렉터리

---

앱을 기기에서 설치하면 나타나는 실행 아이콘의 이미지 리소스가 저장되는 디렉터리

drawable과 mipmap의 차이점
drawable에 런처 아이콘을 넣을 경우
- 실행기기의 픽셀밀도에 따라 해상도를 다르게 출력
mipmap 사용 시
- 출력되는 이미지 크기에 따라 해상도를 다르게 출력해 줌 (빅 런처 모드 등)