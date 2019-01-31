HEAD LIST
doctype
charset
X-UA-Compatible
viewport
favicons
Apple Web App Meta
windows titles
canonical
language attribute
alternate language
conditional comments
RSS feed
inline critical CSS
css order
facebook open graph
Twitter card






1 . Doctype
문서의 최상단에 기입되며 어떤 버전의 HTML을 사용할 것인지를 인터넷 브라우저에 알려줍니다.

문서형의 정의를 생략하게 될경우, 웹 브라우저가 표준모드가 아니라 비표준 모드로 렌더링 되어 크로스 브라우징의 어려움이 생깁니다.(참고 - http://aboooks.tistory.com/130)

HTML5, XHTML1.0, HTML4.01의 3가지의 선언 방식이 있습니다.

1. HTML5

<!DOCTYPE html>

</html>

HTML5 doctype은 1) doctype의 끝 태그가 없습니다. 2) 대소문자를 구분하지 않습니다. 

SGML에 기반을 두지 않아 DTD참조가 필요없어 최소한의 코드작성이 기본입니다.

 - (참고) html5의 경우에는 ie버전에 따라 지원되지 않는 부분도 있는데 아래와 같은 방법으로 해결할 수 있습니다.

http://sanghyuns.com/html5-ie8/
http://qnibus.com/blog/how-to-use-html5-element-for-ie/
http://doolyit.tistory.com/9
http://aboooks.tistory.com/130 (특정 브라우저만 선택하여 변경할 수 있는 핵에 대한 설명 / 디테일 : http://www.biew.co.kr/5)
 2. XHTML1.0

  2-1 Script DTD

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN" "http://www.w3.org/TR/xhtml1-strict.dtd">
  2-2 Transitional DTD

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1-transitional.dtd">
  2-3 Frameset DTD

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Frameset//EN" "http://www.w3.org/TR/xhtml1-frameset.dtd">
 3. HTML4.01

  3-1 Script DTD

<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">
  3-2 Transitional DTD

<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
  3-3 Frameset DTD

<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Frameset//EN" "http://www.w3.org/TR/html4/frameset.dtd">




2 . Charset
웹 브라우저가 어떤 인코딩을 사용할것인지 명시합니다. 아래와 같이 사용하며 xhtml 문서에서는 'meta http-equiv' 속성과 'content' 속성을 명시합니다.

<!-- Set character encoding for the document -->
 <meta charset="utf-8">

  - xhtml 의 예시입니다.

<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />

아래는 인코딩의 종류입니다.

  1. UTF-8 (권장)

    - 유니코드(한 개의 문자코드체계에 다언어 처리를 가능케 한 문자코드세트)의 한종류로 전 세계의 모든 언어를 표현하는 인코딩방식

    - 국제적으로 많이 쓰임

  2. EUC-KR

    - 한글, 한자(한국 통용), 영어를 표현하는 인코딩 방식

    - 일본식 한자, 중국의 간체자, 프랑스어의 악상, 독일어의 움라운트등을 나타낼 수 없으므로 국내 사이트에서만 사용됨

    - UTF-8의 경우 한글이 3바이트, EUC-KR의 경우 한글이 2바이트인 장점이 있음.

  3. ISO-2022-KR

    - 한국공업규격이 지정한 문자코드세트(1990년대 말까지 사용)





3 . X-UA-Compatible
  - X-UA-Compatible 속성은 IE에서만 작동하는 비표준 속성입니다.(W3C에서 제공하는 유효성 검사툴들은 이 속성값이 적용되어 있다면 오류로 판단합니다.)

      : 과거 IE6,7에서 개발할때 표준에 맞지않는 오류들을 우회 하면서 작성하게 되었는데,  IE의 버전이 올라가면서 해당 오류들이 웹표준에 맞게 수정되었습니다. 때문에 현재는 기존의 구형 브라우저의 해석과는 다르게 해석되는 부분이 발생이됩니다. 이렇게 최신 브라우저에서 웹표준을 지키지 않던 브라우저를 기준으로 작성된 웹페이지를 방문하게 될경우에는 레이아웃이 깨지거나 동작하지 않게 되는데 이러할때 아래 코드를 사용하여 IE를 이전 버전의 브라우저에서 보는 것처럼 내용을 표시할 수 있습니다.

현재 IE11에서는, 문서모드가 곧 퇴화할 것으로 앞으로는 사용 되지 말아야 할 것으로 규정 되며 지금의 IE11에서는 edge mode를 권장하고 있습니다.

아래는 IE 문서 모드의 종류 입니다.

  1. IE 각 버전에 맞는 표준 모드로 표시

<meta http-equiv="X-UA-Compatible" content="IE=9">

<meta http-equiv="X-UA-Compatible" content="IE=8">

<meta http-equiv="X-UA-Compatible" content="IE=7">

  2. edge mode, IE 버전 중 가장 최신 모드로 표시 (권장)

<meta http-equiv="X-UA-Compatible" content="IE=edge">
    - 이 경우에는 항상 DOCTYPE과 함께 사용됨



4 . Viewport
화면상의 표시 영역을 뜻합니다. 모바일 사파리에서 처음 사용이 되었고 그 후에 다른 모바일 브라우저에서 지원이 되었으며 W3C에 등록된 웹표준은 아닙니다. 

viewport의 경우, PC와 모바일과 viewport 영역은 다릅니다. PC는 웹 브라우저 창의 크기와 viewport의 크기가 같아서 사용자가 브라우저 창의 크기를 조절하면서 뷰포트 크기를 조절할 수 있습니다.(해당 뷰포트의 값을 이용하여 미디어 쿼리로 반응형 웹 코딩 가능 - http://dolly77.tistory.com/88) 모바일의 경우에는 해당 모바일 웹 브라우저의 창의 크기보다 크거나 작을 수 없습니다.(크기가 같음) 그대신 상하좌우, 더블탭, 확대/축소를 통해서 화면에서 배율을 바꿔볼 수 있습니다.

아래는 기본적으로 쓰이는 viewport 코드입니다.

<meta name="viewport" content="width=device-width, user-scalable=no">
 - content의 속성값 정리

속성 값	기본 값	범위	설명
width	980px	200px ~ 10000px	
뷰포트의 너비(px) 아래의 속성을 대신 줄 수 있음.

device-width : 장치 너비(px)

height	width속성값과 장치의 가로 세로 비율에 기초하여 계산됨	223px ~ 10000px	뷰포트의 높이(px) 아래의 속성을 대신 줄 수 있음.
device-height : 장치 높이(px)

initial-scale	보이는 영역에서 웹페이지에 맞추기 위해 계산됨	minimum scale과 maximum scale의 속성값으로 결정	뷰포트의 초기 배율(곱해지는 수)
minimum-scale

maximum-scale

minimum : 0.25

maximum : 5.0

0 ~ 10.0	
뷰포트의 최소 배율값

뷰포트의 최대 배율값

user-scalable	yes	yes or no	
사용자가 화면을 축소/확대 할 수 있는지의 여부를 결정.

yes : 크기 조절 가능 / no : 크기 조절 불가

(no 로 설정할 경우에는 input 영역 입력시 스크롤이 방지됨)

( 표 속성값 참조 - http://aboooks.tistory.com/352 )



5 . Title
문서의 제목을 나타내며 하나이상 사용할 수 없습니다. 본문에는 나타나지 않으나(기본값-display:none) 브라우저 툴바 상단이나 검색을 했을때 해당 title이 제목으로 나오게 됩니다.

<title> Title Text </title>
  - 공백을 포함하여 10 ~ 70의 글자를 포함해야 함.



6 . Description
웹페이지의 축약된 설명을 제공하며, 검색 엔진들이 결과에서 주어진 페이지의 정보를 미리 보여주게됩니다.

상업적으로 악용하는 경우가 많기 때문에 검색시에 거의 무시되고 있지만, description속성이 있으면 검색에 도움이 되기때문에 사용하는게 좋습니다.

<meta name="description" content="Description of the page less than 150 characters">
 - 70~160 글자를 유지하는게 좋음

- 알아보기 쉽고 설득력 있는 키워드를 사용하면 검색시 사람들이 더 많이 클릭할 수 있음



7 . Favicons
웹브라우저에서 보이는 홈페이지용 아이콘을 등록할 수 있습니다.(로고의 개념과 비슷함) 

<link rel="shortcut icon" href="/path/to/favicon.ico">
  - rel : shortcut icon 을 입력하면 IE6~10까지 작동됩니다. (나머지 브라우저는 icon만 입력해도 됩니다.)

  - 이미지의 형식으로는 gif, png, ico가 들어갈 수 있습니다.

1. ico

  -  크로스브라우징을 하려면, 16x16, 32x32를 하나에 품은 favicon.ico를(ico의 경우, multiple sizes를 지원합니다.) root 디렉토리에 위치시킵니다. (씨몽키 브라우저 제외한 모든 브라우저 가능)

  -  이미지 사이즈는 16x16, 32x32, 64x64를 추천하며 나머지는 좀더 완벽하게 설정하고 싶을때 포함합니다.

크기	용도
16x16	IE9 주소 표시줄, 고정된 사이트의 점프목록/툴바/오버레이
24x24(미포함 가능)	IE9 고정된 사이트 브라우저 UI
32x32	IE의 새로운 탭 페이지, 윈도우7 이상에서 작업표시줄 단추, Safari 나중에 읽기 사이드바
48x48	윈도우즈 사이트 아이콘
64x64(미포함 가능)	윈도우즈 사이트 아이콘, HIDPI/Retina 에서 Safari나중에 읽기 사이드바
(표 참고 -  http://webdir.tistory.com/337)

2. png

  - Chrome, Firefox, Opera 7+, Safari 4+는 png를 지원하고, IE는 지원하지 않습니다. IE에서 사용을 위해 png외에 ico를 등록하게 될 경우, Chrome과 Safari에서는 png를 무시하게 됩니다.

  - png는 multiple sizes를 지원하지 않기때문에 필요한 각각의 사이즈를 모두 선택해야 합니다.

<link rel="shortcut icon" href="favicon-16.png" sizes="16x16">

<link rel="shortcut icon" href="favicon-32.png" sizes="32x32">

<link rel="shortcut icon" href="favicon-48.png" sizes="48x48">

<link rel="shortcut icon" href="favicon-64.png" sizes="64x64">

<link rel="shortcut icon" href="favicon-128.png" sizes="128x128">



8 . Apple Web App Meta
<!-- Apple Touch Icon (at least 200x200px) -->
<link rel="apple-touch-icon" href="/custom-icon.png">

<!-- To run web application in full-screen -->
<meta name="apple-mobile-web-app-capable" content="yes">
 
<!-- Status Bar Style (see Supported Meta Tags below for available values) -->
<!-- Has no effect unless you have the previous meta tag -->
<meta name="apple-mobile-web-app-status-bar-style" content="black">

애플 디바이스에 적용 가능한 매타 태그는 아래와 같습니다. 

  1. apple-touch-icon : 사파리의 경우 웹페이지의 링크를 바탕화면에 만들때 아이콘을 지정할 수 있습니다.

     아이콘은 필요에 맞게 등록이 되며, 필요한 아이콘이 없을때는 가장 큰 아이콘이 등록이 됩니다.

<link rel="apple-touch-icon" href="touch-icon-iphone.png">
<link rel="apple-touch-icon" sizes="76x76" href="touch-icon-ipad.png">
<link rel="apple-touch-icon" sizes="120x120" href="touch-icon-iphone-retina.png">
<link rel="apple-touch-icon" sizes="152x152" href="touch-icon-ipad-retina.png">

 2. apple-mobile-web-app-capable : contents 의 값을 yes 로 설정했을 경우 바탕화면에 있는 웹어플리케이션이 전체화면 모드로 실행이 됩니다.

<meta name="apple-mobile-web-app-capable" content="yes">
  - content : yes|no

 3. apple-mobile-web-app-status-bar-style : 웹 어플리케이션이 풀 스크린으로 동작되는 경우, 상태바

<meta name="apple-mobile-web-app-status-bar-style" content="black" />
 - content : black | black-translucent | default

 - content 가 default 면 상태바는 보통으로 나타납니다. 만약에 black 이면 상태바는 black 배경입니다. 

만약에 black-translucent 이면 상태바는 black & translucent 입니다. 만약에 default 또는 black 이면 웹 콘텐츠는 상태바 아래에 보여 질 것입니다. 만약에 black-translucent 이면 웹 콘텐츠는 전체화면에 보여지고, 상태 바는 부분적으로 가려질 것입니다. 기본값은 default 입니다.



9 . Windows Titles
window11에서 라이트 타일을 빌드시킬 수 있는 속성이다.

<!-- Microsoft Tiles -->
<meta name="msapplication-config" content="browserconfig.xml">

 - 자세한 내용 참조 :  https://msdn.microsoft.com/ko-kr/library/dn439794(v=vs.85).aspx



10 . Canonical
캐노니컬태그라고 합니다. 이 태그는 검색 엔진에게 대표 url을 알려주는 역활을합니다.

같은 내용을 갖는 10개의 url이 다른 페이지가 있는데 검색을 할경우에는 1개로 등록된 url 보다 검색 결과가 잘 나오지 않는다고 합니다.

그 이유는 중복된 url이 seo점수를 낮추고, 검색엔진이 의도한 url이 어떤것인지 알 수없고, 중요도가 분산되어 검색엔진에 악영향을 주기 때문입니다.

검색엔진의 크롤링과정에서 어떤것이 의도된 url인지 알 수 없기 때문에, 이렇게 정확하게 알려주는것이 필요합니다.



<link rel="canonical" href="대표url(절대경로추천)">
참조한 내용 - https://webisfree.com/2014-09-24/검색엔진-최적화-방법-canonical-태그의-중요성과-활용-방법



11. Language attribute
문서에 쓰이는 주 언어를 html요소에 삽입합니다. 웹 접근성에서, 화면 낭독 프로그램이 해당 언어를 인식하여 해당 언어의 적당한 발음을 제공해 줍니다.(해당 웹 접근성에 대한 설명 - http://darum.daum.net/accessibility/mobile/index_web_7_1)

 1 . 웹 접근성 우수 사례, 태그 중복 사용 가능

<p lang="ko-KR">중국어로는 "안녕하세요"라고 인사할 때 <span lang="zh"> 你好 </span>라고 말합니다.</p>


 2.  html , xhtml의 표현

<html lang="ko" >

<html ... lang="ko" xml:lang="ko">



12. Direction attribute
?



13. Alternate language
모바일 최적화, 검색 엔진을 최적화할때 url을 명시하는 방법으로 사용이 됩니다.(참조 - http://blog.naver.com/PostView.nhn?blogId=zzangbiya&logNo=220270768008)

alternate는 mobile과 pc을 분리시켜서 코딩을 해야 할 경우 pc에서 사용 되는 속성입니다. 구글 문법에 맞출 경우 mobile의 검색비율이 더 높을때는 필수로 사용 되어야 하는 옵션이라고 합니다.

해당 설정은 검색노출 랭킹에 영향을 미치며, 검색 결과에서 중복 콘텐츠로 분류되게 하지 않는다고합니다.



모바일로 이동되는 대체 url 이 있음을 알립니다.

<link rel="alternate" media="only screen and (max-width: 640px)"
 href="http://m.example.com/page-1">

자세한 사용법은 아래를 참조(Google)

https://developers.google.com/search/mobile-sites/mobile-seo/separate-urls?hl=ko



14 . Conditional comments
조건부 주석이라고 하며 IE10 이하에서 작동합니다. IE를 위한 기능이며, IE 브라우저 별로 어떤 기능이나 파일, 디자인을 삽입하는 용도로 사용하고 있습니다.

<!--[if lt IE 9]> <script src="js/html5shiv.min.js"> <![endif]-->


15 . RSS feed
RSS는 뉴스나 블로그에서 사용하는 콘텐츠 표현 방식으로 사이트를 직접 방문하지 않고 한눈에 볼 수 있다는 특징이 있습니다.

RSS를 화면에 출력하기 위해서 jquery의 플러그인을 이용할 수 있습니다.

 - FeedEk Plugin

: https://www.cmsfactory.net/node/10478

: http://jquery-plugins.net/FeedEk/FeedEk.html



이외에도 facebooke등의 rss 정보를 가져올 수 있으나 개발자 페이지에서 해당 정보를 가져 올 수 있는 방법이 따로 기재가 되어 있습니다.



16 . Inline critical CSS
css를 인라인으로 삽입하게 될 경우에 웹페이지 최적화가 되어 더 빠르게 이용할 수 있습니다.

웹브라우저는 스크린에 콘탠츠 출력하기 위해서 css를 불러오는데, 이 경우에 네트워크 전송이 일어나서 웹브라우저는 새로운 요청을 하게됩니다. 이때 스크린에 콘탠츠가 출력되는 속도가 지연되게 됩니다.

https://hackya.com/kr/critical-css-적용하는-방법/





17 . CSS order

18 . Facebook Open Graph

19 . Twitter Card



