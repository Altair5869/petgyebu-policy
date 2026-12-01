# petgyebu-policy

펫계부 앱의 공개 정책 문서(GitHub Pages). 이 README는 게시하지 않는다(`_config.yml`의 `exclude`).

## 게시 전 확인

- [x] `privacy.md`의 자리표시를 채운다: `[운영자 이름]`, `[이름]`, `[연락 이메일]`, `[YYYY-MM-DD]`
- [x] 수탁자 연락처를 각 회사의 현재 개인정보처리방침에서 확인한다(Google: support.google.com/policies, Supabase: privacy@supabase.com)
- [x] 실제 배포 설정과 맞는지 확인한다: Supabase 서울 리전, Data API 꺼짐, Cloud Logging 보관 30일, 백업 30일 폐기
- [ ] 법률 검토를 받는다(초안은 법률 자문이 아니다). 2026-12-01 검토 전에 게시했다

## 근거

결정과 사실 확인은 백엔드 저장소(petgyebu_backend_renewal) 기준이다.

- 탈퇴: 즉시 영구 삭제(재로그인·유예 없음). 앱이 카카오 연결 끊기·구글 권한 철회를 함께 한다. Apple은 재인증 뒤 서버가 토큰을 철회한다(백엔드 #67).
- 로그인 공급자: 카카오·구글·Apple(iOS만). 스토어 심사용 `DEMO` 계정은 실제 사람의 정보가 아니라 방침에 적지 않는다.
- 확인(2026-12-01): Cloud Logging `_Default` 보관 30일, Supabase 서울·Data API 꺼짐.
- 백업(pg_dump): 30일 보관 후 폐기. 접속 기록: Cloud Logging 기본 보관 30일.
- 만 14세 미만: 가입 불가 고지(앱 가입 화면 확인은 별도 작업).
- 수집 항목: `users`(provider, provider_user_id, pet_type, created_at, last_login_time, 세션·리프레시 토큰 해시), `expenses`, `monthly_budgets`, `category_goals`.
