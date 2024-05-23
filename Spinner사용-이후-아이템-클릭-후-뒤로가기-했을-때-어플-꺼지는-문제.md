### 문제점
1. 메인화면

<img src="https://teamsparta.notion.site/image/https%3A%2F%2Fprod-files-secure.s3.us-west-2.amazonaws.com%2F83c75a39-3aba-4ba4-a792-7aefe4b07895%2F74bbffe0-30a2-4523-ad7e-4f45e71eeef2%2FUntitled.png?table=block&id=c1410985-3df0-4ed0-be62-ea8f3136d80a&spaceId=83c75a39-3aba-4ba4-a792-7aefe4b07895&width=480&userId=&cache=v2" width="200" height="300"/>

2. 아이템 클릭

<img src="https://teamsparta.notion.site/image/https%3A%2F%2Fprod-files-secure.s3.us-west-2.amazonaws.com%2F83c75a39-3aba-4ba4-a792-7aefe4b07895%2F62ce5933-13e7-4978-bc30-f75a118c96a9%2FUntitled.png?table=block&id=0aa51af4-b96f-4dee-9878-a79c65ddbcfd&spaceId=83c75a39-3aba-4ba4-a792-7aefe4b07895&width=480&userId=&cache=v2" width="200" height="300"/>


3. 어플 꺼짐

<img src="https://teamsparta.notion.site/image/https%3A%2F%2Fprod-files-secure.s3.us-west-2.amazonaws.com%2F83c75a39-3aba-4ba4-a792-7aefe4b07895%2F7d404538-5e93-4e59-b0ce-79bbdccfb73f%2F8ade4699-b4ca-4236-940d-8aca73243f56.png?table=block&id=6466caec-3538-4b3f-8df0-836f3fc75d5d&spaceId=83c75a39-3aba-4ba4-a792-7aefe4b07895&width=360&userId=&cache=v2" width="200" height="300"/>



+ 코드
<pre>
<code>
spinner.onItemSelectedListener = object: AdapterView.OnItemSelectedListener {
	override fun onItemSelected(parent: AdapterView<*>, view: View, position: Int, id: Long) {

		when(position) {
			0 -> { selectCategory("10") }
			1 -> { selectCategory("15") }
			2 -> { selectCategory("19") }
			3 -> { selectCategory("27") }
		}
	}
}
</code>
</pre>
→ 원인 : non-null을 parameter로 받고 있지만 view가 null일 수 있어서 오류 발생함.

### 해결 방법

- View가 null일 수 있는 경우는 적지만 발생하기 때문에 이를 해결하기 위해 view를 nullable로 설정하고 null체크를 추가함.
    - View가 null일 수 있는 경우
        1. 스피너의 어댑터가 제대로 설정되지 않음.
        2. 어댑터의 **`getView`** 메서드가 null을 반환함.
        3. 스피너의 레이아웃에서 뷰를 생성하지 못하는 상황.