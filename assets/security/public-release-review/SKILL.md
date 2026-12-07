---
name: public-release-review
description: Review outgoing Git commits, documentation, screenshots, and built files for sensitive information before publishing a portfolio, making a repo public, or deploying a public site.
---

# 공개 전 보안 점검

1. 공개 대상 저장소·브랜치·빌드 경로와 현재 공개 범위를 확인한다. 변경된 파일과 별개로 실제 공개 이력을 구한다. 새 원격으로 밀거나 저장소 공개 범위를 바꾸면 방문자가 읽을 수 있게 되는 모든 브랜치·태그를 확인한다. 새 공개 사본은 필요한 파일만 새 이력에 넣는다.
2. [공개 파일 확인표](templates/public-release-checklist.md)를 기준으로 파일, 공개될 커밋, 배포 산출물을 각각 확인한다. 프로젝트에 등록된 비밀 검사기를 사용하고 검사 범위, 건너뛴 파일과 결과를 기록한다. 결과에는 파일 경로와 항목 분류만 남긴다.
3. 이미지의 주소창·화면 본문·메타데이터, 첨부 문서, 예시 설정과 빌드에 포함된 파일을 직접 확인한다. 필요한 설명에는 안전한 예시를 사용한다. 은닉된 원본을 포함한 채 화면에서만 가리는 방식은 피한다.
4. 비밀이 발견되면 공개 전에 변경 범위를 바로잡고 다시 검사한다. 이미 공유된 자격 증명은 폐기·교체가 필요한 것으로 다룬다. 이력 정리는 영향과 복구 방법을 합의한 뒤 별도로 진행한다.
5. 공개 전에 링크·이미지·검증 결과를 확인한다. 사용자가 요청한 범위에서 게시하고 비로그인 방문자 기준으로 접근과 다운로드를 확인한다.
