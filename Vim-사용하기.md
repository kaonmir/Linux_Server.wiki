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
* 파일 내 검색
    * `/문자열`
    * n과 shift+n으로 이동한다.
    * [정규표현식](https://github.com/kaonmir/Linux_Server/blob/master/%EC%A0%95%EA%B7%9C%ED%91%9C%ED%98%84%EC%8B%9D.md)을 통해 검색할 수 있다
## 추가 쓸 만한 기능들
* 문자열 바꾸기
    * `:(range)s/src/dst/option`
    * 자세한 문법은 [[여기](https://github.com/kaonmir/Linux_Server/blob/master/vim%20search_and_replace.md)] 참조
* 명령어 이력 검색
    * `화살표 ↑ or ↓`로 바로 최근 명령어 검색
    * 오래된 이력 검색 : `Ctrl+R`
    * 최근 이력 검색 : `Ctrl+S`
      * 최초 설정이 필요하다.
      * `vim ~/.bashrc`을 실행하고 `Shift+G`를 눌러 마지막으로 이동한다.
      * `stty stop undef`를 추가하고 `:wq`로 종료한다.
    * `Ctrl+R`이나 `Ctrl+S`를 누르면 다음 검색으로 넘어간다
    * 검색을 하면 검색한 곳이 기준이 되서 최근/오래된 이력을 검색한다.
