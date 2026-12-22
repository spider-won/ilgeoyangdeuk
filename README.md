# 읽어양득 대본 서재

독서모임 **읽어양득**의 회차별 녹화 대본을 함께 보고 다듬는 사이트입니다.

- 주소: https://spider-won.github.io/ilgeoyangdeuk/
- 화면: `index.html` 한 파일 (디자인·기능)
- 저장소: Supabase (`config.js`에 주소와 공개용 키). 대본·수정·형광·메모·짤은 모두 데이터베이스에 있고, 이 저장소에는 올리지 않습니다.
- 이미지: `img/` (로고, 붓글씨 제목, 멤버 얼굴, 책 표지)

## 모임 암호 정하기 (Supabase SQL Editor에서 실행)

```sql
insert into public.settings (key, value)
values ('pass_hash', encode(extensions.digest('여기에암호', 'sha256'), 'hex'))
on conflict (key) do update set value = excluded.value;
```

암호를 없애려면: `delete from public.settings where key = 'pass_hash';`
