## 첫번째 버전

### 개발환경: Xcode 13, target: iOS 14.0 ~

### 개발언어: Swift

### 사용한 외부 라이브러리: 없음

### ViewController

#### 앱의 flow

사용자가 버튼을 누르고 말을 하면, 텍스트로 변환후 서버로 전송, 서버에서는 텍스트에서 감정을 추출해서 응답한다.<br>
텍스트와 응답된 감정을 테이블뷰에 표시한다.<br>

![emotiongif](https://user-images.githubusercontent.com/69573768/142913940-638d99f2-4af9-4692-9bde-da5a35f31148.gif)


#### Speech to Text
apple의 Speech framework 사용

#### 서버통신
rest (post) 방식으로 통신


## 두번째 버전

### 사용한 외부 라이브러리: firebase (채팅구현을 위해서 firebase/store를 사용하였다)

첫번째 버전에서 채팅기능만 추가한 버전이다.

![firebaseChatting](https://user-images.githubusercontent.com/69573768/143764771-42ee831c-4e35-4019-a852-ea616e03f3e9.gif)

#### 개선사항
1. 모델의 정확도를 높이는 방법 
- 코퍼스 데이터 셋을 좀더 추가해야 할것 같다. 일단 네이버 영화리뷰 데이터셋을 3가지 감정분류 모델에 더하여 다시 학습해볼 예정
- 영어데이터는 많으니, 영어 모델을 만든후, 한국어를 영어로 번역해서 사용하는 방법도 고려해보자

2. 음성자체에서 감정을 추출하는 방법 (더 찾아보자.. 시간내에는 힘들것 같다)
