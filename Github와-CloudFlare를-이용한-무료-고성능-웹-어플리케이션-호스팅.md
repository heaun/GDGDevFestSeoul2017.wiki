# Intro
-옵니어스
-nodejs, python, gitupb에서 오픈소스 활동 많이 함. 
-How it feels to learn javascript in 2016? 
-서비스에 맞게 기술을 써야하는데, 아무렇게다 최신식의 기술을 사용하는 것은 좋지 않다. 
-어떤 웹서비스를 만드려고 하는지가 우선! 
 - 개인, 웹, api document, dashboard... 등이 있기 때문에 최선의 기술이 무엇인지.. 

## history of web
- html  
-- 구조적으로 문서를 작성하기 위한 마크업 언어.  
-- 1993

- css 
-- 1996 relase..
-- html과 같은 마크업 언어가 실제로 표현되는 방법을 기술하는 언어. 
- javascript
-- 1995년 릴리즈.. by Brendan Eich (10일만에 만들어짐..)
-- 웹 브라우저에서 실행되어 DOM을 핸들링하기 위한 목적으로 만들어진 언어. 
-- 1997년 ECMAScript 표준 첫 발표 
-- 2009년 Node.js 첫 릴리즈 (서버에서 돌아가는 JS)
-- 2015년 ES6,,, ES8까지 릴리즈.

-WAS :Web Application Server
-- 앱의 연산이 복잡해지면서 이를 클라이언트가 아닌 서버에서 수행
-- 1990년대 전자상거래 발전과 함께 일반화 
-- 1995년  php 첫 릴리즈
-- db와 함께 3-tier 웹 아키텍처 일반화.. e.g.) php, spring, rails, dj, flask... 

- Web Application
-- SPA(Single page Application)
-- 클라이언트 디바이스의 성능 향상과 함께 서버의 로드를 클라이언트에게 전과하여 서비스의 전체적인 성능 향상
-- API서버와 통신하여 데이터를 표현하는 역할을 수행
-- 2015년 PWA(Progressive Web Application) 발표
-- e.g.) angularjs, react.js, vue.js

## Process
pc <-> /server(아파치, 톰켓 등) <-> was (spring, 장고) <-> database

Web Application 
CDN : Content Delivery Network 
전세계 엣지로케이션을 가져서 사용자가 요청한 객체를 가까운 곳에서 하는 것으로 
DATA서버

## WHAT IS 'JAM STACK' : 기술 스택 
### Javascript : 모든 동적일 처리를 프론트엔드에서 자바스크립으로 
 - JS, VANILLA.JS
### Apis : 모든 서버단 처리는 재사용이 가능한 API로 추상화
 -- CUSTOM BUILT API, 3RD PARTY API
### Markup : 배포시 빌드 가능한 마크업 템플릿 엔진 사용. USING WRITE BLOG...
 -- (OPTIONAL) STATIC SITE GENERATOR (JEKYLL, HUGO, HEXO, GITBOOK ..)/ WEBPACK...
 -- 블로그, API 문서, 개인 및 회사 홈페이지 제작 목적으로 사용
 -- 컨텐츠와 스타일의 분리 : 템플릿 엔진 기반으로 미리 웹 사이트 레이아웃 구성 (MARKDOWN, JSON, YAML, )
 -- StaticGen.com : 오픈소스 랭킹 페이지... 

## WHY USE 'JAM STACK'?
 -- 1. Better Performance : CDN을 활용하여 컨텐츠 캐싱이 쉬움. 전세계 엣지를 통해 글로벌 확장 용이... 개인서버로하면 레이턴시가 많음. 
 -- 2. LOW COST : 운영을 위한 웹 서버가 불필요, 정적파일 (Static File) 호스팅 환경만 필요. 인력, 보안(client에는 중요한 정보가 있으면 안됨. )
3. 
4. 

## Best Practice of 'JAM STACK' Rules..
 -- 모든 프로젝트는 cdn에 업로드 
 -- 배포시 cnd캐시는 즉시 폐기
 -- 배포는 모든 변경 파일 업로드 완료시 적용 
 -- git으로 버전관리. 단일 표준 명령어로 어플리케이션 빌드 (e.g. npm install)
 -- Babel, post css webpack같은 모던 빌드 도구 활용하여 최신 js 문법 사용
 -- 빌드 자동화로 JAMStack 마크업 변경사항 실시간 확인  

# DEPLOYMENT
## GitHub pages + CloudFlare
-- Github
--- 사용자, 그룹, 프로젝트의 static web site 무료 호스팅 
--- github.io 도메인을 사용하여 https/ssl 지원 : custom 도메인을 사용할땐 ssl 사용 못함. 
--- jekyll 기반의 기본 템플릿 지원 
--- 저장서 1G제한, 월 100GB 대역폭 제공, 시간당 10개 빌드 
--- 빌드 필요한 경우 결과물 브랜치 보관 필요 
-- CloudFlare : CDN 업체 
--- 역방향 프록시(Reverse Proxy) 수행 : ngnix와 비슷함..
--- 무료로 전세계 cdn, ssl 인증서, ddos 방어 서비스 제공.. 
--- 개인 도메인을 소유하고 있어야 하며, 네임서버를 CloudFlare로 설정 필요. 

## Netlify : JAMStack 개념을 만듬 
-- GitHub / BitBucket / GitLab 계정 연동 및 쉬운 프로젝트 호스팅
-- 무료로 cdn, ssl, 지속적 배포(Continuous Deployment) 제공
-- 공식 api, cli 도구 제공 
-- 인프라 자동시 유용하게 사용 가능 
-- github commit -> netlify 연동-> 자동 배포 

## AWS S3 + CloudFront
-- AWS Object Storage.. 단순 컨텐츠 서버 
-- s3 : web publicing 하는 것.. 지역에 묶여 있음.. 따라서 서울에서만 
-- cdn 글로벌로 할 수 있음
-- router : 도메인 관리 

# DEMO
### HUGO를 이용해서 GITHUB PAGE, NETLIFY를 이용하여 호스팅 2가지 제공 
### https://github.com/posquit0/identity-web
### http://gdg.posquit0.com/
- GITHUB : CNAME 설정
- CloudFlaare : CNAME 설정하면 CDN활용 가능 
-- Crpyto : ssl인증서 사용 가능 

## CICD를 구축하기 위해서 많이 노력하지만 netlify는 다 지원함. 

#SUMMARY
### 서비스 목적에 맞는 웹 기술 스택을 사용하자. 
 - API문서 : STATIC GEN
 - 회사홈페이지 : 
(검색엔진 노출을 하려면 서버사이드 렌더링이 필요한데, 웹브라우저에서 렌더링 하는 기술을 사용하면 안됨. 
 REACT인경우에는 서버사이드 랜더링 빌드를 해야해서 글로벌화 해야해서 안좋음..


#QNA
### 경우의 수를 줄여나가자 
 - 1.어떤 기술이 오래갈까..  롱텀, 유용하게 사용하기.. 