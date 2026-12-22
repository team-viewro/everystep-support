# everystep-support

iOS 앱 **Everystep: Travel Journal**의 공개 고객 지원 페이지 저장소입니다.
앱 소스 코드는 비공개 저장소 `team-viewro/Everystep`에 있고, 이 저장소에는 스토어 등록 정보 등에서 링크할 수 있는 정적 지원 페이지(`index.html`)만 둡니다.

## 호스팅

GitHub Pages로 배포되어 있습니다 (소스: `main` 브랜치, 루트 `/`, 커스텀 도메인/CNAME 없음).

- 지원 페이지: https://team-viewro.github.io/everystep-support/
- 문의 접수: 이 저장소의 GitHub Issues (`/issues/new`)

빌드 도구나 의존성은 없으며, `index.html` 하나가 그대로 서빙됩니다.

## 페이지 구성 (`index.html`)

영어 섹션과 한국어 섹션이 한 페이지에 함께 있습니다.

| 섹션 | 내용 |
|---|---|
| 헤더 | `Everystep` / `Travel Journal · Support` |
| Contact | 질문, 버그 제보, 기능 요청은 GitHub Issues로 접수 |
| Where is my data stored? | 계정과 서버가 없고 데이터(기억, 사진, 소리, 경로)는 iPhone에만 저장. iCloud 백업을 켜면 본인 iCloud Drive › Everystep에 사본 저장 |
| How do I back up or move to a new iPhone? | iCloud 백업 또는 내보내기 / 새 기기에서 복원 경로 |
| How do I restore my Pro purchase? | 같은 Apple ID로 구매 복원 |
| How do I delete my data? | 설정 › Your Data에서 전체 삭제, 앱 삭제 시 기기 데이터 삭제 |
| 고객 지원 (한국어) | 위 내용의 한국어판 (문의, 데이터 저장 위치, 기기 이전, Pro 구매 복원) |
| 푸터 | `© 2026 Viewro` |

스타일은 `<style>` 안에 인라인으로 있으며, `prefers-color-scheme: dark`로 다크 모드를 지원합니다.

## 수정 및 배포

1. `index.html`을 직접 수정합니다. 앱의 설정 메뉴 이름(예: `Settings › Your Data`)이 바뀌면 영어/한국어 섹션을 함께 맞춰 주세요.
2. 한국어 섹션에는 현재 "데이터 삭제" 항목이 없습니다. 영어와 동일하게 유지하려면 추가가 필요합니다.
3. `main` 브랜치에 커밋/푸시하면 GitHub Pages가 자동으로 다시 배포합니다.
4. Issues는 공개되므로 사용자에게 개인정보나 사진을 올리지 않도록 안내하는 것이 좋습니다.

개인정보 처리방침 페이지는 이 저장소에 없습니다.
