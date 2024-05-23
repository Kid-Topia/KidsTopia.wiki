detail 에서 room 입력으로 변경 좋아요 처리 시 coroutine scope 사용하여 메인쓰레드를 이용하지 않아 Toast를 띄울 수 없게 됨.

→ Handler 이용하여 메인쓰레드에 접근 가능하게 하여 토스트를 띄움