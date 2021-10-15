
🍨 MyPick31 API의 사용 설명서입니다.



# 플레이버 `/flavor`

## `/flavor`
- 전체 플레이버 정보를 조회합니다.

## `/flavor/kr/{keywordKR}`
- 한글 이름으로 플레이버를 검색합니다.

## `/flavor/en/{keywordEN}`
- 영어 이름으로 플레이버를 검색합니다.
- 대소문자를 구분하지 않습니다.

## `/flavor/order/kr`
- 플레이버 한글 이름의 가나다 순으로 정렬한 결과를 보여줍니다.

## `/flavor/order/en`
- 플레이버 영어 이름의 ABC 순으로 정렬한 결과를 보여줍니다.

## `/flavor/order/kcal`
- 플레이버의 칼로리 (적음-많음) 순으로 정렬한 결과를 보여줍니다.

## `/flavor?baseType1=&baseType2=&toppingType1=&toppingType2=&syrupType1=&syrupType2=&allergen1=&allergen2=`
- 플레이버의 베이스 타입(1,2), 토핑 타입(1,2), 시럽 타입(1,2), 알레르기성분(1,2) 조건에 맞는 플레이버를 보여줍니다.
- 필터링을 원하는 베이스타입/토핑타입/시럽타입/알레르기성분 의 한글 이름을 해당하는 조건의 `=` 뒤에 입력합니다.
  - `/flavor?baseType1=초콜릿 ...` : 베이스 타입이 초콜릿인 베이스를 포함하는 모든 플레이버를 보여줍니다.
- ❗️ 타입 조건은 앞쪽부터 지정합니다. 타입1을 지정하지 않고 타입2만 지정하여 호출 시 예외가 발생합니다.
  - ❌ `/flavor?baseType1=&baseType2=초콜릿&...` : 예외 발생