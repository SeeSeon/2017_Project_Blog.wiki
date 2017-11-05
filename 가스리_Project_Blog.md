# 시각장애인을 위한 오프라인 의류 쇼핑 솔루션
가스리 | 권지혜, 민지호, 신지호, 원은지

# 목차
1. 서론 | 문제 정의 및 프로젝트 개요
2. 본론 | 
   1) 시스템 배경 및 기반 기술
   2) 사용 기술
   3) 인터페이스 구현
3. 결론 | 요약 및 확장

***

# 서론
## 문제 정의 및 프로젝트 개요

신지호 부분입니다 --

# 본론
## 시스템 배경 및 기반 기술

### 1. 네이티브 앱 VS 웹 앱 VS 하이브리드 앱

네이티브 앱은 사용자들이 어플리케이션을 사용하기 위해 스마트폰에 설치해야 하는 어플리케이션을 말합니다. 네이티브 앱은 개발 언어를 스마트폰에 최적화된 개발 언어를 사용하기 때문에 스마트폰에서 프로그램을 구동할 때 매우 빠르고, 안정적입니다. 스마트폰에 최적화 되어 있어 카메라나 스마트폰의 센서를 다루기도 용이하며, GPS나 블루투스와 같은 외장기기들과의 연결에도 높은 성능을 보일 수 있습니다. 

하지만 네이티브 앱은 안드로이드와 IOS의 호환이 되지 않기 때문에 별도로 제작을 해야 합니다. 어플리케이션이 업그레이드가 되면 제공자는 각 스토어에 다시 업로드를 해주어야 하고, 사용자는 스토어에서 업데이트를 해야 하는 번거로움이 있습니다. 또한 개발 시간과 비용도 상대적으로 많이 필요하다는 단점이 있습니다.

![](https://drive.google.com/a/handong.edu/file/d/1VPQRSzJSSxqi76DomaHtDG138IvAPTxP/view?usp=sharing)


### 2. 아이오닉이란?


## 사용 기술

민지호 부분입니다 --

## 인터페이스 구현

시각장애인을 주 사용자로 설정한 저희의 솔루션에서 User Interface는 매우 중요한 요소입니다. 일반적으로 ‘인터페이스’라고 하면 떠올리는, 눈에 보이는 화면 구성과 동시에, 보이지 않는 부분에서의 interaction 또한 요구되기 때문입니다. 이에 저희는 콘텐츠융합디자인학부의 ‘주여’ 팀과 협업을 진행하여 화면 구성 완성도를 높였습니다.  
시각장애인의 모바일 사용성을 높이기 위해 저희가 사용한 세 가지 방법은 큰 글씨, 제스처, TTS입니다. 이 장에서는, UI의 이론적인 부분보다는 실제 구현 부분에 초점을 맞추고자 합니다.

### 1. 큰 글씨
### 2. 제스처

 시각장애인을 포함한 모든 모바일 기기 사용자들은 제스처를 통해 휴대폰에 input을 넣습니다. 모바일 기기를 사용할 때를 생각해 보세요. 화면을 클릭하고, 우측으로, 또는 좌측으로 화면을 움직이고, 휴대폰을 흔드는 등의 행동을 함으로써 모바일 기기에 입력을 할 수 있습니다.  

> 제스처의 경우 native 단에서 구현을 하는 것이 더 적합할 수 있습니다. 제공되는 method가 상대적으로 많고 편리합니다. 


### 3. TTS(Text To Speech)

아이오닉 공식 documents(https://ionicframework.com/docs/) 에서 필요한 Native plugin의 설명을 읽고 사용할 수 있습니다. 원하는 플러그인에 대한 Usage, Supported Platforms에 대한 설명을 먼저 읽어보신 후 필요한 기능을 찾아 사용하시는 것이 좋습니다. 보통 제공하는 함수에 대한 설명도 모두 있어 document가 있는 경우 사용이 매우 용이합니다.  
Ionic 에서 지원하는 native plugin을 사용하기 위해서는 주로 다음의 절차를 거칩니다. 여기서 저희가 사용한 Text to speech 기능을 예를 들어 설명해 보겠습니다.  


**1) Cordova plugin을 설치한다.**
 
가장 먼저 설치 과정입니다.

    $ ionic cordova plugin add cordova-plugin-tts
    $ npm install --save @ionic-native/text-to-speech

대부분의 native plugin은 위와 같은 두 가지를 설치하도록 되어 있습니다. 이를 터미널 등에서 입력하면 설치가 이루어집니다. 
 
**2) app’s module에 이 플러그인을 추가한다.**  

다음으로 이 플러그인을 사용하기 위하여 app’s `NgModule`에 해당 플러그인을 추가해주어야 합니다.  
경로는 프로젝트의 `/src/app/app.module.ts` 입니다. 다음과 같이 사용할 플러그인을 import 해주세요.

      import { TextToSpeech } from '@ionic-native/text-to-speech';

그 후 NgModule 내의 providers에 추가해주시면 됩니다.

    @NgModule({
    …
    providers: [
    …
    TextToSpeech,
    …
    ]})

이제 모든 사용 준비를 마쳤습니다!

**3) 사용하고자 하는 페이지의 .ts 파일에서 사용한다.**. 

파일 상단 import를 2)과 동일하게 하고, 

     import { TextToSpeech } from '@ionic-native/text-to-speech';

constructor에서 정의한 후에 사용하면 됩니다.

    constructor(public navCtrl: NavController, public navParams: NavParams, private tts: TextToSpeech) {
     }

저희는 다음과 같은 함수를 만들어 사용했습니다.   

    async speak(line): Promise<any> {
    try {
      await this.tts.speak({
        text: line,
        locale: 'ko-KR',
        rate: 1
      });
      console.log('speak function start!');
     }
    catch (e) {
      console.log(e);
     }
    }

실제 사용은 다음과 같이 합니다. 참 쉽죠?

    this.speak(`스타일체크를 시작해볼게요. 먼저 음성안내를 받아, 스타일체크 블록 장판으로 이동해 주세요! 
    스타일체크 볼록 장판에 바르게 서면 효과음과 함께 스타일체크를 시작합니다. 
    네, 스타일 볼록 장판에 서셨어요. 두번 탭하시면 스타일 체크가 5초 후에 시작됩니다.`);

> `(backtick/backquote)를 사용하면 여러줄을 동시에 string으로 인식하게 할 수 있습니다. 꽤나 유용합니다.

# 결론
## 프로젝트 요약 및 확장