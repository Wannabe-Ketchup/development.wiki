<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/fd9af04e-ef40-4a43-bc3c-9cf8fd5ea4d9" />

#### service 별로 branch를 따로 개설하지 않은 이유
* 팀원 모두 풀스택 지향 → 하나의 작업에서 여러 Service를 동시에 수정 가능성 존재 ⇒ `frontend-dev`, `backend-dev` 처럼 나누어도 혼용될 가능성 농후 
* 역할(Service) 기반 브랜치는 실질적인 분리 효과가 낮다고 판단 → 기능(Feature) 단위 브랜치 전략을 적용

#### staging branch 개설 이유
* 빠른 배포 주기를 가진 프로젝트 특성상 Staging 환경에서의 안정성 검증이 중요
* 개발 브랜치와 분리된 Staging Test Branch를 운영하여 배포 전 통합 테스트 및 QA를 수행

---

* main 브랜치와 staging 브랜치는 원본 저장소에서 관리한다.
* feature 브랜치는 개인 Fork 저장소에서 작업한 후, 원장본 저장소에 PR을 생성하여 병합한다.
* feature에서 staging으로 merge할 때에는 squash merge한다
* staging에서 main으로 merge할 때에는 3-way merge한다 