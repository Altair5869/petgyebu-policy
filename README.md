# petgyebu-policy

펫계부 앱의 공개 정책 문서(GitHub Pages). 이 README는 게시하지 않는다(`_config.yml`의 `exclude`).

## 게시 전 확인 (모두 끝나기 전에는 Pages를 켜지 않는다)

- [ ] `privacy.md`의 자리표시를 채운다: `[운영자 이름]`, `[이름]`, `[연락 이메일]`, `[YYYY-MM-DD]`
- [ ] 수탁자 연락처를 각 회사의 현재 개인정보처리방침에서 확인한다(Google: support.google.com/policies, Supabase: privacy@supabase.com)
- [ ] 실제 배포 설정과 맞는지 확인한다: Supabase 서울 리전, Data API 꺼짐, Cloud Logging 보관 30일, 백업 30일 폐기
- [ ] 출시 전에 법률 검토를 받는다(초안은 법률 자문이 아니다)

## 근거

결정과 사실 확인은 백엔드 저장소(petgyebu_backend_renewal) 기준이다.

- 탈퇴: 즉시 영구 삭제(재로그인·유예 없음). 앱이 카카오 연결 끊기·구글 권한 철회를 함께 한다.
- 백업(pg_dump): 30일 보관 후 폐기. 접속 기록: Cloud Logging 기본 보관 30일.
- 만 14세 미만: 가입 불가 고지(앱 가입 화면 확인은 별도 작업).
- 수집 항목: `users`(provider, provider_user_id, pet_type, created_at, last_login_time, 세션·리프레시 토큰 해시), `expenses`, `monthly_budgets`, `category_goals`.
