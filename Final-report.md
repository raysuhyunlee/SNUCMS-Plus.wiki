# 샤과밭

[Shagwabat - 서울대학교 강의 정보 공유 서비스] 

### 18조 창의통합설계2 기말보고서

* [1. Abstract](#1-abstract)

* [2. Introduction](#2-introduction)

* [3. Background Study](#3-background-study)

* [4. Goal/Problem & Requirements](#4-goalproblem--requirements)

* [5. Approach](#5-approach)

* [6. Project Architecture](#6-project-architecture)

* [7. Implementation Spec](#7-implementation-spec)

* [8. Result](#8-result)

* [9. Division & Assignment of Work](#9-division--assignment-of-work)

* [10. Conclusion](#10-conclusion)

* [[Appendix1] Library](#appendix1-library)

* [[Appendix2] User Manual](#appendix2user-manual)


# 1. Abstract


 샤과밭은 web framework 중 하나인 ruby-on-rails를 이용하여 course에 대한 feed service, scheduling service, issue tracking service, wiki service 등을 제공하는 통합 platform을 제작하는 것을 목적으로 한다.


# 2. Introduction

## 2.1. 프로젝트 수행 동기 및 중요성

  인터넷을 통한 교수자, 수강생 간의 정보 교환은 강의의 많은 비중을 차지하고 있다. 학교에서 공식적으로 사용하는 웹 사이트인 ETL에서는 교수자와 조교가 강의 자료, 수업 공지, 참고자료 등을 올리고, 수강생이 간단한 댓글을 달거나 혹은 게시판에 글을 올려 질문하는 방식으로 정보를 교환한다. 또한 많은 전공 과목 교수자가 사용하는 연구실 홈페이지의 경우, 보통 일방적으로 강의 자료와 공지가 올라온다. 또, 학부 홈페이지인 snucse나 학부 단체 채팅방에서 수강생 간의 정보 교환이 이루어진다.


  그러나 이런 방식에는 여러 문제점이 있는데, 우선 정보 교환의 창구가 단일화되어있지 않다는 점을 들 수 있다. 이 때문에 수강생은 한 과목에 대한 정보를 얻기 위해서 etl, 연구실 페이지, github, snucse 등의 여러 페이지를 확인해야 한다. 이 과정에서 불편이 초래될 뿐 아니라, 전공생과 복/부전공생 간의 정보 불평등이 발생할 수 있다.


  또한, 학생끼리 강의 정보에 대해 나누기 위해 만들어진 공간이 없고, 여러 목적을 위해 사용되는 공간에서 소통하기 때문에 이 정보가 학기가 끝나면서 함께 매몰된다. 이 때문에 매 학기 같은 정보를 새로 얻어야 하는 비효율이 발생하며, 학습에 유용한 정보들이 사라지게 된다.


  마지막으로, 수강생은 강의 스케쥴을 각자 캘린더 등을 통해 관리해야 하는데, 강의를 듣는 모든 수강생이 같은 작업을 각자 따로 수행해야 하는 비효율이 발생한다.


## 2.2. 과제 목표 또는 문제 정의, 접근방법

 본 프로젝트의 목표는 강의에 대한 정보를 한 데 모아 볼 수 있고, 다른 구독자들과 관련 정보 및 일정을 공유, 수정, 토론할 수 있는 사용자 참여형 강의 관리 웹 서비스를 개발하는 것이다.


 앞에서 살펴본 바와 같이 기존의 서비스(eTL, lab homepage, snucse.org)들은 강의 정보의 창구가 단일화되어 있지 않으며 쌍방향 소통이 아니라 일방향 소통이 주를 이루었다. 또한, 학기가 지나면서 이전에 학습에 도움을 주었던 정보들이 매몰되 문제점이 있었다. 또, 전공생과 복/부전공생이나 동기들 간의 정보의 불평등을 야기하는 문제가 있다. 이러한 제한점을 극복하기 위해 필요한 3가지 요구사항은 다음과 같다.


**통합성**: 단일 창구에서 강의에 대한 정보를 모아 볼 수 있어야 한다.


**축적성**: 학기가 지남에 따라 이전 강의에 대한 정보가 지속적으로 축적, 수정, 보완되어야 한다.


**접근성**: 강의에 대한 질문/답변/토론이 누구에게나 용이해야 한다.


 통합성을 충족시키기 위해서, 여러 창구에서 올라오는 게시글에 대한 Feed service를 구현해야 한다. 이를 실현시키기 위해서는 Web Crawler를 이용해야 한다. Crawler를 이용하면 지정된 웹페이지의 변경사항을 자동으로 감지하여 이를 사용자에게 알릴 수 있어야 한다.


 또, 강의에 대한 정보는 공식적인 webpage의 게시글 뿐만 아니라 다양한 경로로부터 업로드된다. 강의를 수강하고 있는 학생이나, 이전에 수강했던 학생이 수강에 도움이 되는 정보를 등록할 수도 있다. 이러한 Issue들도 Timeline과 같은 view를 제공하여 사용자가 쉽게 알아볼 수 있도록 한다. Shared Calendar를 이용하여 사용자가 수강하고 있는 강의의 일정을 한 눈에 알아보도록 한다.


 또한, email service 등을 이용하여 사용자에게 적극적으로 알림을 줄 수 있도록 해야 한다. 이러한 기능들을 지원하기 위해선 관련 library와 program을 여럿 사용하여 효율성을 높인다.


 축적성을 충족시키기 위해서, 사용자들이 모두 수정할 수 있으며 revision를 관리할 수 있는 page가 필요하다. 강의에 대한 정보는 일정, 공지, 질문/답변 등 즉각적인 정보들도 있지만, 교과목에 대한 전반적인 내용이나 과제, 시험에 도움이 되는 정보 등 누적되는 정보들도 있으므로 이들을 나누어 전자를 Issue, 후자를 Wiki의 형태로 관리한다.


 Issue가 기존의 정보들인 Wiki를 간편하게 검색하고 참조할 수 있도록 하여 축적된 정보가 지속적으로 이용되고 갱신이 되도록 한다.


 접근성을 충족시키기 위해서, 새로운 정보, 질문, 토론, 소식의 업로드는 모두 Issue tracker의 형태로 관리한다. 정보의 불평등을 해소하기 위해 글 작성/열람 권한이나 공개 범위 등은 최대한으로 설정한다.


## 2.3. 보고서의 구성

  본 보고서는 이번 프로젝트인 웹 서비스의 web framework로  채택한 ruby-on-rais에 대해 설명하고, front-end script 등의 프로젝트 개발 환경에 대해 설명한다. 이후 웹 서비스의 모듈화된 기능에 대한 접근 방법과 자세한 specification을 제공하고, 최종적으로 구현한 내용에 대해 설명한다.



# 3. Background Study

## 3.1. 관련 프레임워크 장단점 분석

### 3.1.1 web framework

#### Rails(Ruby on Rails)

Ruby를 기반으로 하는 full-stack web application framework이다. Architectural pattern으로 MVC pattern을 사용하며, Agile 개발에 최적화되어 있다. 코드의 간결화와 빠른 개발을 위한 다양한 helper와 active record를 이용한 자동화된 db 관리 체계 등이 주요한 장점이다. 단점으로는 scalability Issue가 있다.


#### Django

Python을 기반으로 하는 web application framework로, Rails와 유사한 역할과 기능을 갖추고 있다. Rails에 비해 자동화를 덜 강조하여 customizing이 용이하며, explicit language를 지향하는 python의 성격을 따르기 때문에 learning curve가 비교적 적고 가독성이 좋다는 장점이 있다.


#### Node.js

JS를 기반으로 하는 server side framework로, JS를 이용하여 간결하고 빠른 개발이 가능하며 단일 스레드, event driven 구조를 택하고 있어 scalability가 우수하다는 장점이 있다. 단점으로는 web application에 국한되지 않은 범용적인 framework이기 때문에 web application을 개발하기 위해 많은 부분을 직접 설계하고 구현해야 한다는 점을 들 수 있다.


### 3.1.2 javascript framework 

#### AngularJS

Google에서 개발한 javascript framework로 MVVM architecture를 채택하고 있다. Model과 Controller를 정의하고 two-way databinding을 통해 동적인 웹페이지를 간편하게 만들어낼 수 있다. 하지만 동적인 요소가 많아질 경우 rendering에 필요한 resource가 증가하여 렌더링 속도가 저하된다는 문제점이 있다.


#### React JS

Facebook에서 개발한 view renderer이다. JSX를 이용해 view를 구성하며, virtual dom 방식을 사용하여 변경된 부분만을 새로 rendering하기 때문에 AngularJS에 비해 rendering 속도가 우수하다. 다만 AngularJS에 비해 최근에 개발되었기 때문에 비교적 support가 적고 community가 작다는 단점이 있다.


### 3.1.3 frontend framework

#### Bootstrap

Facebook에서 개발한 반응형 frontend framework이다. 가장 범용적으로 사용되는 framework 중 하나로 웹 상에서 다양한 theme를 구할 수 있다는 장점이 있으며, documentation이 잘 이루어져있다. 하지만 디자인이 비교적 단조롭고, class를 지나치게 많이 쓰기 때문에 css 수정이 번거롭다는 단점이 있다.


#### Foundation 6

Pixel을 사용하는 다른 framework와는 달리 REM을 사용하여 반응형 디자인에 보다 용이하다. Mobile 웹에 대한 지원이 잘 이루어져 있고 customizing이 용이하다.


#### Semantic UI 

Documentation이 잘 이루어져있으며, Bootstrap과는 달리 명료한 class name을 사용하여 가독성이 우수하다. 다만 JS plugin에 버그가 많고 기기별 최적화가 잘 이루어지지 않았다는 단점이 있다.


## 3.2.  프로젝트 개발환경

본 서비스는 serverside framework로 Rails 웹 프레임워크를 사용하며, 개발 언어로 ruby를 사용한다. Frontend script로는 javascript의 차기 표준인 ES6를 사용하며, 이와 함께 JQuery와 ReactJS를 사용한다. Frontend framework로는 Semantic UI를 사용한다. 물리 서버로는 현재 ubuntu linux 또는 osx를 이용하여 개발을 진행하고 있으며, launching용 서버로는 linux를 사용할 계획이다. 서버 소프트웨어의 경우 개발용으로 WEBrick을 사용하고 있으며, launching용으로 사용할 서버 소프트웨어는 추후 논의를 통해 정할 계획이다.  

버전 정보를 포함한 구체적인 개발환경은 다음과 같다. 


- Ubuntu LTS 14.04

- OSX Yosemite 10.10.5

- Rails 4.2.4

- Ruby 2.2.3p173

- ES6

- JQuery (latest version)

- ReactJS

- semantic-ui-sass



# 4. Goal/Problem & Requirements

## 4.1. 프로젝트의 목적

  해당 프로젝트는 상기한 통합성, 축적성, 접근성을 만족하는 ruby-on-rails 기반 웹 서비스를 구현하는 것을 목적으로 한다. 사용자는 웹을 통해 서비스에 접근할 수 있으며, 계정을 등록할 수 있고, 수강하는 강의를 구독하여 정보를 교환할 수 있으며, calendar를 통해 강의 관련 scheduling을 할 수 있어야 한다.


## 4.2. 프로젝트 요구사항

### 4.2.1. User

- course를 subscribe/unsubscribe 할 수 있고, 이에 따라 course의 정보를 받아 볼 수 있다.

- 해당 course에 대한 issue가 자동으로 feed 되며 calendar를 통해 일정을 확인할 수 있다.

- issue와 comment, wiki page를 read/create/edit 할 수 있다.

- user의 profile을 수정할 수 있다.


### 4.2.2. Access Control

- issue의 read/create/modify/delete 권한은 모든 user에게 부여된다.

- comment의 read/create 권한은 모든 user에게 부여된다.

- comment의 modify/delete 권한은 해당 comment를 작성한 user에게만 부여된다. 

- course의 read/create/modify/delete 권한은 모든 user에게 부여된다.

- wiki page의 read/create/modify 권한은 모든 user에게 부여된다.

- 특정 course에 종속된 wiki page가 아닌 경우, delete 권한은 모든 user에게 부여된다.

- 특정 course에 종속된 wiki page의 경우, 삭제될 수 없다.


### 4.2.3. Courses

- user가 subscribe/unsubscribe 할 수 있다.

- user가 접근할 수 있는 course 별 issue tracker와 wiki page를 제공한다.

- user가 매 학기 새로 생성하며, 이 때 이전에 있었던 강의와 연동하여 wiki page를 하나로 갖도록 한다.


### 4.2.4. Wiki

- course에 종속되지 않았다면 user가 원하는 wiki page를 read/create/modify/delete 할 수 있다.

- 수정 내역은 저장되어 revision 할 수 있다. 

- Markdown을 비롯한 rich text 기능들을 제공한다.

- 한 wiki page에서 다른 wki page나 issue를 간편하게 링크할 수 있도록 한다.

- redirect 기능과 목차 기능, 미리 보기 등을 지원한다.


### 4.2.5. Issue

- course subscriber가 질문/토론 등을 issue의 형태로 등록할 수 있고, issue를 subscribe/unsubscribe할 수 있다.

- 각 issue별로 기한을 등록할 수 있으며, 기한 있는 issue는 모든 subscriber의 calendar에 자동으로 등록된다.

- 모든 issue는 comment 들을 가지며, 이슈를 등록할 때 작성한 text body는 그 issue의 첫 comment로 등록된다.

- course issue와 같은 방식으로 관리되는 개인 issue를 등록할 수 있다.


### 4.2.6. Main Issue Feed

- user가 구독한 강의 혹은 개인 이슈를 모아서 보여준다.

- course 및 개인 issue의 filtering을 지원한다.


### 4.2.7. User Issue Feed

- user가 구독한 이슈 혹은 개인 이슈를 모아서 보여준다.

- course 및 개인 issue의 filtering을 지원한다.


### 4.2.8. Issue Tracker

- issue를 tagging 하여 효율적으로 관리, 참조할 수 있다.

- issue 안에 다른 issue나 wiki page 내용을 간편하게 linking 할 수 있다.

- course에 등록된 web page를 crawling하여 새 정보를 실시간으로 이슈화한 후 등록한다.


### 4.2.9. Calendar

- personal/course 별 일정을 한꺼번에 혹은 개별로 확인하고 관리할 수 있다.

- 기한이 있는 강의 issue를 자동적으로 모든 subscriber의 일정에 추가한다.


### 4.2.10. Integrated Search

- 모든 페이지에서 wiki page와 course를 통합적으로 검색할 수 있다.


### 4.2.11 Capacity & Scalability

- 100명 이하의 동시 접속을 잘 처리하며 서버가 안정적이어야 한다.

- 문서의 동시 편집과 같은 race condition을 잘 처리한다.


# 5. Approach

## 5.1.    User

 User 가입, sign in/out, session 관리, email confirm과 User 프로필, User 프로필 페이지, subscribe list, 작성 issue list 등을 각각 2개의 controller로 나누어 모듈화하여 관리한다. 가입, 로그인 등은 rails의 library인 device를 상속하여 사용한다.


## 5.2.    Calendar

 User의 subscribe list의 course들의 issue list로부터 일정 정보를 받아와 visualize한다. 이때, course를 toggle하여 필요한 일정만 볼 수 있도록 할 때, 새로 고침 없이 rendering할 수 있도록 react를 이용한다.


## 5.3.    Issue

 Issue는 각 Course 별로 딸려있는 Issue tracker에 종속되고, subscribe하고 있는 User들의 Feed에 추가되도록 MVC pattern을 구성한다. Server에서 Issue의 생성과 due 임박을 감시하여 Issue의 feed를 User가 service를 켜지 않은 상태에서도 email이나 mobile application 등을 통해 notify 할 수 있도록 한다.


 Issue의 작성 시 view에서 마지막으로 render하기 전에 markdown rendering과 latex equation rendering 등의 rich text와 Wiki로 쉽게 링크를 할 수 있도록 하는 문법 등을 지원하도록 pre-processing한다.


## 5.4.    Wiki

 Wiki는 다른 모듈과의 호환성을 위해 직접 engine을 구현하여 사용한다. Engine의 실제 구현은 rails의 Rest API와 markdown renderer gem을 수정, 이용한다. Wiki page이 동시 수정을 막는다.


## 5.5.    Integrated Search

 User의 접근 기록과 다른 user들의 접근 기록을 이용하여 자동 완성 기능을 보완한다.


## 5.6. Capacity & Scalability

 수많은 동시 접속자를 수용할 때, '클라우드'는 유연하고 비용이 저렴한 IT리소스에 대한 빠른 액세스를 제공한다. 좋은 클라우드 컴퓨팅 서비스를 사용하면 수용성 문제를 해결할 수 있을 뿐만 아니라, 규모의 변화에 자동으로 대응할 수 있다.


# 6. Project Architecture

  본 프로젝트에서는 Ruby-on-Rails의 특성인 MVC architecture에 따라 프로젝트의 architecture를 Model, View, Controler의 세 단위로 모듈화 한다. 6. 에서는 이 Model-View-Controller Architecture와 그 세부사항에 대해 설명할 것이다.


## 6.1. MVC Architecture

 MVC Architecture는 front-end의 user interface와 back-end의 business logic을 모듈화하여 확장성, 정비성이 좋은 구조를 설계할 수 있다. Ruby-on-Rails는 기본적으로 MVC architecture로 구성되어 있다.


 Model은 application의 모든 data와 data를 다루는 규칙을 규정하며, View는 User interface element를 표현하고, Controller는 Model(business logic)과 View(user interface)를 어떻게 연결하는지 규정하는데, 웹 브라우저의 요청을 받아 Model의 data를 조회한 후 View의 spec에 따라 필요한 data를 넘겨주거나 View로부터 받아온 form에 맞게 Model의 data를 갱신하는 역할을 한다.


 MVC는 제록스 팰러앨토 연구소에서 스몰토크 관련 일을 하던 Trygve Reenskaug이 1979년 최초로 소개했다. 관련 구현은 영향력있는 논문인 《스몰토크-80에서의 애플리케이션 프로그래밍: 모델-뷰-컨트롤러를 사용하는 방법》에서 깊이 있게 설명되었다.


 MVC는 여러 파생 패턴을 가지고 있다; 그 중 (마이크로소프트가 사용했기 때문에) 가장 널리 알려진 것은 1990년대 초기부터 등장하기 시작한 모델 뷰 프리젠터 패턴이다. 이 패턴은 MVC의 진화된 모습을 목표로 설계되었다. 그러나 모델-뷰-컨트롤러는 여전히 매우 널리 사용되고 있다.


 2002년 11월 W3C는 미래의 웹 애플리케이션에 사용될 X폼즈(XForms) 아키텍처에 MVC 구조가 포함되도록 투표하여 가결하였다. 이 규격은 XHTML 2.0 규격에 바로 통합될 것이다. 현재 20개가 넘는 업체가 애플리케이션 스텍에 MVC가 통합된 X폼즈 프레임워크를 지원하고 있다. - wikipedia/MVC


## 6.2. Model-View-Controller Architecture Diagram

![MVC architecture diagram](https://github.com/RaySuhyunLee/SNUCMS-Plus/raw/mockup_images/MVC%20arcitecture.png)

  위의 diagram은 위에서 아래로 각각 간략화한 VIew - Controller - Model 들의 내용과 그 관계를 나타낸다.


- Model - Controller connection은 Rails built-in API를 통해 이루어진다.

- Controller - Ciew connection은 Rest API를 통해 이루어진다.

- Server - Client data transfer는 JSON on HTTP를 통해 이루어진다.


## 6.3. Controller Composition

  MVC Architecture에서 서비스는 view를 통해 요청을 받은 후 독립된 controller의 동작을 통해 요청된 작업을 수행한다. 6.3.에서는 controller 각각의 구성과 그 역할을 설명한다.


### 6.3.1. Account, User controller

![account, user controller](https://github.com/RaySuhyunLee/SNUCMS-Plus/raw/mockup_images/Account_User.png)


Account Controller는 계정을 관리하는 controller로, sign-in, sign-up 등의 view에서 요청을 받아 user model의 정보를 확인, 생성, 수정한다. Action으로는 sessions/new, sessions/create, sessions/destroy, accounts/registreations/cancel, accounts/registreations/create, accounts/registreations/new, accounts/registreations/edit, accounts/registreations/update, accounts/registreations/destroy 등이 있다.


User Controller는 사용자 정보를 관리하는 controller로, user personal, config 등의 view에서 요청을 받아 user, course, issue model의 정보를 확인, 생성, 수정한다. Action으로는 index, subscribe_list, issue_list 등이 있다.


### 6.3.2. Home controller

![home controller](https://github.com/RaySuhyunLee/SNUCMS-Plus/raw/mockup_images/Home.png)


Home Controller는 home view에 대응하는 controller로, home view에서 요청을 받아 user, course model의 정보를 확인, 생성, 수정한다. Action으로는 index, timeline, calendar 등이 있다.


### 6.3.3. Course Controller

![course controller](https://github.com/RaySuhyunLee/SNUCMS-Plus/raw/mockup_images/Course.png)


Course Controller는 강의를 관리하는 controller로, course view에서 요청을 받아 course model의 정보를 확인, 생성, 수정한다. Action으로는 show, create, delete, update, subscribe, new edit 등이 있다.


### 6.3.4. Issue, Comment Controller

![issue comment controller](https://github.com/RaySuhyunLee/SNUCMS-Plus/raw/mockup_images/Issue_Comment.png)


Issue Controller는 issue를 관리하는 controller로, board, issue 등의 view에서 요청을 받아 issue model의 정보를 확인, 생성, 수정한다. Action으로는 show, create, delete, update, subscribe, new, index 등이 있다.

Comment Controller는 issue에 종속되는 comment를 관리하는 controller로, issue 등의 view에서 요청을 받아 comment model의 정보를 확인, 생성, 수정한다. Action으로는 create, delete, update 등이 있다.


### 6.3.5. Wiki Controller

![wiki controller](https://github.com/RaySuhyunLee/SNUCMS-Plus/raw/mockup_images/Wiki.png)


Wiki Controller는 wiki page를 관리하는 controller로, wiki 등의 view에서 요청을 받아 wiki model의 정보를 확인, 생성, 수정한다. Action으로는 show, create, delete, update, new, edit 등이 있다.

#### Race Condition Handling

복수의 사용자가 동시에 위키 페이지를 수정할 경우 race condition이 발생할 수 있다. 이 경우 수정 창에서 주기적으로 ajax request를 보내 해당 문서의 수정 여부를 확인하고, 작성 도중 글이 수정되었을 경우 사용자에게 이를 알리고 저장 버튼을 비활성화하여 race condition을 방지한다.


# 7. Implementation Spec

## 7.1.  Front-end User Interface

Front-end UI는 여러 개의 view 페이지로 구성되어 있다. 각각의 view에 대한 세부 사항은 다음과 같다.


### 7.1.1. Login Page

![Sign-in email page](https://github.com/RaySuhyunLee/SNUCMS-Plus/raw/mockup_images/Login%20Page%20(logout).png)

처음 접속하면 위와 같은 로그인 페이지가 뜬다. 로그인 페이지의 상단에는 계정 이메일을 입력할 수 있는 로그인 폼이 위치하고 본 서비스에 대한 설명 문서가 그 뒤를 따른다. 이메일을 입력하고 next 버튼을 누르면 아래의 password 입력 form이 나타난다.

![Sign-in password page](https://github.com/RaySuhyunLee/SNUCMS-Plus/raw/mockup_images/Login%20Page%20(login).png)

위와 같이 email을 입력하면 Account 정보를 조회한 뒤에 해당 계정이 존재할 경우 계정명과 함께 password 입력 창이 뜬다. Password를 입력하고 Next를 누르면 Main Page(7.1.3)로 이동한다. 해당 계정이 존재하지 않을 경우 Sign Up Page(7.1.3)으로 이동할 수 있다.


### 7.1.2. Sign Up Page

![Sign-up page](https://github.com/RaySuhyunLee/SNUCMS-Plus/raw/mockup_images/Login%20Page%20(sign%20up).png)

회원가입 창은 위와 같이 계정 정보를 입력할 수 있는 form으로 구성된다. 계정 생성에 필요한 정보를 입력하고 Done 버튼을 누르면 email verification을 거쳐 계정이 생성된다.



### 7.1.3. Main Page

![Main page](https://github.com/RaySuhyunLee/SNUCMS-Plus/raw/mockup_images/Main%20Page%20(timeline).png)

로그인 상태에서 접속할 수 있는 메인 view이다. 크게 Navication Bar와 Search Box, 그리고 구독하고 있는 과목들의 issue tracker로 구성되어 있다. issue tracker 위의 toggle button에 따라서 각 course에 해당하는 원형 아이콘을 누르면 해당 course의 issue를 filtering 하거나 course page로 이동할 수 있다. 이 issue tracker는 subscribe 중인 강의에 어떤 issue가 등록되었는지 알린다.


### 7.1.4. Calendar Page

![Calendar](https://github.com/RaySuhyunLee/SNUCMS-Plus/raw/mockup_images/Main%20Page%20(calendar).png)

메인 view에서 넘어올 수 있는 calendar view이다. 대부분의 페이지가 공통으로 갖는 Navigation Bar와 Search Box를 가지고 있으며, 구독하는 과목의 기한 있는 issue와 personal issue가 등록된 calendar를 보여준다. Main page와 마찬가지로 toggle button에 따라서 각 course에 해당하는 원형 아이콘을 누르면 해당 course의 issue를 filtering 하거나 course page로 이동할 수 있다.


### 7.1.5. User Page

![User page](https://github.com/RaySuhyunLee/SNUCMS-Plus/raw/mockup_images/User%20Page.png)

Navigation Bar의 user button을 통해 넘어올 수 있는 view이다. Navigation Bar와 Search Box를 가지고 있으며, 개인 정보와 개인 issue tracker를 보여준다. 이 개인 issue tracker는 자신이 관여한 issue의 변경사항과 comment, 자신이 작성한 coemment의 변경사항 등을 알린다.


### 7.1.6. Course Page

![Course page](https://github.com/RaySuhyunLee/SNUCMS-Plus/raw/mockup_images/Cource%20Page.png)

각 강의를 나타내는 원형 button을 누르거나, search bar를 통해 넘어올 수 있는 view이다. Navigation Bar와 Search Box를 가지고 있으며, 기본적인 강의 정보와 강의 별 issue tracker를 제공한다.


### 7.1.7. Issue board Page

![Issue board page](https://github.com/RaySuhyunLee/SNUCMS-Plus/raw/mockup_images/Issue%20Page%20(index).png)

각 강의 별 페이지에서 issue borad button을 눌러 넘어올 수 있는 view이다. Navigation Bar와 Search Box를 가지고 있으며, 강의와 관련된 issue를 모아 볼 수 있다. 년도와 학기를 선택하여 같은 강의의 이전 issue board로 이동할 수 있다.


### 7.1.8. Issue Page

![issue page](https://github.com/RaySuhyunLee/SNUCMS-Plus/raw/mockup_images/Issue%20Page%20(entry).png)

issue board에서 issue를 누르거나 issue tracker에서 issue를 눌러서 넘어올 수 있는 view이다. Navigation Bar와 Search Box를 가지고 있으며, 해당 issue의 기본적인 정보와 comment 들을 보여준다.

![comment page](https://github.com/RaySuhyunLee/SNUCMS-Plus/raw/mockup_images/Issue%20Page%20(comment).png)

같은 view의 아랫단 에는 새로운 comment를 추가할 수 있는 부분이 있다.


### 7.1.9. Wiki Main Page

![wiki main page](https://github.com/RaySuhyunLee/SNUCMS-Plus/raw/mockup_images/Wiki%20Page%20(main).png)

Navigation Bar를 눌러 넘어올 수 있는 view이다. Navigation Bar와 Search Box를 가지고 있으며, wiki의 정보와 사용법, 최근 수정된 wiki page 등을 보여준다.


### 7.1.10. Wiki Document Page

![wiki document page](https://github.com/RaySuhyunLee/SNUCMS-Plus/raw/mockup_images/Wiki%20Page%20(entry).png)

Search Box와 Wiki main page에서 넘어올 수 있는 view이다. Navigation Bar와 Search Box를 가지고 있으며, wiki 문서의 내용을 보여준다.


## 7.2. Controller Design Details

본 프레임워크는 REST API를 사용하며, Rails의 특성상 Controller의 각각의 함수(action)가 각각의 API에 대응된다. Controller별 API Spec은 다음과 같다.


### 7.2.1 AccountsController

| action | parameters | responses |

| --- | --- | --- |

| sessions/new | `nil` | html: sign in page

| sessions/create | `user_email` `user_password` | html: main page(signed in), session_token

| sessions/destroy | `session_token` | html: main page(with no session)

| accounts/registrations/cancel | `nil` | html: main page(with no session)

| accounts/registrations/create | `user_email` `user_password` `user_info` | html: main page(with no session)

| accounts/registrations/new | `nil` | html: sign up page

| accounts/registrations/edit | `nil`| html: account edit page

| accounts/registrations/update | `user_password` `user_info` | html: user index page

| accounts/registrations/destroy | `user_email` | html: main page


### 7.2.2 UserController

| action | parameters | responses |

| --- | --- | --- |

| index | `nil` | html: Render된 user/index 페이지의 View Resources

| subscribe_list | `nil` | json: 구독중인 이슈에 대한 변경사항 리스트

| issue_list | `nil` | json: 사용자가 생성 혹은 참여한 이슈 리스트



### 7.2.3 HomeController

| action | parameters | responses |

| --- | --- | --- |

| index | `nil` | html: Render된 main/index 페이지의 View Resources

| timeline | `nil` | json: 구독중인 강의에 대한 변경사항 리스트

| calendar | `nil` | json: 년/월별 이슈 듀데이트 리스트


### 7.2.4 CourseController

| action | parameters | responses | descriptions |

| --- | --- | --- | --- |

| show | `title` | html: Render된 course/show 페이지의 View Resources | 강의 메인 페이지

| create | `course_info` | json: action 성공 여부 | 강의 추가

| delete | `title` | json: action 성공 여부 | 강의 삭제

| update | `title` `course_info` | json: action 성공 여부 | 강의 정보 수정 

| subscribe | `title` | json: action 성공 여부 | 강의 구독 및 구독 해제

| new | `nil` | html: Render된 course/new 페이지의 View Resources | 강의 추가 페이지

| edit | `title` | html: Render된 course/edit 페이지의 View Resources | 강의 정보 수정 페이지


### 7.2.5 IssuesController

| action | parameters | responses | descriptions |

| --- | --- | --- | --- |

| show | `parent_type` `parent_name` `id` | html: Render된 issue/show 페이지의 View Resources | 이슈 페이지

| create | `parent_type` `parent_name` `issue_info` | json: action 성공 여부 | 이슈 추가

| delete | `parent_type` `parent_name` `id` | json: action 성공 여부 | 이슈 삭제

| update | `parent_type` `parent_name` `id` `issue_info` | json: action 성공 여부 | 이슈 수정  

| subscribe | `parent_type` `parent_name` `id` | json: action 성공 여부 | 이슈 구독 및 구독 해제 

| new | `parent_type` `parent_name` | html: Render된 issue/new 페이지의 View Resources | 이슈 추가 페이지

| index | `parent_type` `parent_name` | html: Render된 issues/index 페이지의 View Resources | 강의의 이슈 리스트 페이지



### 7.2.6 CommentsController

| action | parameters | responses | descriptions |

| --- | --- | --- | --- |

| create | `parent_type` `parent_title` `issue_id` `comment_info` | json: action 성공 여부 | comment 추가

| delete | `parent_type` `parent_title` `issue_id` `id` | json: action 성공 여부 | comment 삭제

| update | `parent_type` `parent_title` `issue_id` `id` `comment_info` | json: action 성공 여부 | comment 정보 수정


### 7.2.7 WikiController

| action | parameters | responses | descriptions |

| --- | --- | --- | --- |

| show | `title` `redirect` | html: Render된 wiki/show 페이지의 View Resources | 위키 페이지

| create | `title` `contents` | json: action 성공 여부 | 위키 추가

| delete | `title` | json: action 성공 여부 | 위키 삭제

| update | `title` `contents` | json: action 성공 여부 | 위키 수정 

| new | `title` | html: Render된 wiki/new 페이지의 View Resources | 위키 생성 페이지

| edit | `title` | html: Render된 wiki/edit 페이지의 View Resources | 위키 편집 페이지

| index | `nil` | html: Render된 wiki/index 페이지의 View Resources | 위키 메인 페이지

| empty | `title` | html: 빈 문서 알림 페이지


## 7.3. Model Schema

Rails에서는 DB Query를 직접 작성하는 대신 ActiveRecord 라는 방식을 이용하여 간접적으로 제어하며, 이는 Model이라는 Class로 추상화되어 존재한다. 따라서 여기서는 각 Model의 Schema를 설명하고자 한다.


### 7.3.1 User

| column | type | remarks

| --- | --- | --- |

| name | `string` |

| pass | `string` |

| picture | `string` | url of picture

| name | `string` |

| student_id | int | 학번

| school | | `belongs_to :school`

| college | `string` | 학부

| major | `string` | 학과

| follow_courses | `references :courses` |

| issues |  | `references :issues, as: :have_issue` (내가 작성한 이슈들)


### 7.3.2. Course

column | type | remarks

---|---|---

title | `string`

course_num | `string`

school | | `belongs_to :school`

professor | | `belongs_to :professor`

urls | | `references :urls`

issues | | `references :issues`

wiki | | `belongs_to :wiki`

past_course | `references :course` | 


### 7.3.3 Issue

column | type

--- | ---

title | `string`

comments | `references :comment` |

tag | `reference :tag`|

timestamp | 


### 7.3.4 Comment

column | type

--- | ---

contents | `text`

commenter | `reference :user` |

timestamp | 


### 7.3.5 IssueTag

column | type

--- | ---

tag | `string`


### 7.3.6 Wiki

column | type

--- | ---

title | `string`

contents | `text`


### 7.3.7 Professor

column | type | contents

--- | --- | ---

name | `string`

picture | `string` | url of picture


### 7.3.8 School

column | type

--- | ---

name | `string`


# 8. Result

## 8.0 Sign-in, Sign-up

![sign in capture](https://github.com/RaySuhyunLee/SNUCMS-Plus/raw/result_images/result_images/Sign_in.png)

Sign-in을 위한 홈 view를 구현하였으며, 자동 로그인을 설정해 놓으면 Main timelilne이 있는 main view로 바로 이동한다. 

![sign up capture](https://github.com/RaySuhyunLee/SNUCMS-Plus/raw/result_images/result_images/Sign_up.png)

Sign-in 전의 홈 view에서 가입 버튼을 누르면 가입 view로 넘어가고, 메일 확인을 거쳐 가입할 수 있다.


## 8.1 상단바

상단에 위치하는 navigation 바는 user가 로그인을 한 상태에서 접근할 수 있는 모든 view에 공통적으로 적용된다. 검색창을 통해 강의, 위키 및 이슈를 검색할 수 있으며, 우측의 버튼을 통해 Feed page, Calendar page, Course page, Wiki page로 이동하거나 logout할 수 있다.


## 8.2. Feed

![main capture](https://github.com/RaySuhyunLee/SNUCMS-Plus/raw/result_images/result_images/Timeline.png)

Feed page에서는 user가 구독한 모든 강좌에 대한 최근 Feed를 모아볼 수 있다. 더 보기 버튼을 누르면 더 많은 이슈 피드를 볼 수 있다.


## 8.3 Calendar

![calendar capture](https://github.com/RaySuhyunLee/SNUCMS-Plus/raw/result_images/result_images/Calendar.png)

상단 바의 Calendar 버튼을 통해 main calendar로 이동할 수 있다. 이 calendar에는 구독한 강좌의 모든 due 있는 issue가 보인다. 이 issue를 클릭하면 해당 issue로 이동한다.


## 8.4. Course

검색 창을 통해 접근할 수 있는 course view에서 해당 강의와 관련된 링크와 설명, 교수자 정보를 볼 수 있다.

![course capture](https://github.com/RaySuhyunLee/SNUCMS-Plus/raw/result_images/result_images/Course2.png)

Course를 생성하는 view에서는 강의 정보를 작성하고 교수자 이름으로 검색하여 추가할 수 있다.


## 8.5.    Issue

![issues capture](https://github.com/RaySuhyunLee/SNUCMS-Plus/raw/result_images/result_images/Issue%20board.png)

Course view에서 이슈 버튼을 통해 해당 강의의 issue tracker에 접근할 수 있다. 이 view에서는 해당 강의의 issue 들을 모아볼 수 있으며, 각 issue의 tag를 확인할 수 있고, tags dropdown을 통해 tag로 issue 들을 filtering 할 수 있다.

![ussye capture](https://github.com/RaySuhyunLee/SNUCMS-Plus/raw/result_images/result_images/Issue.png)

이슈를 선택하여 해당 issue view로 접근할 수 있다. 각각의 Issue는 하나의 이슈 제목과 여러 개의 comment로 구성된다. Issue due와 Tag가 보이며, 해당 tag를 통해서도 tag로 filtering 한 issue tracker view로 이동할 수 있다.


Issue 생성 창에서는 제목과 due date, tag, 그리고 해당 issue의 첫 comment를 설정할 수 있다.


## 8.6.    Wiki

![wiki page capture](https://github.com/RaySuhyunLee/SNUCMS-Plus/raw/result_images/result_images/Wiki%20page.png)

여타 위키 엔진과 유사한 Wiki 기능을 제공한다. Wiki 문서를 생성, 수정, 삭제할 수 있으며, 리비전 관리를 지원하며 이전 버전으로의 복구가 가능하다. 위키 문서는 LaTeX 수식과 Markdown을 지원하고, 위키 방식의 링크와 넘어온 문서 표시, redirect, 목차, 문서 간 계층 등 위키 엔진의 필수 기능들을 지원한다. 또한 강좌가 생성될 경우 해당 강좌에 대한 위키 문서가 자동으로 생성되며, 해당 문서는 강좌와 함께 생성되고 삭제된다.


# 9. Division & Assignment of Work

| part | assignee |

| --- | --- |

| Account, Main 구현 |  이수현 

| User, Issue 구현 | 이산하

| Course 구현 | 이수현

| Wiki 구현 | 김형모

| Calendar 구현 | 이산하



# 10. Conclusion

Implementation specification에 명시된 구현 방식 대로 web service의 기능들을 구현하였다. 아직 일부 미흡한 점이 있으나, 이후 추가적인 개선을 통하여 공식적인 강의 관리 tool로 널리 사용되었으면 하는 바람이다.


# [Appendix1] Library

source 'https://rubygems.org'


# [Appendix2] 사용설명서



\# Bundle edge Rails instead: gem 'rails', github: 'rails/rails'  

gem 'rails', '4.2.4'  

\# Use sqlite3 as the database for Active Record  

gem 'sqlite3'  

\# Use SCSS for stylesheets  

gem 'sass-rails', '~> 5.0'  

\# Use Uglifier as compressor for JavaScript assets  

gem 'uglifier', '>= 1.3.0'  

\# Use CoffeeScript for .coffee assets and views  

gem 'coffee-rails', '~> 4.1.0'  

\# See https://github.com/rails/execjs#readme for more supported runtimes  

gem 'therubyracer'  


\# Use jquery as the JavaScript library  

gem 'jquery-rails'  

\# Turbolinks makes following links in your web application faster. Read more: https://github.com/rails/turbolinks  

\#gem 'turbolinks'  

\# Build JSON APIs with ease. Read more: https://github.com/rails/jbuilder  

gem 'jbuilder', '~> 2.0'  

\# bundle exec rake doc:rails generates the API under doc/api.  

gem 'sdoc', '~> 0.4.0', group: :doc  


\# Use ActiveModel has_secure_password  

\# gem 'bcrypt', '~> 3.1.7'  


\# Use Unicorn as the app server  

\# gem 'unicorn'  

\#  

\# User Authentication  

gem 'devise'  


\# Semantic ui assets  

gem 'semantic-ui-sass', github: 'doabit/semantic-ui-sass'  


\# Markdown plugin  

gem 'redcarpet'  


\# Syntax highlighter  

gem 'rouge', '~> 1.10', '>= 1.10.1'  


\# Revision management  

gem 'paper_trail'  


\# for ES6 transcompilation  

gem 'sprockets', '>=3.0.0.beta'  

gem 'sprockets-es6'  


\# reactJS  

gem 'react-rails', '~> 1.6.0'  


\# Use Capistrano for deployment  

\# gem 'capistrano-rails', group: :development  


group :development, :test do  

  \# Call 'byebug' anywhere in the code to stop execution and get a debugger console  

  gem 'byebug'  

end  


group :development do  

  \# Access an IRB console on exception pages or by using <%= console %> in views  

  gem 'web-console', '~> 2.0'  


  \# Spring speeds up development by keeping your application running in the background. Read more: https://github.com/rails/spring  

  gem 'spring'  

end  


\# datepicker plugtin  

source 'https://rails-assets.org' do  

  gem 'rails-assets-datetimepicker'  

end  


\# pagination plugin  

gem 'will_paginate'  


\# calendar plugin  

gem "simple_calendar", "~> 2.0"  



# [Appendix2] User Manual

## Sign in view

Id input, Password input: Id와 password를 입력받음

로그인 button: 로그인

가입 button: sign-up page로 이동

Remember me checkbox: check할 시 재방문했을 때 자동 로그인

비밀번호를 잊으셨나요? link: 비밀번호 문의 view로 이동


## Sign up view

Email, Password, Password confimnation input: 해당 내용을 입력 받음. 필수 입력 요소이므로, 입력하지 않았을 때 가입할 수 없음.

이름, 학번, 학교, 전공 input: 해당 내용을 입력받음.


## 상단바

상단에 위치하는 navigation 바는 user가 로그인을 한 상태에서 접근할 수 있는 모든 view에 공통적으로 적용된다.

검색창: 강의, 위키 및 이슈를 검색할 수 있음.

우측 버튼(Feed): Feed page로 이동

우측 버튼(Calendar): Calendar page로 이동

우측 버튼(Course): Course page로 이동

우측 버튼(Wiki): Wiki page로 이동

우측 버튼(Logout): 로그아웃


## Feed

구독중인 강좌의 새로 올라온 이슈를 확인하여 강좌, 혹은 이슈로 이동할 수 있음.


## Calendar

Previous, Next button: 이전, 다음 월로 이동 가능

Dued issue label: 클릭 시 해당 issue show view로 이동


## Course

강좌 링크: 강좌와 관련된 링크를 작성하고 확인할 수 있음. 해당 링크들은 크롤링의 대상으로 자동으로 등록됨.

강좌 설명: 강좌 세부사항을 확인하거나 수정할 수 있음

이슈 버튼: 해당 강좌의 모든 이슈 보기 페이지로 이동

위키 버튼: 해당 강좌의 위키로 이동

반달 버튼: 해당 강좌의 정보 수정 페이지로 이동


## Issue tracker

Tags dropdown: tag를 검색하여 선택할 수 있으며, 선택 시 해당 tag를 갖는 issue만 모아 보는 tracker view로 이동한다.

Issue table: 해당 강의의 issue 들이 보이며, 해당 issue를 클릭하여 issue show view로 이동할 수 있다.

## Issue

제목 수정 button: 제목을 수정할 수 있는 input 이 render 되며, 이후 저장 혹은 취소할 수 있다.

기한 수정 button: 기한을 수정할 수 있는 datetimepicker가 render 되며, 이후 저장 혹은 취소할 수 있다.

좋아요 button: 해당 issue를 구독하고 취소할 수 있다.

comment 수정, 삭제 button: 해당 comment를 수정 혹은 삭제할 수 있다.

comments input: 새 comment 내용을 작성할 수 있다.

작성하기 button: 작성된 comment 내용을 저장할 수 있다.

돌아가기, 이슈 삭제 button: issue tracker view로 이동하거나 해당 issue를 삭제할 수 있다.


## Wiki Main

최근 변경된 문서 button: 최근 변경된 문서가 modified_at을 기준으로 render 된다.

모든 문서 button: 모든 문서가 render 된다.


## Wiki Document

해당 위키 문서를 볼 수 있음

편집 버튼: 해당 위키 문서를 편집할 수 있음

역사 버튼: 해당 위키 문서의 리비전 페이지로 이동
삭제 버튼: 해당 위키 문서 삭제