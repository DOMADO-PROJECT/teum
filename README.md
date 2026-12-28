<p align="center">
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/cover/cover-mobile.svg">
    <img src="assets/cover/cover.svg" width="1280" alt="teum. 표지. 파란 면에 ‘당신이 만든 것의 위험을, 세상에 내놓기 전에 알게 됩니다.’라고 적혀 있습니다. 오른쪽에는 가운데가 한 번 꺾인 틈이 열려 있고, 어두운 안쪽으로 보이는 코드에서 ${email} 자리만 밝습니다.">
  </picture>
</p>

# teum.(틈)

> **서비스를 공개하기 전에, 코드의 몇 번째 줄이 위험한지 찾고 무엇부터 고칠지 정할 수 있습니다.**

<br>

GitHub 저장소의 JavaScript·TypeScript·Python 코드를 읽고, 위험한 줄과 고칠 방향을 알려 주는 보안 점검 서비스입니다.<br>
샘플 점검 결과 아홉 개는 웹에서 로그인 없이 열리고, 내 저장소는 사전에 승인된 계정으로 점검합니다.<br>
기획부터 디자인, 개발, 배포까지 담당하였습니다.

<br>

**[로그인 없이 샘플 보기 ↗](https://teum.today/demo)**

<br>

**▎[공개하기 전에 이렇게 쓰세요](#--공개하기-전에-이렇게-쓰세요)**

- [저장소를 처음 점검할 때](#저장소를-처음-점검할-때) · 위험한 곳을 한 목록으로 보기
- [위험한 한 줄을 찾았을 때](#위험한-한-줄을-찾았을-때) · 무엇부터 확인하고 어떻게 고칠지 읽기
- [키가 코드에 남아 있을 때](#키가-코드에-남아-있을-때) · 쓰던 키를 폐기하고 새 키로 바꾸기
- [쓰던 패키지에 취약점이 알려졌을 때](#쓰던-패키지에-취약점이-알려졌을-때) · 취약점이 있는 버전 찾기
- [확인하지 못한 곳이 있을 때](#확인하지-못한-곳이-있을-때) · 0건과 ‘못 봤음’ 가르기
- [고친 뒤 다시 점검할 때](#고친-뒤-다시-점검할-때) · 사라진 항목과 남은 항목 비교하기

<br>

**▎[설계와 성능 개선](#-설계와-성능-개선-)**

- [다른 파일로 넘어간 입력 따라가기](#다른-파일로-넘어간-입력-따라가기) · 요청을 받는 줄부터 SQL까지 **세 곳** 잇기
- [빠진 한 줄 찾기](#빠진-한-줄-찾기) · 주인을 확인하지 않고 내주는 주문 알아채기
- [전체 구조](#전체-구조) · 네트워크를 끊은 곳에서 읽고, 끝나면 지우기
- [같은 코드는 두 번 분석하지 않기](#같은-코드는-두-번-분석하지-않기) · 분석 환경을 쓴 시간 **11.0초 → 5.5초**
- [네 번 요청해도 한 번만 점검하기](#네-번-요청해도-한-번만-점검하기) · 동시에 온 요청 **4개 → 점검 1개**
- [사라진 항목 나눠 세기](#사라진-항목-나눠-세기) · 같은 조건에서 사라진 것은 13건 가운데 **10건**
- [규칙 늘리기](#규칙-늘리기) · 직접 만든 코드 규칙 **3개 → 74개**
- [AI 검토에 드는 토큰 줄이기](#ai-검토에-드는-토큰-줄이기) · 검토 한 번에 **205,819개 → 136,576개**

<br>

**▎[만든 사람과 사용한 기술](#만든-사람과-사용한-기술)**

<br>

<h1 align="center"> 🌙 공개하기 전에 이렇게 쓰세요.</h1>

<p align="center">공개 전날 밤부터 공개하는 아침까지, 영상으로 확인해 보세요.</p>

https://github.com/user-attachments/assets/bd2a85ad-bdb4-4da7-8f53-2b24852c6db5

<br>

<p align="center">내일 공개할 주문 서비스를 점검했다고 해 보겠습니다.<br>화면은 모두 로그인 없이 열어 보는 샘플입니다.</p>

<br>

## ▎저장소를 처음 점검할 때

<a href="https://teum.today/demo/scans/R-044"><picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/scenes/list.webp" width="100%"><img align="right" src="assets/scenes/list.webp" width="340" alt="발견 항목 화면. ‘이 점검의 발견 항목 13건’ 아래에 동적 SQL 문자열 검토, JWT 고정 서명 키 검토, 쿠키 Secure 설정 검토, 동적 HTML 삽입 검토가 위험도, 처리 상태, 파일 위치와 함께 나옵니다."></picture></a>

GitHub에서 내일 공개할 저장소를 고릅니다.<br>
브랜치와 폴더까지 정할 수 있어, `src`만 점검해도 됩니다.

점검이 끝나면 위험한 곳이 한 목록에 모입니다.

**이 점검의 발견 항목 13건**

맨 위는 SQL을 글자로 이어 붙인 줄입니다.<br>
그 아래로 코드에 적어 둔 서명 키, 암호화하지 않은 연결로도 나가는 쿠키가 이어집니다.

항목마다 위험도와 파일 위치가 함께 나옵니다.<br>
무엇부터 볼지 모르겠다면 위험도를 **높음**으로 추려 보세요.

[13건 모두 보기 ↗](https://teum.today/demo/scans/R-044)<br>
[점검 순서 한눈에 보기](#점검-한-번-둘러보기)

<br clear="all">

## ▎위험한 한 줄을 찾았을 때

<a href="https://teum.today/demo/scans/R-044/findings/R-044-F-014"><picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/scenes/sql.webp" width="100%"><img align="right" src="assets/scenes/sql.webp" width="340" alt="발견 항목 화면. ‘먼저 확인할 일’에 ‘조합한 값에 요청·파일·DB 등 외부 입력이 도달하는지, 앞에서 검증하는지 확인하세요.’라고 적혀 있고, 그 아래 user.repository.ts의 42번째 줄 코드가 보입니다."></picture></a>

목록 맨 위에 `user.repository.ts`의 42번째 줄이 있었습니다.<br>
누르면 이메일로 사용자를 찾는 코드가 나옵니다.

**`WHERE email = '${email}'`**

이메일 값이 SQL 문장 안에 그대로 들어갑니다.<br>
누군가 이메일 대신 SQL을 적어 보내면 찾는 조건이 바뀔 수 있습니다.

무엇부터 할지는 **먼저 확인할 일**에 나옵니다.<br>
이 값이 바깥에서 들어온 것인지, 앞에서 한 번 걸렀는지 살펴보세요.

바깥에서 들어온 값이 맞다면 아래 **수정 제안**을 따르면 됩니다.<br>
값을 SQL 문장에 섞지 말고 따로 넘기라는 내용입니다.

고치기 시작했다면 **처리 상태**를 ‘수정 중’으로 바꿔 두세요.<br>
목록에서도 어디까지 했는지 보입니다.

[42번째 줄 열어 보기 ↗](https://teum.today/demo/scans/R-044/findings/R-044-F-014)<br>
[이 값이 어디서 왔는지 따라가 보기](#다른-파일로-넘어간-입력-따라가기)

<br clear="all">

## ▎키가 코드에 남아 있을 때

<a href="https://teum.today/demo/scans/R-044/findings/R-044-F-015"><picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/scenes/key.webp" width="100%"><img align="right" src="assets/scenes/key.webp" width="340" alt="발견 항목 화면. ‘먼저 확인할 일’에 ‘원본 파일에서 운영 값인지 예제인지 확인하세요. 원문 비밀정보를 리포트나 채팅에 붙여 넣지 마세요.’라고 적혀 있습니다. 아래 근거에는 config/service.yaml 12번째 줄이라는 위치만 나오고, ‘비밀정보 보호를 위해 원문을 표시하지 않아요’라고 적혀 있습니다."></picture></a>

위험도를 ‘높음’으로 추리자 한 건만 남았습니다.<br>
`config/service.yaml`의 12번째 줄입니다.<br>
키나 비밀번호로 보이는 긴 글자가 적혀 있습니다.

틈은 그 값을 화면에 보여 주지 않습니다.<br>
어느 파일 몇 번째 줄인지만 알려 줍니다.

먼저 파일을 열어 실제로 쓰는 키인지 확인하세요.<br>
예제로 적어 둔 값일 수도 있습니다.

쓰는 키가 맞다면 그 줄을 지우는 것만으로는 모자랍니다.<br>
지난 커밋에 그대로 남아 있기 때문입니다.<br>
발급한 곳에서 폐기하고 **새 키로 바꾸세요**.<br>
새 키는 코드에 적지 말고 비밀정보 저장소에 둡니다.

[가려진 키 열어 보기 ↗](https://teum.today/demo/scans/R-044/findings/R-044-F-015)

<br clear="all">

## ▎쓰던 패키지에 취약점이 알려졌을 때

<a href="https://teum.today/demo/scans/R-044/findings/R-044-F-017"><picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/scenes/package.webp" width="100%"><img align="right" src="assets/scenes/package.webp" width="340" alt="발견 항목 화면. ‘의존성 대조 근거’에 requirements.txt 2번째 줄, 패키지 requests, 파일에 기록된 버전 2.19.1, 공개 취약점 GHSA-gc5v-m9x4-r6x2가 나오고, 아래에 ‘OSV 취약점 원문 보기’ 링크가 있습니다."></picture></a>

내가 쓴 코드가 멀쩡해도, 가져다 쓴 패키지에서 문제가 생길 수 있습니다.

**`requests==2.19.1`**

`requirements.txt`의 2번째 줄입니다.<br>
틈은 여기 적힌 이름과 버전을 공개 취약점 목록(OSV)에서 찾습니다.<br>
이 버전에는 `GHSA-gc5v-m9x4-r6x2`가 걸려 있었습니다.

**OSV 취약점 원문 보기**를 누르면 어느 버전에서 고쳐졌는지 나옵니다.<br>
이 취약점은 2.33.0에서 고쳐졌습니다.

버전을 올렸다면 서비스가 전처럼 돌아가는지 먼저 시험해 보세요.<br>
그다음 다시 점검하면 됩니다.

[걸린 패키지 보기 ↗](https://teum.today/demo/scans/R-044/findings/R-044-F-017)

<br clear="all">

## ▎확인하지 못한 곳이 있을 때

<a href="https://teum.today/demo/scans/R-047/coverage"><picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/scenes/coverage.webp" width="100%"><img align="right" src="assets/scenes/coverage.webp" width="340" alt="점검 범위 화면. 비밀정보 패턴은 파일 6개를 보고 ‘완료’, 의존성 분석은 ‘분석 실패’와 ‘완료 범위 없음’으로 나옵니다. ‘취약점 정보를 끝까지 조회하지 못했습니다. 다른 분석의 근거는 유지되며 다시 점검할 수 있습니다.’라고 적혀 있습니다."></picture></a>

주문 서비스와 함께 공개할 배치 서비스도 점검했습니다.<br>
코드에서 위험한 곳 4건을 찾았습니다.

패키지 취약점은 0건일까요?<br>
화면에는 0건이 아니라 **분석 실패**라고 나옵니다.<br>
취약점 정보를 끝까지 조회하지 못했기 때문입니다.

이렇게 보지 못한 곳은 **점검 범위**에 따로 남습니다.<br>
분석마다 파일을 몇 개 보았는지, 왜 멈췄는지 적혀 있습니다.

먼저 찾은 4건은 그대로 있으니 그것부터 고치세요.<br>
패키지는 다시 점검해서 확인하면 됩니다.

[배치 서비스의 점검 범위 보기 ↗](https://teum.today/demo/scans/R-047/coverage)

<br clear="all">

## ▎고친 뒤 다시 점검할 때

<a href="https://teum.today/demo/scans/R-049"><picture><source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/scenes/recheck.webp" width="100%"><img align="right" src="assets/scenes/recheck.webp" width="340" alt="다시 점검한 화면. ‘점검한 범위에서 발견된 항목이 없어요’ 아래 재점검 비교 결과에 다시 발견 0건, 동일 조건에서 미검출 10건, 비교 불가 3건이 나옵니다."></picture></a>

고친 코드를 올리고 다시 점검했습니다.<br>
지난번 13건이 목록에서 모두 사라졌습니다.

이제 공개해도 될까요?<br>
먼저 아래에 나온 **재점검 비교 결과**를 보세요.

- **동일 조건에서 미검출 10건**<br>같은 파일을 같은 규칙으로 다시 읽었는데 나오지 않은 것입니다.
- **비교 불가 3건**<br>지난번과 같은 조건으로 볼 수 없었던 것입니다.

비교할 수 없는 3건은 눌러서 까닭을 읽고, 고친 곳을 직접 확인하세요.<br>
확인을 마친 결과는 리포트로 내려받아 남겨 둘 수 있습니다.

[다시 점검한 결과 보기 ↗](https://teum.today/demo/scans/R-049)<br>
[사라진 항목을 나눠 세는 까닭](#사라진-항목-나눠-세기)

<br clear="all">

## ▎쓰기 전에 알아 둘 것

<table>
  <tr><th align="left" nowrap>내 저장소 점검</th><td>사전에 승인된 계정으로 로그인하고, GitHub에서 점검할 저장소만 골라 연결합니다.</td></tr>
  <tr><th align="left" nowrap>읽는 코드</th><td>JavaScript, TypeScript, Python</td></tr>
  <tr><th align="left" nowrap>함께 찾는 것</th><td>코드에 남은 키와 비밀번호, 취약점이 알려진 패키지(npm·pnpm·&#8203;uv·Poetry 잠금 파일과 버전을 고정한 <code>requirements.txt</code>)</td></tr>
  <tr><th align="left" nowrap>한 번에</th><td>파일 2,000개, 100MB까지. 폴더를 골라 줄일 수 있습니다.</td></tr>
  <tr><th align="left" nowrap>맡긴 코드</th><td>설치하거나 실행하지 않고 읽기만 합니다. 점검이 끝나면 원본을 지우고, 찾은 줄과 점검 범위는 30일 동안 결과로 남깁니다.</td></tr>
  <tr><th align="left" nowrap>하지 않는 것</th><td>공격을 시도하거나 로그인한 뒤의 화면을 열지 않습니다. <code>.env</code>와 Git의 지난 기록도 읽지 않습니다.</td></tr>
</table>

<br>

## ▎점검 한 번 둘러보기

저장소를 고르고, 찾은 곳을 고치고, 다시 점검합니다.<br>
마지막에는 결과를 리포트로 내려받습니다.<br>
사람이 읽을 때는 HTML, 다른 프로그램에 넣을 때는 JSON을 고르세요.

<p>
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/diagrams/walkthrough-mobile.svg">
    <img src="assets/diagrams/walkthrough.svg" width="1280" alt="샘플 주문 서비스로 본 점검 한 번의 순서입니다. 첫째, 저장소와 브랜치, 폴더를 고릅니다. 예시는 checkout-api 저장소의 main 브랜치이고, 폴더를 나누지 않고 저장소 전체를 골랐습니다. 둘째, 찾은 13건을 파일과 줄 번호로 읽습니다. 동적 SQL 문자열은 user.repository.ts 42번째 줄, JWT 고정 서명 키는 auth.module.ts 18번째 줄, 쿠키 Secure 설정은 session.config.ts 9번째 줄입니다. 셋째, SQL 문장에 섞여 있던 email을 따로 넘기도록 한 줄을 고칩니다. 넷째, 다시 점검해 지난번과 비교합니다. 같은 조건에서 사라진 것 10건, 비교할 수 없는 것 3건, 다시 발견된 것 0건입니다. 다섯째, 리포트를 읽기용 HTML이나 데이터용 JSON으로 내려받습니다.">
  </picture>
</p>

<details>
<summary>실제 화면 여덟 장 펼쳐 보기</summary>

<p>
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/diagrams/screens-mobile.svg">
    <img src="assets/diagrams/screens.svg" width="1280" alt="틈의 실제 휴대폰 화면 여덟 장입니다. 작업 요약: 샘플에 있는 최근 점검 아홉 번을 봅니다. 발견 항목: 찾은 13건을 위험도와 처리 상태로 추립니다. 고치는 방향: 고칠 곳과 함께 확인할 것을 읽습니다. 점검 범위: 분석마다 무엇을 보았는지 확인합니다. 값이 지나온 길: 요청으로 들어온 값이 SQL에 닿기까지 지난 세 자리를 파일과 줄로 봅니다. 항목별 비교: 다시 점검한 뒤 항목마다 사라진 까닭을 읽습니다. 리포트: 결과를 모아 HTML과 JSON으로 내려받습니다. 데이터 처리: 코드를 맡기기 전에 무엇을 읽고 어디에서 분석하는지 확인합니다.">
  </picture>
</p>

</details>

[주문 서비스의 리포트 열기 ↗](https://teum.today/demo/scans/R-044/report) · [화면마다 할 수 있는 일](docs/DETAILS.md#샘플-아홉-개)

<br>

<h1 align="center">〔 설계와 성능 개선 〕</h1>

<p align="center">여기서부터는 틈을 만든 이야기입니다.<br>맡긴 코드를 실행하지 않고, 위험이 이어지는 길을 찾도록 만들었습니다.<br>숫자를 잰 방법은 <a href="docs/VALIDATION.md">측정·검증 기록</a>에 있습니다.</p>

<br>

## ▎다른 파일로 넘어간 입력 따라가기

앞에서 본 `user.repository.ts`의 42번째 줄만 보면, `email`이 누가 보낸 값인지 알 수 없습니다.<br>
값을 받는 줄은 다른 파일에 있기 때문입니다.

그래서 요청을 받는 줄에서 출발해, 값이 지나가는 자리를 잇는 분석기를 만들었습니다.

<p>
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/diagrams/input-trace-mobile.svg">
    <img src="assets/diagrams/input-trace.svg" width="1280" alt="방문자가 연 주소의 email 값이 코드에서 지나간 자리 세 곳을 이었습니다. 첫째, 요청을 받는 파일의 3번째 줄이 주소에서 email을 꺼냅니다. 둘째, 4번째 줄이 다른 파일의 findCustomer 함수로 email을 넘깁니다. 셋째, user.repository.ts의 42번째 줄이 email을 SQL 문장 안에 그대로 넣습니다. 고친 뒤 42번째 줄은 SQL 문장에 $1만 두고 email을 따로 넘깁니다. 입력 흐름에서 찾은 것은 고치기 전 샘플에서 1건, 고친 뒤 다시 점검한 샘플에서 0건입니다.">
  </picture>
</p>

분석기는 TypeScript 컴파일러로 코드의 구조를 읽습니다.<br>
주소에서 꺼낸 값이 어느 함수로 넘어가는지 따라가고, 그 함수가 다른 파일에 있으면 거기서 이어 읽습니다.<br>
값이 SQL 문장에 섞이는 줄을 만나면 지나온 자리를 함께 남깁니다.

샘플에서는 파일 두 개에 걸친 **세 곳**이 이어졌습니다.<br>
`email`을 SQL 문장과 따로 넘기도록 고치고 다시 점검하자, 입력 흐름에서 찾은 것이 1건에서 0건으로 바뀌었습니다.

지금은 Next.js가 요청을 받는 함수에서 출발해, `pg`로 실행하는 SQL과 셸 명령까지 따라갑니다.<br>
이 분석은 한 번에 파일 64개까지 읽으므로, 큰 저장소는 폴더를 나눠 점검하세요.<br>
도중에 따라가지 못한 곳은 [점검 범위에 까닭을 적어 둡니다](#확인하지-못한-곳이-있을-때).

[입력이 지나온 세 곳 보기 ↗](https://teum.today/demo/scans/R-044/coverage) · [어디까지 따라가는지](docs/DETAILS.md#입력을-따라가는-범위) · [시험한 코드와 결과](docs/VALIDATION.md#다른-파일로-넘어간-입력)

<br>

## ▎빠진 한 줄 찾기

로그인한 사람이 주소의 주문 번호를 바꿔 봅니다.<br>
다른 사람의 주문이 그대로 열립니다.

코드에는 틀린 줄이 없습니다.<br>
주문의 주인을 확인하는 줄이 빠졌을 뿐입니다.<br>
빠진 줄은 한 줄씩 봐서는 보이지 않습니다.

그래서 요청 하나가 지나가는 길을 통째로 봅니다.<br>
로그인을 확인한 줄, 주문을 찾은 줄, 답을 보낸 줄을 이어 놓고 그 사이에 주인을 맞춰 보는 줄이 있는지 찾습니다.

<p>
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/diagrams/missing-line-mobile.svg">
    <img src="assets/diagrams/missing-line.svg" width="1280" alt="로그인한 mina가 주소의 번호를 바꿔 주문을 엽니다. 샘플 코드의 11번째 줄은 번호만으로 주문을 찾아 jun의 주문을 가져옵니다. 고치기 전에는 주인을 확인하는 줄이 없어 jun의 주문이 그대로 응답으로 나갔습니다. 고친 뒤에는 주문의 owner_id와 로그인한 user.id가 다르면 404로 답하는 줄이 그 사이에서 막습니다. 점검 범위에 나온 결과는 ‘타인 데이터 응답 가능’에서 ‘본인 데이터만 응답’으로 바뀌었습니다.">
  </picture>
</p>

이 줄이 빠진 샘플의 점검 범위에는 ‘타인 데이터 응답 가능’이라고 나옵니다.<br>
줄을 넣고 다시 점검하자 ‘본인 데이터만 응답’으로 바뀌었습니다.

주인이 적힌 열이 어디인지는 미리 알려 줘야 하고, 데이터베이스에 건 접근 정책까지는 확인하지 못합니다.

[주문을 찾은 줄 보기 ↗](https://teum.today/demo/scans/R-044/coverage) · [어디까지 확인하는지](docs/DETAILS.md#주인을-확인하는-범위) · [시험한 코드와 결과](docs/VALIDATION.md#빠진-주인-확인)

<br>

## ▎전체 구조

공개하지 않은 코드를 남의 서비스에 맡기기는 꺼려집니다.<br>
어디선가 실행되지는 않을지, 밖으로 새거나 어딘가에 남지는 않을지 걱정되기 때문입니다.

그래서 코드는 읽기만 합니다.<br>
설치하거나 실행하지 않고, 네트워크를 끊은 분석 환경 안에서만 엽니다.

<p>
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/diagrams/code-path-mobile.svg">
    <img src="assets/diagrams/code-path.svg" width="1280" alt="점검할 코드가 지나가는 길입니다. GitHub에서 고른 폴더의 코드 파일을 Supabase Storage의 비공개 보관함에 묶어 두고, 네트워크가 끊긴 Vercel Sandbox 분석 환경으로 옮깁니다. 분석 환경은 코드 규칙, 비밀정보, 입력 흐름과 주인 확인을 살피며 코드를 설치하거나 실행하지 않습니다. 밖으로 나오는 것은 두 가지입니다. 찾은 위치와 점검 범위는 Supabase PostgreSQL에 저장하고, requests 2.19.1 같은 패키지 이름과 버전은 OSV에서 취약점을 조회하는 데 씁니다. 점검이 끝나면 분석 환경을 끄고, 보관한 코드를 지우고, 지워졌는지 다시 확인합니다.">
  </picture>
</p>

웹은 요청을 받아 적고 바로 답합니다.<br>
오래 걸리는 분석은 Vercel Workflow가 뒤에서 이어 가고, 분석 환경은 점검마다 새로 만듭니다.

취약점 목록(OSV)에 보내는 것은 `requests 2.19.1` 같은 패키지 이름과 버전뿐입니다.<br>
이 조회는 분석 환경 밖에서 서버가 합니다.

분석이 끝나면 환경을 끄고 보관한 코드를 지운 뒤, 정말 지워졌는지 목록을 다시 불러 확인합니다.<br>
지워지지 않은 것이 있으면 다음 정리 때 다시 지웁니다.

코드를 실행하지 않으므로, 돌려 봐야 드러나는 문제는 찾지 못합니다.

[분석 환경과 밖으로 나가는 값](docs/DETAILS.md#분석-환경과-밖으로-나가는-값) · [끝난 뒤 정리하는 순서](docs/DETAILS.md#끝난-뒤-정리하는-순서)

<br>

## ▎같은 코드는 두 번 분석하지 않기

패키지 조회만 실패해도 점검은 다시 해야 합니다.<br>
코드는 한 글자도 바뀌지 않았는데 흐름 분석까지 처음부터 하면, 그만큼 더 기다립니다.

그래서 고른 코드와 규칙, 분석 도구, 점검 설정이 모두 같으면 코드 규칙 검사와 흐름 분석은 지난번 결과를 꺼내 씁니다.

<p>
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/diagrams/reuse-mobile.svg">
    <img src="assets/diagrams/reuse.svg" width="1280" alt="같은 코드를 두 번 점검하며 분석 환경이 켜져 있던 시간을 쟀습니다. 첫 점검은 11.0초, 같은 코드로 다시 한 점검은 5.5초입니다. 고른 코드, 규칙, 분석 도구, 점검 설정이 모두 같으면 코드 규칙 검사와 입력 흐름, 주인 확인은 지난번 결과를 꺼내 씁니다. 코드를 새로 받아 확인하는 일과 비밀정보 찾기, 패키지 취약점 조회는 매번 새로 합니다. 흐름 분석 횟수는 1번에서 0번으로 줄었고, 결과는 첫 점검과 같았습니다.">
  </picture>
</p>

분석 환경을 쓴 시간은 **11.0초에서 5.5초로** 줄었습니다.<br>
운영 서비스에서 파일 세 개짜리 같은 코드로 한 번씩 쟀습니다.

코드를 받아 확인하는 일과 비밀정보 찾기, 패키지 조회는 매번 새로 합니다.<br>
패키지에는 그사이 새 취약점이 알려질 수 있기 때문입니다.

파일이 하나만 바뀌어도 흐름 분석은 처음부터 다시 합니다.<br>
값이 지나가는 길은 여러 파일에 걸쳐 있어, 바뀌지 않은 파일의 결과도 달라질 수 있습니다.

[꺼내 쓰는 조건](docs/DETAILS.md#지난-결과를-꺼내-쓰는-조건) · [두 번의 점검 기록](docs/VALIDATION.md#같은-코드-재사용)

<br>

## ▎네 번 요청해도 한 번만 점검하기

점검을 시작하는 순간 연결이 끊기면, 시작됐는지 알 수 없어 다시 누르게 됩니다.<br>
누를 때마다 점검을 만들면 같은 결과가 여러 벌 쌓입니다.

그래서 가져온 코드마다 번호를 하나 붙이고, 시작 요청에 그 번호를 함께 보냅니다.<br>
같은 번호가 다시 오면 새로 만들지 않고 이미 만든 점검을 돌려줍니다.

<p>
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/diagrams/once-mobile.svg">
    <img src="assets/diagrams/once.svg" width="1280" alt="같은 요청 번호가 적힌 점검 요청 네 개를 동시에 보냈습니다. 첫 요청이 점검 하나를 만들고, 나머지 세 요청은 새로 만들지 않고 같은 점검을 돌려받습니다. 만들어진 점검은 1개입니다. 점검을 취소한 뒤 늦게 도착한 결과는 한 번도 저장되지 않았고, 브라우저를 닫아도 분석은 이어집니다. 실제 로그인과 데이터베이스로 확인한 결과입니다.">
  </picture>
</p>

같은 요청 **4개**를 동시에 보내 보니 점검은 **1개**만 생겼습니다.<br>
실제 로그인과 데이터베이스로 확인한 결과입니다.

점검을 시작한 뒤에는 브라우저를 닫아도 됩니다.<br>
분석은 서버에서 이어지고, 나중에 다시 열어 결과를 볼 수 있습니다.<br>
점검을 취소하면 늦게 도착한 결과는 저장하지 않습니다.

[끊겨도 이어지는 작업](docs/DETAILS.md#끊겨도-이어지는-작업) · [동시 요청과 취소를 확인한 기록](docs/VALIDATION.md#같은-요청과-취소)

<br>

## ▎사라진 항목 나눠 세기

파일이 점검에서 빠지거나 분석이 도중에 멈춰도, 지난번에 찾은 항목은 목록에서 사라집니다.<br>
이것까지 ‘해결’이라고 적으면, 고치지 않은 위험을 남긴 채 공개할 수 있습니다.

그래서 사라진 항목을 둘로 나눴습니다.<br>
같은 규칙으로 그 파일을 끝까지 다시 읽었을 때만 ‘동일 조건에서 미검출’로 셉니다.<br>
나머지는 ‘비교 불가’로 두고 까닭을 함께 보여 줍니다.

<p>
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/diagrams/recheck-mobile.svg">
    <img src="assets/diagrams/recheck.svg" width="1280" alt="샘플 주문 서비스를 고친 뒤 다시 점검해, 지난번에 찾은 13건을 비교했습니다. 동적 SQL 문자열, JWT 고정 서명 키, 쿠키 Secure 설정, 동적 HTML 삽입, TLS 인증서 검증 해제, 요청 값의 리다이렉트, 요청 값의 파일 경로, 일반 난수, JWT 서명 없는 알고리즘, 안전하지 않은 YAML 읽기 10건은 같은 규칙으로 그 파일을 끝까지 다시 읽었는데 나오지 않았습니다. 나머지 3건은 비교할 수 없는 것으로 따로 셉니다. 비밀정보 할당 패턴은 이전 점검이 키를 하나씩 구분하지 않았고, 의존성 취약점은 취약점 정보가 그사이 바뀔 수 있으며, SQL 문자열 입력 후보는 그 파일의 검사가 끝나지 않았습니다. 다시 발견된 것은 0건입니다.">
  </picture>
</p>

샘플에서 같은 조건으로 사라진 것은 13건 가운데 **10건**이었습니다.<br>
나머지 3건은 정말 고쳤더라도 ‘비교 불가’로 남습니다.

앞에서 1건이 0건으로 바뀐 입력 흐름의 SQL도 이 3건에 들어갑니다.<br>
분석이 따라가지 못한 곳이 남아 있어, 0건이 나와도 고쳐졌다고 세지 않습니다.<br>
조금 번거롭더라도 직접 확인할 곳을 남겨 두는 쪽을 골랐습니다.

[13건의 비교 결과 보기 ↗](https://teum.today/demo/scans/R-049) · [비교하는 기준](docs/DETAILS.md#비교하는-기준)

<br>

## ▎규칙 늘리기

처음 만든 코드 규칙은 3개였습니다.<br>
SQL에 값을 섞는 줄은 찾아도, 서버 인증서를 확인하지 않는 줄은 그냥 지나쳤습니다.<br>
그런 줄을 찾는 규칙이 없었기 때문입니다.

그래서 JavaScript와 TypeScript 규칙을 39개로 늘리고, Python 규칙 35개를 새로 만들었습니다.

<p>
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/diagrams/rules-mobile.svg">
    <img src="assets/diagrams/rules.svg" width="1280" alt="처음 코드 규칙은 3개였습니다. SQL 문장에 값을 섞는 줄, 글자를 코드로 실행하는 eval, 암호화하지 않고 쿠키를 보내는 secure: false를 찾았습니다. 지금은 74개이고, 그중 일곱 가지를 샘플 코드로 보여 줍니다. 주문 메모를 innerHTML에 넣는 줄, 서버 인증서를 확인하지 않는 verify=False, YAML 속 코드가 실행될 수 있는 UnsafeLoader, 받은 주소로 그대로 보내는 redirect, 받은 이름의 파일을 그대로 보내는 sendFile, 서명 없는 토큰도 받는 none, 맞힐 수 있는 Math.random 토큰입니다. 비밀정보 규칙은 3개에서 227개로 늘었고 그중 218개는 공개 도구 Gitleaks의 규칙입니다. 공개 교육용 코드의 위험 9곳 가운데 찾은 곳은 7곳에서 9곳으로 늘었습니다.">
  </picture>
</p>

직접 만든 코드 규칙은 **3개에서 74개로** 늘었습니다.<br>
비밀정보를 찾는 규칙은 3개에서 227개가 됐고, 그중 218개는 공개 도구 Gitleaks의 규칙입니다.

규칙을 늘리는 동안 공개된 교육용 코드로도 시험했습니다.<br>
위험한 곳 9곳 가운데 7곳을 찾았습니다.<br>
놓친 두 곳을 고친 뒤 같은 코드로 다시 쟀더니, 9곳을 모두 찾고 문제가 없는 코드 9곳은 잘못 짚지 않았습니다.<br>
처음 보는 코드에서도 모두 찾는다는 뜻은 아닙니다.

[규칙이 찾는 위험](docs/DETAILS.md#점검하는-코드와-파일) · [규칙 수를 센 방법과 시험 결과](docs/VALIDATION.md#규칙과-공개-코드)

<br>

## ▎AI 검토에 드는 토큰 줄이기

규칙과 분석기가 따라가지 못하는 코드도 AI는 읽고 따져 볼 수 있습니다.<br>
대신 같은 코드를 여러 번 보내면 토큰이 많이 들고 오래 걸립니다.

처음에는 조사를 두 번 나눠 하고, 찾은 것이 맞는지 한 번 더 따지게 했습니다.<br>
같은 코드를 세 번 보낸 셈입니다.<br>
그래서 조사 두 번을 하나로 합치고, 줄마다 붙던 괄호와 따옴표를 걷어 냈습니다.

<p>
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/diagrams/ai-tokens-mobile.svg">
    <img src="assets/diagrams/ai-tokens.svg" width="1280" alt="AI 검토 한 번에 쓰는 토큰을 단계마다 비교했습니다. 처음에는 조사를 두 번으로 나누고 반박을 한 번 더 해서 205,819개를 썼습니다. 두 조사를 한 번으로 합치자 149,699개, 괄호·따옴표를 걷어 내자 136,576개로 줄었습니다. 줄 번호와 코드를 괄호와 따옴표로 묶어 보내던 것을 번호와 코드만 남겨 보냅니다. AI에게 보낸 요청은 3번에서 2번으로 줄었고, 매번 위험 3곳을 모두 찾고 제대로 막아 둔 5곳도 알아봤습니다. 로컬에서 같은 파일 26개를 3번, 3번, 2번 검토한 평균입니다.">
  </picture>
</p>

검토 한 번에 쓰는 토큰은 **205,819개에서 136,576개로** 줄었습니다.<br>
로컬에서 같은 파일 26개를 처음 방식으로 세 번, 줄인 방식으로 두 번 검토한 평균입니다.<br>
매번 위험 3곳을 모두 찾았고, 제대로 막아 둔 5곳도 알아봤습니다.

아직 한 번에 10분쯤 걸려 지금 서비스에는 켜지 않았습니다.

[단계마다 잰 값](docs/VALIDATION.md#ai-검토에-드는-토큰) · [AI 검토의 순서](docs/DETAILS.md#ai-검토의-순서)

<br>

### ― 인용은 서버가 가져오기

AI는 코드를 옮겨 적다가 없는 줄을 지어낼 수 있습니다.<br>
그래서 AI에게는 파일 이름과 줄 번호만 받습니다.<br>
화면에 보일 코드는 서버가 보관하던 원문에서 가져옵니다.

<p>
  <picture>
    <source media="(max-width: 640px), (min-width: 768px) and (max-width: 900px)" srcset="assets/diagrams/ai-quote-mobile.svg">
    <img src="assets/diagrams/ai-quote.svg" width="1280" alt="샘플의 계정 조회 코드를 검토한 예입니다. AI는 src/accounts.ts의 2번째 줄부터 4번째 줄까지라고 위치만 답하고, 계정의 주인을 확인하지 않는다는 까닭을 적습니다. 코드는 답에 쓰지 않습니다. 서버가 보관하던 원문에서 그 세 줄을 가져와 화면의 근거로 보여 줍니다. AI가 읽지 않은 줄을 가리키면 그 검토는 저장하지 않습니다.">
  </picture>
</p>

AI가 읽지 않은 줄을 가리키면 그 검토는 실패로 남기고 저장하지 않습니다.<br>
규칙으로 찾은 결과는 그대로 남습니다.

[AI 검토 예시 보기 ↗](https://teum.today/demo/scans/R-043)

<br>

## ▎만든 사람과 사용한 기술

<table>
  <tr><th align="left" nowrap>만든 사람</th><td><a href="https://domado-project.site/">DOMADO PROJECT ↗</a> · <a href="https://github.com/DO-MADO">GitHub ↗</a></td></tr>
  <tr><th align="left" nowrap>맡은 일</th><td>기획, 디자인, 웹 개발, 분석기 제작, 배포(1인 제작, 2026년 9월 시작)</td></tr>
  <tr><th align="left" nowrap>웹</th><td>Next.js 16(App Router), React 19, TypeScript 6, Vercel Functions(서울 리전)</td></tr>
  <tr><th align="left" nowrap>분석 실행</th><td>Vercel Workflow, Vercel Sandbox(네트워크 차단)</td></tr>
  <tr><th align="left" nowrap>분석기</th><td>TypeScript 컴파일러로 만든 입력 흐름·주인 확인 분석기, Semgrep CE(직접 만든 규칙 74개), Gitleaks, OSV</td></tr>
  <tr><th align="left" nowrap>계정·저장</th><td>GitHub App, Supabase Auth, PostgreSQL(RLS), Storage(비공개)</td></tr>
  <tr><th align="left" nowrap>AI 검토</th><td>OpenAI Responses API(<code>gpt-6.1-sol</code>)</td></tr>
  <tr><th align="left" nowrap>자동 검사</th><td>Node.js 테스트 829개, Python 테스트 119개</td></tr>
</table>

이 저장소에는 서비스 소개와 설계 결정, 측정 기록을 공개합니다.<br>
소스 코드는 비공개 저장소에서 관리합니다.

[기능과 설계 자세히 보기](docs/DETAILS.md) · [측정·검증 기록](docs/VALIDATION.md)

<br>

**[로그인 없이 샘플 보기 ↗](https://teum.today/demo)** · [맨 위로](#teum틈)
