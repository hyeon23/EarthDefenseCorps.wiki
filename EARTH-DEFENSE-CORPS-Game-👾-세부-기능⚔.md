## INDEX 
> - [로그인 / 회원가입 Scene](https://github.com/hyeon23/EarthDefenseCorps/wiki/EARTH-DEFENSE-CORPS-Game-%F0%9F%91%BE-%EC%84%B8%EB%B6%80-%EA%B8%B0%EB%8A%A5%E2%9A%94#-%EB%A1%9C%EA%B7%B8%EC%9D%B8-scene)
> - [로딩 Scene](https://github.com/hyeon23/EarthDefenseCorps/wiki/EARTH-DEFENSE-CORPS-Game-%F0%9F%91%BE-%EC%84%B8%EB%B6%80-%EA%B8%B0%EB%8A%A5%E2%9A%94#-%EB%A1%9C%EB%94%A9-scene)
> - [메뉴 Scene](https://github.com/hyeon23/EarthDefenseCorps/wiki/EARTH-DEFENSE-CORPS-Game-%F0%9F%91%BE-%EC%84%B8%EB%B6%80-%EA%B8%B0%EB%8A%A5%E2%9A%94#%EB%A9%94%EB%89%B4-scene) 
> - [-전투 TAB](https://github.com/hyeon23/EarthDefenseCorps/wiki/EARTH-DEFENSE-CORPS-Game-%F0%9F%91%BE-%EC%84%B8%EB%B6%80-%EA%B8%B0%EB%8A%A5%E2%9A%94#-%EC%A0%84%ED%88%AC-tab) 
> - [-상점 TAB](https://github.com/hyeon23/EarthDefenseCorps/wiki/EARTH-DEFENSE-CORPS-Game-%F0%9F%91%BE-%EC%84%B8%EB%B6%80-%EA%B8%B0%EB%8A%A5%E2%9A%94#-%EC%83%81%EC%A0%90-tab) 
> - [-장비 TAB](https://github.com/hyeon23/EarthDefenseCorps/wiki/EARTH-DEFENSE-CORPS-Game-%F0%9F%91%BE-%EC%84%B8%EB%B6%80-%EA%B8%B0%EB%8A%A5%E2%9A%94#-%EC%9E%A5%EB%B9%84-tab)
> - [인 게임 Scene](https://github.com/hyeon23/EarthDefenseCorps/wiki/EARTH-DEFENSE-CORPS-Game-%F0%9F%91%BE-%EC%84%B8%EB%B6%80-%EA%B8%B0%EB%8A%A5%E2%9A%94#-%EC%9D%B8-%EA%B2%8C%EC%9E%84-scene)
> - [DB](https://github.com/hyeon23/EarthDefenseCorps/wiki/EARTH-DEFENSE-CORPS-Game-%F0%9F%91%BE-%EC%84%B8%EB%B6%80-%EA%B8%B0%EB%8A%A5%E2%9A%94#-db)

## 🗝 로그인 / 회원가입 Scene

<img src="https://github.com/hyeon23/hyeon23/assets/77566434/790bdfd0-bcc7-435a-8772-4f4757d5ab65" alt="GPGS 로그인1" width="10%"/>
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/7d2f8199-17c4-463f-b730-5961649a183d" alt="GPGS 로그인2" width="10%"/>
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/ab1dc67a-4d21-4b6c-a527-4ddb3831079e" alt="GPGS 로그인3" width="10%"/>
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/4a3985c2-5a8f-4211-9633-ae94a2de90c8" alt="GPGS 로그인4" width="10%"/>

-**GPGS(Google Play Gaming Service)** **자동 로그인 기능** 구현했습니다.

-GPGS에서 생성된 **토큰**을 API를 통해 # **AWS(Amazon Web Service)**에 보내어 **자동 회원가입 기능** 구현했습니다.

## 〰 로딩 Scene

<img src="https://github.com/hyeon23/hyeon23/assets/77566434/837c5d4d-86ea-41f5-a715-a6dc3195b953" alt="로딩 씬1" width="10%"/>

-씬 전환 시, 데이터 로드 및 서버 동기화를 위해 로딩 씬 기능 구현했습니다.

## 🗄 메뉴 Scene

- **Time.x Shader**: 메인 메뉴의 배경 화면에 Time.x Shader를 적용해 흘러가도록 적용했습니다.

- **전면 광고** : Unity Ads를 활용해 일정 시간마다 메뉴 Scene에서 탭 간 이동이 발생할 경우 광고가 재생됩니다.

## ⚔ 전투 TAB
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/e3548eaa-1cd9-4313-aaa8-6cefe750b445" alt="전투 탭1" width="10%"/>
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/ec996730-207b-4ffa-95f6-351ac3a444ea" alt="전투 탭2" width="10%"/>
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/a51f38a6-1eda-4eb0-a6fd-1f798037f2a1" alt="전투 탭3" width="10%"/>
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/36301799-9418-412f-bb17-83351608fd1d" alt="전투 탭4" width="10%"/>
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/c9edef64-0522-4796-a268-3501a719702d" alt="전투 탭5" width="10%"/>
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/11906ce7-7c5d-41a9-8e46-37c9ef3c84a6" alt="전투 탭6" width="10%"/>
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/a49a3d4c-5b23-47b7-afdf-047a52018dd4" alt="전투 탭7" width="10%"/>

-**전투 탭**에선 **게임 시작**, **환경 설정**, **스테이지 선택**이 가능합니다.

-**게임 시작**: 일정 시간마다 충전되는 제니를 소모해 게임을 시작합니다.

-**환경 설정**: frame rate, BGM On/Off, SFX On/Off를 설정합니다.

-**스테이지 선택**: 스테이지를 선택합니다.

## 💰 상점 TAB
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/dee07909-e2c6-48f3-a9f0-8394ddf16b77" alt="상점 탭1" width="10%"/>
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/6632f8d2-5e1b-4fec-bd57-bff17a245661" alt="상점 탭2" width="10%"/>
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/1b3d9932-8399-4735-968f-06dfc2eba2cd" alt="상점 탭3" width="10%"/>
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/e529e427-e0b0-4ba5-8e11-621742ab9984" alt="상점 탭4" width="10%"/>
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/19d930ef-fcb7-4b42-8702-5b3d0f2fd150" alt="상점 탭5" width="10%"/>
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/8ca374db-2d34-4f08-9ac8-1d331f5de84a" alt="상점 탭6" width="10%"/>
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/f423ca4e-2c49-4da4-9cf4-9ae5c4fddc6b" alt="상점 탭7" width="10%"/>
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/da756744-a14e-4f92-a362-3aa474f97718" alt="상점 탭8" width="10%"/>
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/e7e9a5fd-81b8-4c1d-b968-dc7d557c94c5" alt="상점 탭9" width="10%"/>

-**보상형 광고**: Unity Ads를 활용해 일정 시간마다 광고를 시청하고, 보상을 얻을 수 있습니다.

-**가중치 랜덤 가챠 시스템**: 유료 재화를 소모해 가챠를 돌려 장비를 획득할 수 있습니다.(1회/10회)

-**Particle Attracter**: 재화 구매 시, 재화가 빨려 들어가는 움직임을 구현했습니다.

-**IAP(In-App-Perchasing)**: 유료 / 무료 재화를 구매할 수 있습니다. 유료 재화는 **IAP(In-App-Purchasing)**을 통해 구매 가능합니다.

-**IAP Price Localization**: 각 국가에 따른 금액으로 유료 재화의 가격이 표기됩니다.

## 🛠 장비 TAB
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/12bb4c39-6939-43bc-ac5a-0fe8a271614c" alt="장비 탭1" width="10%"/>
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/3bcaccd4-3a94-4e2b-b795-92a4f04e2f31" alt="장비 탭2" width="10%"/>

-**장비 시스템**: 장비를 장착/해제, 강화, 판매합니다.

-**인벤토리 시스템**: 가챠를 통해 획득한 장비를 인벤토리에 저장합니다.

-**장비 장착/해제**: 장비를 착용(해제)합니다.

-**장비 강화**: 골드를 소모해 장비를 강화합니다.

-**장비 판매**: 장비를 판매하고, 골드를 획득합니다.

## 🎮 인 게임 Scene

<img src="https://github.com/hyeon23/hyeon23/assets/77566434/c21561ee-634a-4139-8d25-fb154a41bcf7" alt="인게임 씬1" width="10%"/>
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/240b6a3b-25b5-42ff-8d0c-f33efbb9b2a5" alt="인게임 씬2" width="10%"/>
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/70e8233c-c18d-4bb1-929f-d35c496712ec" alt="인게임 씬3" width="10%"/>
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/0722f7cf-0fd0-45de-aedf-544b742c79b4" alt="인게임 씬4" width="10%"/>
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/9febad3c-015a-467e-b3f2-af1aa695cf51" alt="인게임 씬5" width="10%"/>
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/c0e97088-16a8-4bfc-a73d-ea0653f78e27" alt="인게임 씬6" width="10%"/>
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/5d6a1c25-1dfb-4a50-bba3-30ab976e1ff4" alt="인게임 씬7" width="10%"/>
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/0010d544-6fbb-483c-b87c-dcbcf9c4de94" alt="인게임 씬8" width="10%"/>
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/548bb21b-061e-4ef9-8468-b7a78c1b00d1" alt="인게임 씬9" width="10%"/>

-**전투 시스템**: **타격, 피격, 필살기, 패링** 시스템을 구현했습니다.

-**게이지 시스템**: 쉴드 게이지, 필살기 게이지를 통해 액션을 수행하는 시스템을 구현했습니다.

- **콤보 시스템**: 필살기 게이지 충전에 관여하는 콤보 시스템을 구현했습니다.

- **HUD Damage[Head Up Display Damage]**: 적 타격 시, 타격 데미지를 출력되는 시스템을 구현했습니다.

-**스테이지 시스템**: 페이즈마다 진행 정보를 출력하며 스테이지가 진행되도록 시스템을 구현했습니다.

-**스폰 시스템**: 적 스폰 시스템을 구현했습니다.



-**Back Ground Scrolling**: 배경 스크롤 기술을 사용했습니다.

-**Back Ground Parallax**: 배경 패럴렉스 기술을 사용했습니다.

-**UI Particle**: UI Particle 기술을 사용했습니다.

-**Particle 시스템**: 적 타격, 격파, 피격 등에 Particle 시스템을 사용했습니다.

<img src="https://github.com/hyeon23/hyeon23/assets/77566434/d5e05096-3f4c-47c7-b9c5-252f6f4b7502" alt="인게임 포즈" width="10%"/>
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/91f704d9-45cc-49e6-8bda-b6223eeba5c6" alt="인게임 오버" width="10%"/>
<img src="https://github.com/hyeon23/hyeon23/assets/77566434/944af76e-6bd3-475b-ac94-e178dc8668ee" alt="인게임 클리어" width="10%"/>

-**Game Pause**: 게임 멈춤 기능을 구현했습니다.(다시, 메뉴, 리트라이 기능 구현)

-**Game Over**: 게임 오버 기능 구현(골드 획득)

-**Game Clear**: 게임 클리어 기능 구현(다음 스테이지 해금 및 골드 획득)

## 💾 DB

-**Server DB**: 치명적인 오류를 발생 시킬 수 있는 데이터는 AWS 서버에 저장하고, API 통신을 통해 주고 받는 방식으로 사용합니다.

-**API 통신**: 서버와 게임이 통신하기 위한 각종 GET, POST, DELETE, PUT API를 개발했습니다.

-**Local DB**: 개발자에게 유리하거나, 오류 발생 가능성이 없는 데이터는 PlayerPrefs를 통해 로컬에 저장했습니다.

- [DB Team's Repository](https://github.com/EarthDefenseCorps/earth-defense-corps-backend)



