Welcome to the irksome-lamp wiki!

#2015/10/07 - 송하윤, 이민재

ONOS 1.3.0으로 결정하고 1.1.0에서 작업한 mininet로 테스트를 시도... 실패 
 
ONOS 1.2.2으로 재시도... 실패

ONOS 1.1.0으로 확인... 성공

summary에서 볼수 있는 차이는 nodes의 local의 존재

원인을 찾기위해 완전히 삭제후 다시 설치하여 작업 시도

feature.cfg에서의 차이 발견

onos-openflow

하지만 변화 없다.

mininet에서 출력되는 컨트롤러 에러

remote,ip로 nodes에 출력되는 주소를 입력해 재시도 성공

현재 테스트한 수정사항은 feature.cfg에 onos-openflow를 추가하고 mininet의 remote인자에 ip를 넣어준 것

핵심으로 생각되는 것은 mininet, onos-openflow에 대하여는 확인이 필요하다.