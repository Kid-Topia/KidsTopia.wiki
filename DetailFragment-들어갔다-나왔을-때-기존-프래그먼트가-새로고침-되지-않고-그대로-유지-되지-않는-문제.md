DetailFragment를 부를 때 기존 코드는 이런 식으로 구현함
<pre>
<code>
parentFragmentManager.beginTransaction()
            .setCustomAnimations(R.anim.slide_up, R.anim.none, R.anim.none, R.anim.slide_down)
            .replace(R.id.fl, videoDetailFragment)
            .addToBackStack(null)
            .commit()
</code>
</pre>

이 때 replace를 사용하여 스택이 쌓이는 것이 아니라 한 기존 프래그먼트가 있던 스택에서 DetailFragment로 교체가 되다보니 DetailFragment에서 나갔을때 새로 교체가 되며 view가 리셋될 수밖에 없었음.

→ 그래서 replace를 add로 바꿔서 기존 프래그먼트의 스택을 유지할 수 있었음

또한, DetailFragment에 다음과 같은 코드를 추가하여 backstack 관리까지 진행함

<pre>
<code>
override fun onDestroy() {
        super.onDestroy()
        parentFragmentManager.popBackStack()
    }
</code>
</pre>