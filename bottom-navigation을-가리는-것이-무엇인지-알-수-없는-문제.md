
## 문제점
bottom navigation을 가리는 것이 무엇인지 알 수 없음.

![](https://teamsparta.notion.site/image/https%3A%2F%2Fprod-files-secure.s3.us-west-2.amazonaws.com%2F83c75a39-3aba-4ba4-a792-7aefe4b07895%2F7a8673c3-933c-4b6c-bc48-4b5ff3247d7d%2F%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2024-05-15_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE_7.07.04.png?table=block&id=12e34024-7b9f-4e86-bf83-eadaf72f1bd5&spaceId=83c75a39-3aba-4ba4-a792-7aefe4b07895&width=860&userId=&cache=v2)

## 해결 과정
1. 처음에 문제를 제대로 파악하기 전에는 navigation component에서 문제가 발생했다고 생각하여 viewPager로 바꿨으나 해결되지 않음.
2. 튜터님과 해결해보려고 했지만 코드에 이상이 없어서 원인을 찾을 수 없었음.
3. 내 안드로이드 스튜디오때문인가 싶어서 브랜치를 새로파서 처음부터 다시 작업함. 해결되지 않음. (문제점 사진 참고)

## 해결 방법

<details>
<summary>MainActivity.kt</summary>
<pre>
<code>
//❌ : 뷰의 패딩을 top, right, left, bottom 모두 시스템바의 여백정보를 활용하여 설정함.
ViewCompat.setOnApplyWindowInsetsListener(findViewById(R.id.main)) { v, insets ->
	val systemBars = insets.getInsets(WindowInsetsCompat.Type.systemBars())
	v.setPadding(systemBars.left, systemBars.top, systemBars.right, systemBars.bottom)
	insets
}
//⭕ : 뷰의 하단 패딩을 0으로 설정함.
ViewCompat.setOnApplyWindowInsetsListener(findViewById(R.id.main)) { v, insets ->
	val systemBars = insets.getInsets(WindowInsetsCompat.Type.systemBars())
	v.setPadding(systemBars.left, systemBars.top, systemBars.right, 0)
	insets
}
</code>
</pre>
</details>

![](https://teamsparta.notion.site/image/https%3A%2F%2Fprod-files-secure.s3.us-west-2.amazonaws.com%2F83c75a39-3aba-4ba4-a792-7aefe4b07895%2F9064339e-c358-4d12-8582-b374eacfb826%2F073961cd-a14d-4af8-9c77-e2ef739200d6.png?table=block&id=59302a6e-c784-4f5f-97e7-825a0342b7cb&spaceId=83c75a39-3aba-4ba4-a792-7aefe4b07895&width=960&userId=&cache=v2)

<details>
<summary>참고</summary>
  시스템바 (System Bars)

    - 상태바(Status Bar) :
        화면 상단에 위치하며, 시간, 배터리 상태, 신호 강도 등의 기기 상태 정보와 알림을 표시함.

    - 탐색바(Navigation Bar) :
        
        화면 하단에 위치하며, 홈(Home), 뒤로(Back), 최근 앱(Recent Apps) 등의 탐색 버튼을 포함함. 사용자가 앱 간을 이동하거나 앱 내에서의 탐색을 할 때 사용됨.
        
    - 액션바(Action Bar) :
        
        앱의 상단에 위치하며, 앱의 주요 기능이나 탐색을 위한 버튼을 포함할 수 있음. 안드로이드 앱의 경우 시스템바가 아닌 앱의 일부.
</details>