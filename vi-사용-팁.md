이 페이지는 
* vimrc파일 설정과  
* vim과 같이 사용하면 좋을 프로그램들  
* vim에서의 유용한 옵션 및 사용법  
  을 소개합니다.


# .vimrc 파일
```
set nu        // number line 표현
set ci        // c indent style
set ai        // auto indent style
set ts=4      // tap space = 4
set et        // expand tab (change tap to space)
// 80줄 넘어가면 빨간색으로 표시해줌.
highlight OverLength ctermbg=red ctermfg=white guibg=#592929
match OverLength /\%81v.\+/
```
※ 주의해야 할 점. set expandtab은 tab대신 스페이스바를 사용하도록 만들기 때문에,  
Makefile에서 반드시 tab을 사용해야 될 경우에는 이 부분에 주석처리(")한 후에 vim을 사용할 것!

이건 vi가 Makefile을 인식해서 자동으로 뭔가 해줄것 같은데 그렇지 않나보죠? 어쨌든 필요하다면 파일 내에서 modeline을 통해 지정할 수 있긴 합니다. (http://vim.wikia.com/wiki/Modeline_magic)
```
/* vim: set ts=4 noet */
```

# .vim과 같이 사용하면 좋을 프로그램들
## ctags


# vim 팁
## 자동완성
`ctrl + N`
을 누르면 현재 context에서의 키워드를 자동완성해줌