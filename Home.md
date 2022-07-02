Welcome to the Let-me-clean wiki!

# Java Coding Convention
- 기본적인 java coding convention은 구글 스타일을 따른다.
    - https://google.github.io/styleguide/javaguide.html

# 커밋 메세지 규칙
1. 제목 맨앞에 이슈번호 #1 붙이기
2. 제목과 본문을 한 줄 띄워 분리하기
3. 제목 영어일 경우 첫글자 대문자로
4. 제목 끝에 . 금지
5. 제목은 명령조로
6. 본문은 어떻게보다 무엇을, 왜에 맞춰 작성하기

참고문헌<br>
- [좋은 git 커밋 메시지 작성 방법](https://meetup.toast.com/posts/106)

# 브랜치 관리 전략
Git Flow를 사용하여 브랜치를 관리<br>
<br>
<img src="https://techblog.woowahan.com/wp-content/uploads/img/2017-10-30/git-flow_overall_graph.png" width="800" height="600">

- Master : 배포시 사용합니다.
- Develop : 개발이 완전히 끝난 내용에 대해서만 Merge를 진행합니다.
- Feature : 기능 개발을 진행할 때 사용합니다.
- Release : 배포를 준비할 때 사용합니다.
- Hot-Fix : 배포를 진행한 후 master 브랜치에서 발생한 버그를 수정해야 할 때 사용합니다.
<br><br>

참고 문헌<br>
- [우아한 형제들 기술 블로그 : 우리는 Git-flow를 사용하고 있어요!](http://woowabros.github.io/experience/2017/10/30/baemin-mobile-git-branch-strategy.html)