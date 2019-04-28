## 기본 개념

## 기본 기능
* 뒤로 가기, 앞으로 가기
    * 뒤로 가기 : `u`
    * 앞으로 가기 : `ctrl + r`
* 복사, 붙여넣기
    * `v or ctrl+v -> 드래그 -> y -> p`
    * 시작위치에서 v를 눌러 Visual mode에 들어간 후 드래그 하고 y(yank)를 누르면 복사가 된다.
    * 편집모드에서 원하는 위치에 커서를 두고 p(paste)를 누르면 붙여넣어진다.
    * `횟수+P`를 하면 횟수만큼 붙여넣어진다.
    * 참고로 드래그 후 d(delete)를 누르면 삭제된다.
    * `Ctrl+V` 를 누르면 블럭(네모) 단위로 선택할 수 있다.
* 저장하고 나가기
    * `:wq` : 저장하고(w) 나가기(q)
    * `:w file` : file에 저장하기(w)
* 파일 내 검색
    * `/문자열`
    * n과 shift+n으로 이동한다.
    * [정규표현식](https://github.com/kaonmir/Linux_Server/blob/master/%EC%A0%95%EA%B7%9C%ED%91%9C%ED%98%84%EC%8B%9D(%EC%9E%91%EC%84%B1%EC%9A%94%EB%A7%9D).md)을 통해 검색할 수 있다
## 추가 쓸 만한 기능들
* 문자열 바꾸기
    * `:(range)s/src/dst/option`
    * 자세한 문법은 [[여기](https://github.com/kaonmir/Linux_Server/blob/master/vim%20search_and_replace.md)] 참조

