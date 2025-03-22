### FullText와 Elasticsearch 비교하려는 목적 : 더 적합한 검색 기능 구현 방식 찾기
기존에 LIKE 방식에서 MySQL FullText 방식으로 변경하면서 검색 성능을 높일 수 있었다. <br>
200만 데이터 기준으로 성능 테스트를 진행한 결과, MySQL FullText 방식이 LIKE 방식보다 35배 빠른 성능을 보였다. <br><br>

또한, '과일마켓 스티커'를 검색했을 때, LIKE 방식은 '과일마켓'과 '스티커' 단어를 포함한 결과만 반환했지만,  <br>
FullText 방식은 '과일', '마켓', '스티커' 단어가 각각 포함된 결과를 가져왔다. <br><br>

과일', '마켓', '스티커'와 같은 단어들의 적절한 조합을 포함한 검색 결과를 제공할 수 있어, 사용자 입장에서 더 관련성 높은 검색 결과를 얻을 수 있다고 생각하여 FullText 방식으로 변경했었다. <br><br>

이번에는 Elasticsearch를 도입했을 때 검색 성능 테스트를 해보려고 한다. <br>
Elasticsearch와 MySQL FullText의 검색 속도, 정확성, 확장성 등을 중점적으로 테스트하여, 프로젝트에 적합한 검색 기능 구현 방식이 무엇인지 정리해보자.

# Elasticsearch
테스트 데이터로 공공 API를 활용했다. <br>
Docker Compose를 사용하여 Elasticsearch를 다루었는데, 해당 인덱스 생성부터 Unit 테스트 코드까지 정리해보자. <br>
