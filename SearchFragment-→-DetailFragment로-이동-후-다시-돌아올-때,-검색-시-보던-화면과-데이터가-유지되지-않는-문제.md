### 문제 상황
<pre>
<code>
 private fun setupRecyclerView() {
        // 리니어 레이아웃 매니저 생성 및 설정
        val layoutManager = LinearLayoutManager(requireContext())
        binding.recyclerviewSearch.layoutManager = layoutManager
        // 어댑터 인스턴스 생성
        searchAdapter = RVSearchAdapter(
            onItemClick = { position ->
                val videoId = position.id.videoId // 선택한 비디오의 유튜브 비디오 ID값
                val videoDetailFragment = VideoDetailFragment()
                val bundle = Bundle() // 일단 번들로 구현
                bundle.putString("VideoId", videoId)
                videoDetailFragment.arguments = bundle
                parentFragmentManager.beginTransaction()
                    .replace(R.id.fragment_container, videoDetailFragment)
                    .addToBackStack(null)
                    .commit()
            },
            onLongClick = { position ->
                // 아이템 롱클릭 시 수행
                true
            }
        )
</code>
</pre>

위와 같이 구현하면 번들로 비디오 id 값을 보내주며 DetailFragment로 이동하지만,

다시 뒤로가기를 눌렀을 때 기존에 보던 검색결과와 비디오들이 사라지고 다시 Fragment가 새로 구동되어버립니다.

### 해결 방법
검색 화면이 그대로 유지되도록 하려면, 디테일 프래그먼트로 이동할 때 검색화면이 사라지지 않아야 하므로 이를 위해 Fragment의 상태를 저장하고 복원해야 합니다

<pre>
<code>
 class SearchFragment : Fragment() {
    // 검색 화면 상태를 저장할 변수
    private var lastSearchQuery: String = ""
    private var lastSearchResults: List<SearchItems> = emptyList()
    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        // 이전에 저장한 검색 결과가 있다면, 복원
        if (lastSearchResults.isNotEmpty()) {
            showSearchResults(lastSearchResults)
        }
        binding.etSearch.addTextChangedListener { editable ->
            val query = editable.toString()
            if (query.isNotEmpty()) {
                searchVideos(query)
            }
        }
    }
    private fun searchVideos(query: String) {
        lifecycleScope.launch {
            lastSearchQuery = query
            val searchItems = getSearchResults(query)
            showSearchResults(searchItems)
        }
    }
    private fun showSearchResults(searchItems: List<SearchItems>) {
        lastSearchResults = searchItems
        // 검색 결과를 화면에 표시하는 로직
    }
    private fun navigateToDetailFragment(videoId: String) {
        // 검색 화면 감추기
        binding.searchFragmentContainer.visibility = View.GONE
        // 디테일 프래그먼트로 이동
        val detailFragment = DetailFragment.newInstance(videoId)
        parentFragmentManager.beginTransaction()
            .replace(R.id.fragment_container, detailFragment)
            .addToBackStack(null)
            .commit()
    }
    override fun onResume() {
        super.onResume()
        // 검색 화면이 다시 보여질 때, 이전 검색 상태를 복원
        if (lastSearchResults.isNotEmpty()) {
            showSearchResults(lastSearchResults)
        }
    }
    override fun onPause() {
        super.onPause()
        // 화면이 숨겨질 때, 검색 결과를 저장
        lastSearchQuery = binding.etSearch.text.toString()
        lastSearchResults = searchAdapter.getItems()
    }
}
</code>
</pre>

위와 같이 생명주기에 의해 검색결과가 유지되도록 할 수 있습니다.