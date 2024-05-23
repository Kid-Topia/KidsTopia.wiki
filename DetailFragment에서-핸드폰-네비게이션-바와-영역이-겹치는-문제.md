### 문제 1

위의 사항과 더불어 안드로이드 스튜디오에서 액티비티를 생성할 때 자체적으로 추가되는 enableEdgeToEdge() 부분 때문에 영역이 겹치는 현상이 발생함.

<img src="https://teamsparta.notion.site/image/https%3A%2F%2Fprod-files-secure.s3.us-west-2.amazonaws.com%2F83c75a39-3aba-4ba4-a792-7aefe4b07895%2Feedc86c8-b069-45cf-91b0-aa64032258ca%2FUntitled.png?table=block&id=3b675274-e0e5-4c10-a675-4ef9a82b0da0&spaceId=83c75a39-3aba-4ba4-a792-7aefe4b07895&width=890&userId=&cache=v2" width="350" height="700"/>

→ 뷰 하단 패딩은 줄 수 없으니 enableEdgeToEdge() 를 지움.

### 문제 2

그러자 상단의 상태바가 드러나는 현상이 발생함. 당연한 부분인데 문제는 그 상태바가 너무 못생겼던 것.

→ Theme 파일을 아래와 같이 고치면서 못생김 해결함.

<pre>
<code>
< resources xmlns:tools="http://schemas.android.com/tools">
    < style name="Base.Theme.KidsTopia" parent="Theme.Material3.DayNight.NoActionBar">
        < item name="android:statusBarColor">@color/white</ item>
        < item name="android:windowLightStatusBar">true</ item>
    </ style>
    < style name="Theme.KidsTopia" parent="Base.Theme.KidsTopia" />
  < /resources>
</code>
</pre>
<img src="https://teamsparta.notion.site/image/https%3A%2F%2Fprod-files-secure.s3.us-west-2.amazonaws.com%2F83c75a39-3aba-4ba4-a792-7aefe4b07895%2F9034f382-0542-4b34-9347-426657ef18d8%2FUntitled.png?table=block&id=06d86cf6-72e1-4a10-9a6b-ce5ff0681ff9&spaceId=83c75a39-3aba-4ba4-a792-7aefe4b07895&width=880&userId=&cache=v2" width="350" height="700"/>

  
- <a href = "https://developer.android.com/develop/ui/views/layout/edge-to-edge?hl=ko">참고(트러블 슈팅 작성 하면서 가져옴)</a><br>