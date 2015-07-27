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
set expandtab // change tap to space
// 80줄 넘어가면 빨간색으로 표시해줌.
highlight OverLength ctermbg=red ctermfg=white guibg=#592929
match OverLength /\%81v.\+/
```

# .vim과 같이 사용하면 좋을 프로그램들
## ctags


# vim 팁
## 자동완성
`ctrl + N`
을 누르면 현재 context에서의 키워드를 자동완성해줌