### 문제 상황

<pre>
<code>
class SearchFragment : Fragment() {
    // 뷰모델 생성
    private val viewModel by viewModels<SearchViewModel> {
        PopularVideoViewModelFactory()
    }
...
</code>
</pre>

![](https://teamsparta.notion.site/image/https%3A%2F%2Fprod-files-secure.s3.us-west-2.amazonaws.com%2F83c75a39-3aba-4ba4-a792-7aefe4b07895%2F688bdb0a-3d93-4cd4-ad17-1f5196977ec8%2FUntitled.png?table=block&id=9f600c72-2617-42ac-b265-5c6e7715e22c&spaceId=83c75a39-3aba-4ba4-a792-7aefe4b07895&width=2000&userId=&cache=v2)

+ MVVM패턴으로 구조를 변환하기 위해 뷰모델을 적용했는데 404, 코루틴 오류 생김

### 해결 1. 뷰모델 코드 위치 수정
<pre>
<code>
viewModel.getSearchData(”123”)
</code>
</pre>

해당 코드를 

1) 온클릭리스너에 쓰거나 

2) 옵저버 안에서 쓰거나 

3) 다른 lifecycleScope.launch와 같은 코루틴에서 써야 작동

뷰모델에서도 뷰모델 스코프 런처를 사용하는데 (코루틴)
코루틴이 중복 돼서 생긴 문제

### 해결 2. API 키 수정

- Search 엔드포인트를 이용한 요청이 10000을 넘어가면서, 기존 키에서 403 오류가 뜸
- 다른 팀원이 API키를 새로 생성에 수정하니 정상적으로 데이터가 불러와짐
- 요청이 비정상적으로 많아지면 Youtube API 쪽에서 요청을 막는 게 아닐까 추론 중

# → 어제 할당량 초과한 게 초기화 되는 것: 한국 시간 기준 오후 4시