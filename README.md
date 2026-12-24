# 출결 관리 웹페이지

2027년 1~2월, 약 20명의 출퇴근·지각·조퇴·결근·연장근무를 기록하는 웹페이지입니다.
화면은 GitHub Pages(무료)로, 로그인과 데이터는 Supabase(무료)로 운영합니다.

| 파일 | 용도 |
| --- | --- |
| `index.html` | 웹페이지 전체 |

`index.html`의 연결 설정(`ATT_CONFIG`)이 비어 있으면 **로컬 미리보기 모드**로 동작합니다.
(초기 비밀번호: 관리자 admin1234, 근로자 0000 — 이 브라우저에만 저장되며 보안 기능이 없습니다.)

---

## 1. Supabase 프로젝트 만들기 (무료)

1. https://supabase.com 에서 가입 → **New project**
   - 지역(Region): **Northeast Asia (Seoul)**
   - Database password는 따로 안전하게 보관
2. 왼쪽 메뉴 **SQL Editor → New query**에서 설정 스크립트(`supabase_setup.sql`, 저장소에는 포함하지 않음)를 실행

## 2. 로그인 설정

1. **Authentication → Sign In / Providers → Email**
   - **Confirm email: 끄기** (가상 아이디로 바로 로그인하기 위해)
   - 최소 비밀번호 길이는 8자 이상 권장
2. **Authentication → Users → Add user → Create new user**
   - Email: `admin@hanbit.local` (SQL에 적은 것과 동일)
   - Password: 관리자 비밀번호
   - **Auto Confirm User** 체크

> 가상 도메인(`@hanbit.local`)이 거절되면 실제 이메일을 쓰거나, `index.html`의 `domain` 값을
> 회사 도메인으로 바꾸세요.

## 3. 웹페이지에 연결

프로젝트 화면 위쪽 **Connect** 버튼을 누르면 Project URL과 publishable 키가 함께 나옵니다.
(또는 URL은 **Project Settings → Data API**, 키는 **Project Settings → API Keys**에서 복사)
두 값을 `index.html` 위쪽 `ATT_CONFIG`에 넣습니다.

```js
window.ATT_CONFIG={
  url:'https://xxxxxxxx.supabase.co',   // Project URL
  key:'eyJ... 또는 sb_publishable_...',  // anon public / publishable 키
  domain:'hanbit.local'
};
```

- anon / publishable 키는 공개되어도 됩니다. 실제 보호는 서버의 보안 규칙(RLS)이 합니다.
- **service_role / secret 키는 절대 넣지 마세요.**

## 3-1. 회사 구분 (현대모비스 / 한화에스테이트)

로그인 화면 맨 위에서 회사를 고릅니다. 회사마다 근무자 명단·출결·추가 업무 배정이 따로 보입니다.
SQL Editor에서 회사 구분 스크립트(`supabase_update_company.sql`, 저장소에는 포함하지 않음)를 한 번 실행하세요.
기존 근무자는 모두 현대모비스로 들어가고, 관리자 계정은 두 회사 모두 쓸 수 있습니다.
한화에스테이트 근무자는 '한화에스테이트 로그인'으로 들어가 관리자가 추가하면 자동으로 그 회사 소속이 됩니다.

## 4. 근로자 등록

관리자로 로그인 → **+ 근무자 추가** → 이름, 부서, 로그인 아이디, 초기 비밀번호 입력 → **저장**.
근로자는 처음 로그인한 뒤 **비밀번호 변경**으로 자기 비밀번호를 바꿉니다.

20명을 모두 등록한 뒤에는 **Authentication → Sign In / Providers**에서
**Allow new users to sign up을 꺼 두면** 외부인이 계정을 만들 수 없습니다.
(이후 추가 인원은 대시보드의 Add user로 계정을 만들고, 앱에서 같은 아이디로 근무자를 추가하세요.)

## 5. GitHub Pages로 공개

1. GitHub에서 새 저장소 생성 → `index.html`, `README.md` 업로드
2. **Settings → Pages → Source: Deploy from a branch → main / (root)** → Save
3. 잠시 후 `https://아이디.github.io/저장소이름/` 주소로 접속

## 참고

- Supabase 무료 플랜은 **7일 동안 사용이 없으면 프로젝트가 일시 중지**됩니다.
  대시보드에서 다시 켤 수 있으며, 매일 출결을 입력하면 중지되지 않습니다.
- 무료 플랜에는 자동 백업이 없으니, 월말마다 관리자 계정으로 **엑셀 내보내기**를 해 두세요.
- 비밀번호 초기화·계정 삭제는 Supabase 대시보드 **Authentication → Users**에서 합니다.
