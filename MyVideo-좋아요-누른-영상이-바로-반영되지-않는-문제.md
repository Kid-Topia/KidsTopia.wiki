### 문제 상황

- MyVideo 좋아요 누른 영상이 바로 반영 되지 않음
- MainActivity에서 네비게이션 아이템을 클릭할 때마다 프래그먼트를 show/hide 되도록 구성했기 때문

### 문제 해결
<img src="https://teamsparta.notion.site/image/https%3A%2F%2Fprod-files-secure.s3.us-west-2.amazonaws.com%2F83c75a39-3aba-4ba4-a792-7aefe4b07895%2F74fd5eb5-8482-442a-a85a-ef1045ce993d%2FUntitled.png?table=block&id=4d8c9763-0853-4750-897c-9e257aadb5e2&spaceId=83c75a39-3aba-4ba4-a792-7aefe4b07895&width=2000&userId=&cache=v2" width="400" height="150"/>

+ MyVideo Fragment를 불러올 때에 한해서, show/hide가 아닌 현재 Fragment를 remove하고 새로 불러오도록 수정