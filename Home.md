
<img src = "eat-da.jpg" width="1000px">


##  프로젝트 소개


**잇다(EAT-DA)** 는 집밥을 매개로 자취생과 주부를 연결하는 웹 플랫폼입니다.

편의점·배달 음식에 의존하는 자취생의 식사 문제에서 출발해

지역 내 이웃 간의 자연스러운 연결을 목표로 기획되었습니다.


## 프로젝트 기간

**2026.01.14~2026.02.12 ( 수업일수 20일, 휴강일 2일, 주말 8일 포함 , 총 30일)**

## 팀원 소개

| [김지유](https://github.com/jiyou228) | [장유석](https://github.com/nnjys99) |
| :---: | :---: |
| <img src="https://avatars.githubusercontent.com/u/92305322?v=4" width="200"/> | <img src="https://avatars.githubusercontent.com/u/225927416?v=4" width="200"/> |
| **PM** | **발표** |
| **메인 페이지/장바구니/<br>위시리스트/구매 페이지**  | **로그인&회원가입/<br>리뷰 페이지/서비스 소개**  |
| [박지은](https://github.com/zinapark) | [이유진]() |
| <img src="https://avatars.githubusercontent.com/u/226252328?v=4" width="200"/> | <img src="https://avatars.githubusercontent.com/u/226252773?v=4" width="200"/> |
| **PL** | **서기** |
| **디자인 총괄<br>반찬 목록&상세**  | **판매자 반찬등록&관리<br>/구매자&판매자 마이페이지** |


## 회의 기록

### 데일리 스크럼

#### 1월

| 일 | 월 | 화 | 수 | 목 | 금 | 토 |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|     |     |     |     |  1  |  2  |  3  |
|  4  |  5  |  6  |  7  |  8  |  9  | 10  |
| 11  | 12  | 13  | [14](01.14-데일리-스크럼) | [15](01.15-데일리-스크럼) | [16](01.16-데일리-스크럼) | 17  |
| 18  | [19](01.19-데일리-스크럼) | [20](01.20-데일리-스크럼) | [21](01.21-데일리-스크럼) | [22](01.22-데일리-스크럼) | [23](01.23-데일리-스크럼) | 24  |
| 25  | [26](01.26-데일리-스크럼) | [27](01.27-데일리-스크럼) | [28](01.28-데일리-스크럼) | [29](01.29-데일리-스크럼) | [30](01.30-데일리-스크럼) | 31  |

#### 2월

| 일 | 월 | 화 | 수 | 목 | 금 | 토 |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|  1  | [2](02.02-데일리-스크럼) | [3](02.03-데일리-스크럼) | [4](02.04-데일리-스크럼) | [5](02.05-데일리-스크럼) | [6](02.06-데일리-스크럼) |  7  |
|  8  | [9](02.09-데일리-스크럼) | [10](02.10-데일리-스크럼) | [11](02.11-데일리-스크럼) | [12](02.12-데일리-스크럼) | 13  | 14  |
| 15  | 16  | 17  | 18  | 19  | 20  | 21  |
| 22  | 23  | 24  | 25  | 26  | 27  | 28  |

### 주간 스프린트 회고

|              1주차              |              2주차              |
| :-----------------------------: | :-----------------------------: |
| [1월 14일 - 1월 17일](Week1-스프린트) | [1월 18일 - 1월 24일](Week2-스프린트) |

|              3주차              |              4주차              |
| :-----------------------------: | :-----------------------------: |
| [1월 25일 - 1월 31일](Week3-스프린트) | [2월 1일 - 2월 7일](Week4-스프린트) |

|              5주차              |
| :-----------------------------: |
| [2월 8일 - 2월 12일](Week5-스프린트) |

## 페이지 구조

```
MAIN (/)
 ├─ 홈 (/home)
 ├─ 로그인 (/login)
 ├─ 회원가입 (/signup)
 ├─ 계정 관리 (/account)
 ├─ 반찬 목록 (/products)
 │    └─ 반찬 상세 (/products/[productId])
 │         └─ 리뷰 (/review)
 │              ├─ 리뷰 작성 (/review/write)
 │              └─ 리뷰 수정 (/review/edit)
 │
 ├─ 주부(판매자) 목록 (/sellers)
 │    └─ 판매자 상세 (/sellers/[sellerId])
 │
 ├─ 장바구니 (/cart)
 │    └─ 구매 페이지 (/checkout)
 │         └─ 구매 완료 (/checkout/complete)
 │
 ├─ 찜 목록 (/wishlist)
 │
 ├─ 검색 (/search)
 │
 ├─ 어바웃 (/about)
 │
 └─ 마이페이지 (/mypage)
      ├─ 구매한 반찬 목록 (/mypage/purchases)
      │    └─ 구매 상세 (/mypage/purchases/[id])
      │         └─ 주문 상태 조회 (/mypage/purchases/[id]/complete)
      ├─ 구독권 (/mypage/subscription)
      ├─ 주문 내역 관리 (/mypage/orders)
      ├─ 본인 인증 (/mypage/verify)
      ├─ 공유주방 지도 (/mypage/map)
      ├─ 고객센터 (/mypage/support)
      └─ (판매자) 나의 반찬 관리 (/mypage/banchan)
           ├─ 반찬 등록 (/mypage/banchan/new)
           └─ 반찬 수정 (/mypage/banchan/[id]/edit)

```


## 필수 요구사항

- 로그인 & 회원가입 / 역할선택(판매/구매자)
- 반찬 리스트 / 상세
- 주부 리스트
- 주부 : 공유 주방 예약 기능
- 맛보기 구매 / 구독기능
- 주문 / 픽업 상태
- 리뷰 / 티어

## 🛠 기술 스택

| 구분 | 내용 |
| :--: | :-- |
| **UI / Styling** | <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" /> <img src="https://img.shields.io/badge/PostCSS-DD3A0A?style=for-the-badge&logo=postcss&logoColor=white" /> |
| **프론트엔드** | <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" /> <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" /> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" /> |
| **상태 관리** | <img src="https://img.shields.io/badge/Zustand-433E38?style=for-the-badge&logo=react&logoColor=white" /> <img src="https://img.shields.io/badge/Zustand_Persist-7C3AED?style=for-the-badge&logo=react&logoColor=white" /> |
| **개발 도구** | <img src="https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white" /> |
| **배포** | <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" /> |
                                                                              
