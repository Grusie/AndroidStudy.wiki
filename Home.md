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
    
    [안드로이드 앱의 리소스 목록](https://www.notion.so/11a51bbe6da244adb12a1d42a3a1cd85)
    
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

![Screenshot_1634818806.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/74f51427-2e08-40e4-9ea9-5e9117bf5c65/Screenshot_1634818806.png)

---

[XML 이미지 태그들](https://www.notion.so/64294f2f78d843358c6117560c4c37a8)

### 실행 아이콘 리소스 - mipmap 디렉터리

---

앱을 기기에서 설치하면 나타나는 실행 아이콘의 이미지 리소스가 저장되는 디렉터리

> drawable과 mipmap의 차이점
drawable에 런처 아이콘을 넣을 경우
- 실행기기의 픽셀밀도에 따라 해상도를 다르게 출력
mipmap 사용 시
- 출력되는 이미지 크기에 따라 해상도를 다르게 출력해 줌 (빅 런처 모드 등)
>