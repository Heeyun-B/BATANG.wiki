# ERD 설계서
프로젝트 구현 시, 설계한 ERD입니다.

## ERD 다이어그램
![mermaid-diagram-2026-05-18-110656](uploads/cac02e72e8e818a7992ab60b2e7b556a/mermaid-diagram-2026-05-18-110656.png){width=582 height=600}

## ERD 테이블

### 1. Auth Domain

#### `users` (Member)

서비스 전체 계정의 단일 진실원. 회원 가입 / 로그인 자격 (`email`, `password_hash`) 과 사용자 분류 (`user_type`: 디자이너·고객), 계정 상태 (`status`: 활성·탈퇴·정지) 를 저장한다. 다른 거의 모든 도메인이 `user_id` 를 참조하며 (`projects.owner_user_id`, `project_members.user_id`, `project_pins.author_user_id` 등), 탈퇴 / 정지 처리는 row 삭제가 아닌 `status` 변경으로 표현한다.

| Column | Type | Nullable | Description |
| :--- | :--- | :--- | :--- |
| `user_id` | `uuid` | NO | Primary Key (생성 전략 UUID) |
| `email` | `varchar(255)` | NO | 로그인 이메일 (Unique) |
| `password_hash` | `varchar(255)` | NO | 해시된 비밀번호 |
| `name` | `varchar(255)` | NO | 사용자 이름 |
| `user_type` | `varchar(20)` | NO | enum(`DESIGNER`, `CUSTOMER`) |
| `status` | `varchar(20)` | NO | enum(`ACTIVE`, `WITHDRAWN`, `BLOCKED`) |
| `last_login_at` | `datetime(6)` | YES | 마지막 로그인 시각 |
| `created_at` | `datetime(6)` | NO | 생성 시각 (BaseEntity) |
| `updated_at` | `datetime(6)` | NO | 수정 시각 (BaseEntity) |

#### `refresh_tokens` (RefreshToken)

JWT 기반 인증의 refresh 토큰 저장소. 로그인 성공 시 디바이스별로 한 row 가 발급되고, `token_hash` 만 보관해 평문 토큰은 DB 에 남기지 않는다. `expires_at` 으로 자연 만료를, `revoked_at` 으로 강제 폐기 (로그아웃·비밀번호 변경·이상 활동) 를 표현한다. `device_name` / `ip_address` 는 멀티 디바이스 세션 관리·감사 로그용 보조 정보.

| Column | Type | Nullable | Description |
| :--- | :--- | :--- | :--- |
| `refresh_token_id` | `uuid` | NO | Primary Key |
| `user_id` | `uuid` | NO | Foreign Key → `users.user_id` (LAZY) |
| `token_hash` | `varchar(255)` | NO | 해시된 refresh token (Unique) |
| `device_name` | `varchar(255)` | YES | 발급 디바이스 식별 |
| `ip_address` | `varchar(255)` | YES | 발급 IP |
| `expires_at` | `datetime(6)` | NO | 만료 시각 |
| `revoked_at` | `datetime(6)` | YES | 폐기 시각 |
| `created_at` | `datetime(6)` | NO | 생성 시각 (BaseEntity) |
| `updated_at` | `datetime(6)` | NO | 수정 시각 (BaseEntity) |

---

### 2. Project Domain

#### `projects` (Project)

설계 작업의 최상위 단위. 한 프로젝트는 소유자 (`owner_user_id`) 1명, 멤버 N명, 워크스페이스 1개, revision N개, 산출물 N개, 핀 N개로 확장된다. 지번 정보 (`cadastral_pnu`, `cadastral_address`, `cadastral_geometry`) 를 GIS 폴리곤까지 보관해 부지 컨텍스트를 유지한다. `latest_revision_id` 는 가장 최근 SUCCESS 한 revision pointer (조회 가속용 캐시). `deleted_at` 은 soft delete — 실제 row 는 보존.

| Column | Type | Nullable | Description |
| :--- | :--- | :--- | :--- |
| `project_id` | `uuid` | NO | Primary Key |
| `owner_user_id` | `uuid` | YES | 프로젝트 소유자 → `users.user_id` (논리 FK) |
| `latest_revision_id` | `uuid` | YES | 최신 revision pointer → `revisions.revision_id` |
| `name` | `varchar(100)` | NO | 프로젝트 이름 |
| `description` | `text` | YES | 프로젝트 설명 |
| `cadastral_pnu` | `varchar(32)` | YES | 지번 PNU 코드 |
| `cadastral_address` | `varchar(255)` | YES | 지번 주소 |
| `cadastral_geometry` | `jsonb` | YES | 지번 경계 폴리곤 (List 4중첩 좌표) |
| `deleted_at` | `datetime(6)` | YES | Soft delete 시각 |
| `created_at` | `datetime(6)` | NO | 생성 시각 (BaseEntity) |
| `updated_at` | `datetime(6)` | NO | 수정 시각 (BaseEntity) |

#### `project_members` (ProjectMember)

소유자 외 협업 멤버십을 표현하는 N:M 조인 테이블. 현재 `member_role` 은 `CLIENT` 만 정의돼 있고 (디자이너는 owner 모델로 분리) 향후 역할 확장 시 새 enum 값으로 늘어난다. (`project_id`, `user_id`) Unique constraint 로 한 사용자가 같은 프로젝트에 중복 추가되는 것을 막는다. 초대 수락 시 row 가 생성되고, 강퇴·탈퇴 시 row 삭제.

Unique constraint: (`project_id`, `user_id`)

| Column | Type | Nullable | Description |
| :--- | :--- | :--- | :--- |
| `project_member_id` | `uuid` | NO | Primary Key |
| `project_id` | `uuid` | NO | Foreign Key → `projects.project_id` (LAZY) |
| `user_id` | `uuid` | NO | 멤버 사용자 → `users.user_id` (논리 FK) |
| `member_role` | `varchar(20)` | NO | enum(`CLIENT`) |
| `created_at` | `datetime(6)` | NO | 생성 시각 (BaseEntity) |
| `updated_at` | `datetime(6)` | NO | 수정 시각 (BaseEntity) |

---

### 3. Workspace Domain

#### `project_workspaces` (ProjectWorkspace)

프로젝트가 "현재 어느 단계에 있고 무엇을 작업 중인지" 만 따로 보관하는 1:1 테이블. `phase_status` (버블 다이어그램 / 변환 중 / IFC 편집) 가 FE 화면 라우팅을 결정한다. `bubble_snapshot_json` 은 버블 단계의 임시 작업 상태, `ifc_storage_url` / `current_revision` 은 IFC 편집 단계의 현재 가리키는 파일·리비전. `projects` 와 분리한 이유는 사용 빈도·갱신 빈도가 매우 높은 작업 컨텍스트를 본 엔티티와 분리해 락 충돌을 줄이기 위함.

`@MapsId` OneToOne — `project_id` 가 PK 이자 FK.

| Column | Type | Nullable | Description |
| :--- | :--- | :--- | :--- |
| `project_id` | `uuid` | NO | Primary Key & Foreign Key → `projects.project_id` |
| `phase_status` | `varchar(30)` | NO | enum(`BUBBLE_DRAFT`, `CONVERTING`, `IFC_EDIT`) |
| `bubble_snapshot_json` | `jsonb` | YES | 버블 다이어그램 스냅샷 JSON |
| `ifc_storage_url` | `varchar(2048)` | YES | 현재 IFC 파일 storage URL |
| `current_revision` | `varchar(50)` | YES | 현재 표시 중인 revision 식별자 |
| `created_at` | `datetime(6)` | NO | 생성 시각 (BaseEntity) |
| `updated_at` | `datetime(6)` | NO | 수정 시각 (BaseEntity) |

---

### 4. Revision Domain

#### `revisions` (Revision)

프로젝트의 시간순 스냅샷 트리. `parent_revision_id` 자기참조로 분기·머지가 가능하며 `revision_no` 는 같은 프로젝트 내 순번. `status` 가 `CREATING` 인 동안은 worker 가 작업 중이라는 의미고, `SUCCEEDED` 일 때만 `projects.latest_revision_id` 가 가리키는 후보가 된다. `title` / `summary` 는 사용자가 변경 내용을 기록하는 commit message 성격. BaseEntity 를 상속하지 않는 이유는 revision 은 생성 후 immutable 한 스냅샷이라 `updated_at` 이 의미 없기 때문.

BaseEntity 미상속 — `created_at` 만 직접 컬럼으로 관리.

| Column | Type | Nullable | Description |
| :--- | :--- | :--- | :--- |
| `revision_id` | `uuid` | NO | Primary Key |
| `project_id` | `uuid` | NO | 소속 프로젝트 → `projects.project_id` |
| `parent_revision_id` | `uuid` | YES | 부모 revision (자기참조) |
| `revision_no` | `int` | NO | 프로젝트 내 순번 |
| `created_by` | `uuid` | YES | 생성자 → `users.user_id` |
| `status` | `varchar(50)` | NO | `CREATING` / `SUCCEEDED` / `FAILED` 등 |
| `title` | `text` | YES | revision 제목 |
| `summary` | `text` | YES | revision 요약 |
| `created_at` | `datetime(6)` | NO | 생성 시각 |

#### `revision_scene_states` (RevisionSceneState)

한 revision 안에서 발생한 씬 단위 산출물 (예: IFC 모델 파일) 의 storage 위치를 추적. 한 revision 이 여러 씬을 가질 수 있어 (`scene_type` 별) 1:N. worker job 의 입력 (`jobs.source_scene_state_id`) 으로도 참조돼서, "어떤 씬 상태에서 출발한 작업인가" 를 역추적할 수 있다. immutable 스냅샷이라 BaseEntity 미상속.

BaseEntity 미상속.

| Column | Type | Nullable | Description |
| :--- | :--- | :--- | :--- |
| `scene_state_id` | `uuid` | NO | Primary Key |
| `revision_id` | `uuid` | NO | 소속 revision → `revisions.revision_id` |
| `project_id` | `uuid` | NO | 소속 프로젝트 → `projects.project_id` |
| `scene_type` | `varchar(50)` | NO | `IFC_MODEL` 등 씬 타입 |
| `storage_url` | `varchar(2048)` | NO | 씬 파일 storage URL |
| `created_at` | `datetime(6)` | NO | 생성 시각 |

---

### 5. Job Domain (FloorPlan / IfcEdit / Render 공유 물리 테이블)

> `jobs` / `job_steps` / `artifacts` 세 테이블은 FloorPlan, IfcEdit, Render 도메인이 같은 물리 테이블을 공유한다.
> 도메인별 `@Entity` (FloorPlanJob, IfcEditJob, RenderJob, JobRecord 등) 가 같은 row 를 각자의 시점으로 매핑하며, `job_type` 컬럼으로 구분한다.
> JobRecord / JobStepRecord / JobArtifactRecord 는 read-model projection. 모두 BaseEntity 미상속.

#### `jobs`

비동기 워커 작업의 헤더. 사용자가 "평면도 생성", "IFC 편집", "렌더링" 같은 액션을 요청할 때 한 row 가 생성되고 (`status = QUEUED`), 워커가 받아 `RUNNING` → `SUCCEEDED` / `FAILED` / `CANCELLED` 로 천이된다. `job_type` 으로 어떤 도메인 작업인지 구분하기 때문에 같은 물리 테이블을 FloorPlan / IfcEdit / Render 세 도메인이 공유. `request_payload` / `result_payload` 는 도메인별 자유 JSON 슬롯이고, `source_scene_state_id` / `source_revision_id` 로 입력 출처를 명시한다. `progress` 는 0–100 진행률 푸시용.

매핑 엔티티: FloorPlanJob, IfcEditJob, RenderJob, JobRecord

| Column | Type | Nullable | Description |
| :--- | :--- | :--- | :--- |
| `job_id` | `uuid` | NO | Primary Key |
| `project_id` | `uuid` | NO | 소속 프로젝트 → `projects.project_id` |
| `requested_by` | `uuid` | YES | 요청자 → `users.user_id` |
| `source_scene_state_id` | `uuid` | YES | 입력 씬 스냅샷 → `revision_scene_states.scene_state_id` |
| `source_revision_id` | `uuid` | YES | 입력 revision → `revisions.revision_id` |
| `source_scene_type` | `varchar(50)` | YES | 입력 씬 타입 |
| `job_type` | `varchar(50)` | NO | 도메인 구분 (`FLOORPLAN`, `IFC_EDIT`, `RENDER` 등) |
| `status` | `varchar(50)` | NO | `QUEUED`, `RUNNING`, `SUCCEEDED`, `FAILED`, `CANCELLED` |
| `progress` | `int` | NO | 진행률 0–100 |
| `request_payload` | `jsonb` | YES | 요청 payload (JsonNode) |
| `result_payload` | `jsonb` | YES | 결과 payload (JsonNode) |
| `error_message` | `text` | YES | 에러 메시지 |
| `created_at` | `datetime(6)` | NO | 생성 시각 |
| `started_at` | `datetime(6)` | YES | 실행 시작 시각 |
| `finished_at` | `datetime(6)` | YES | 종료 시각 |

#### `job_steps`

한 job 을 큐 메시지 단위로 쪼갠 실행 단계. `step_no` 순서대로 (또는 fan-out 으로) 실행되며 각 step 은 자기 워커 (`worker_type`, `command_routing_key`) 와 자기 payload (`input_payload` / `output_payload`) 를 가진다. `idempotency_key` 가 Unique constraint 라 같은 메시지가 재전송돼도 한 번만 처리되는 게 보장된다. `attempt_count` 로 재시도 횟수를, `error_code` / `error_message` 로 실패 진단을 남긴다.

매핑 엔티티: FloorPlanJobStep, IfcEditJobStep, RenderJobStep, JobStepRecord
Unique constraint: `idempotency_key`

| Column | Type | Nullable | Description |
| :--- | :--- | :--- | :--- |
| `job_step_id` | `uuid` | NO | Primary Key |
| `job_id` | `uuid` | NO | 소속 job → `jobs.job_id` |
| `step_no` | `int` | NO | 같은 job 내 단계 순서 |
| `worker_type` | `varchar(50)` | NO | 실행 워커 종류 |
| `command_routing_key` | `varchar(100)` | NO | 큐 라우팅 키 |
| `status` | `varchar(50)` | NO | `QUEUED`, `RUNNING`, `SUCCEEDED`, `FAILED`, `CANCELLED` |
| `progress` | `int` | NO | 진행률 0–100 |
| `attempt_count` | `int` | NO | 재시도 횟수 |
| `idempotency_key` | `varchar(255)` | NO | 중복 실행 방지 키 (Unique) |
| `input_payload` | `jsonb` | YES | 입력 payload (JsonNode) |
| `output_payload` | `jsonb` | YES | 출력 payload (JsonNode) |
| `error_code` | `text` | YES | 에러 코드 |
| `error_message` | `text` | YES | 에러 메시지 |
| `created_at` | `datetime(6)` | NO | 생성 시각 |
| `started_at` | `datetime(6)` | YES | 실행 시작 시각 |
| `finished_at` | `datetime(6)` | YES | 종료 시각 |

#### `artifacts`

job 이 만들어낸 산출물 파일 메타데이터. 실제 파일은 S3 / MinIO (`storage_url`) 에 있고 DB 는 인덱스만 보관. `artifact_type` 으로 산출물 종류 (IFC 모델 / 검증 리포트 / 편집 계획 / 렌더 이미지 등) 를 구분하고, `revision_id` / `job_id` 로 "어떤 revision 의 어떤 job 결과인지" 역추적할 수 있다. `metadata_json` 은 도메인별 부가 정보 슬롯.

매핑 엔티티: FloorPlanArtifact, IfcEditArtifact, RenderArtifact, JobArtifactRecord

| Column | Type | Nullable | Description |
| :--- | :--- | :--- | :--- |
| `artifact_id` | `uuid` | NO | Primary Key |
| `project_id` | `uuid` | NO | 소속 프로젝트 → `projects.project_id` |
| `revision_id` | `uuid` | YES | 연관 revision → `revisions.revision_id` |
| `job_id` | `uuid` | NO | 산출 job → `jobs.job_id` |
| `artifact_type` | `varchar(50)` | NO | `IFC_MODEL`, `VALIDATION_REPORT`, `EDIT_PLAN`, `RENDER_IMAGE` 등 |
| `file_name` | `varchar(255)` | YES | 파일명 |
| `mime_type` | `varchar(100)` | YES | MIME 타입 |
| `storage_url` | `varchar(2048)` | NO | 산출물 storage URL |
| `metadata_json` | `jsonb` | YES | 부가 메타데이터 (JsonNode) |
| `created_at` | `datetime(6)` | NO | 생성 시각 |

---

### 6. Pin Domain

#### `project_pins` (ProjectPin)

IFC 뷰어 위에 사용자가 찍은 코멘트 핀. 카메라 위치 (`camera_x/y/z`) 와 월드 좌표 (`world_x/y/z`) 를 둘 다 저장해서 핀을 클릭했을 때 작성 당시의 시점으로 카메라를 복원할 수 있게 한다. `target_element_id` 로 지목한 IFC element 를 명시하고, `status` (`OPEN`/`RESOLVED`) 로 이슈 트래커처럼 동작한다. `comment_count` / `last_comment_at` / `last_comment_author_user_id` 는 핀 리스트 조회 성능을 위한 비정규화 필드. `deleted_at` 은 soft delete, `version` 은 동시 수정 충돌 방지용 낙관적 락.

Embeddable `PinPosition (x, y, z)` 가 `@AttributeOverrides` 로 `camera_*`, `world_*` 6 컬럼으로 펼쳐짐.
Index: `idx_project_pins_project_id`, `idx_project_pins_deleted_at`.

| Column | Type | Nullable | Description |
| :--- | :--- | :--- | :--- |
| `pin_id` | `uuid` | NO | Primary Key |
| `project_id` | `uuid` | NO | Foreign Key → `projects.project_id` (LAZY) |
| `author_user_id` | `uuid` | YES | 작성자 → `users.user_id` (read-only join) |
| `status` | `varchar(20)` | NO | enum(`OPEN`, `RESOLVED`) |
| `camera_x` | `double precision` | NO | 카메라 위치 X (PinPosition) |
| `camera_y` | `double precision` | NO | 카메라 위치 Y |
| `camera_z` | `double precision` | NO | 카메라 위치 Z |
| `world_x` | `double precision` | NO | 월드 위치 X |
| `world_y` | `double precision` | NO | 월드 위치 Y |
| `world_z` | `double precision` | NO | 월드 위치 Z |
| `target_element_id` | `varchar(100)` | NO | 지목한 IFC element id |
| `content` | `text` | NO | 핀 본문 |
| `comment_count` | `int` | NO | 비정규화된 댓글 수 |
| `last_comment_at` | `datetime(6)` | NO | 마지막 댓글 시각 |
| `last_comment_author_user_id` | `uuid` | YES | 마지막 댓글 작성자 → `users.user_id` |
| `resolved_by_user_id` | `uuid` | YES | resolve 한 사용자 → `users.user_id` |
| `resolved_at` | `datetime(6)` | YES | resolve 시각 |
| `deleted_at` | `datetime(6)` | YES | Soft delete 시각 |
| `version` | `bigint` | NO | `@Version` 낙관적 락 |
| `created_at` | `datetime(6)` | NO | 생성 시각 (BaseEntity) |
| `updated_at` | `datetime(6)` | NO | 수정 시각 (BaseEntity) |

#### `comments` (ProjectPinComment)

핀에 달리는 스레드 댓글. 한 `project_pins` row 가 N 개의 `comments` row 를 가진다. 댓글에도 자체 `status` (OPEN/RESOLVED) 와 resolve 메타데이터가 있어, 댓글 단위로 해결 처리가 가능하다 (핀 전체 resolve 와 별개). `deleted_at` soft delete 패턴. 댓글이 추가될 때 부모 `project_pins.comment_count` / `last_comment_*` 가 함께 갱신되도록 서비스 레이어가 처리.

Index: `idx_comments_pin_id`, `idx_comments_deleted_at`.

| Column | Type | Nullable | Description |
| :--- | :--- | :--- | :--- |
| `comment_id` | `uuid` | NO | Primary Key |
| `pin_id` | `uuid` | NO | Foreign Key → `project_pins.pin_id` (LAZY) |
| `author_user_id` | `uuid` | YES | 작성자 → `users.user_id` (read-only join) |
| `content` | `text` | NO | 댓글 본문 |
| `status` | `varchar(20)` | NO | enum(`OPEN`, `RESOLVED`) |
| `resolved_by_user_id` | `uuid` | YES | resolve 한 사용자 → `users.user_id` |
| `resolved_at` | `datetime(6)` | YES | resolve 시각 |
| `deleted_at` | `datetime(6)` | YES | Soft delete 시각 |
| `created_at` | `datetime(6)` | NO | 생성 시각 (BaseEntity) |
| `updated_at` | `datetime(6)` | NO | 수정 시각 (BaseEntity) |

#### `project_pin_read_states` (ProjectPinReadState)

사용자가 특정 프로젝트의 핀 목록을 마지막으로 본 시각을 기록. `last_read_at` 이후에 생성된 핀 / 코멘트를 "새 알림" 으로 표시하는 데 쓰인다. (`project_id`, `user_id`) Composite PK 로 한 사용자×프로젝트 조합당 한 row 만 존재. 읽음 처리 호출 때마다 upsert.

Composite PK: (`project_id`, `user_id`). `@IdClass(ProjectPinReadStateId)`.
Index: `idx_project_pin_read_states_user`, `idx_project_pin_read_states_last_read_at`.

| Column | Type | Nullable | Description |
| :--- | :--- | :--- | :--- |
| `project_id` | `uuid` | NO | Primary Key (composite) → `projects.project_id` |
| `user_id` | `uuid` | NO | Primary Key (composite) → `users.user_id` |
| `last_read_at` | `datetime(6)` | NO | 마지막 읽음 시각 |
| `created_at` | `datetime(6)` | NO | 생성 시각 (BaseEntity) |
| `updated_at` | `datetime(6)` | NO | 수정 시각 (BaseEntity) |

#### `pin_comment_read_states` (PinCommentReadState)

`project_pin_read_states` 와 같은 패턴을 핀 1개의 댓글 스레드 단위로 적용. 사용자가 한 핀의 댓글을 어디까지 읽었는지 (`last_read_comment_id`, `last_read_at`) 추적해 새 댓글 뱃지를 표시한다. (`pin_id`, `user_id`) Composite PK.

Composite PK: (`pin_id`, `user_id`). `@IdClass(PinCommentReadStateId)`.
Index: `idx_pin_comment_read_states_user`, `idx_pin_comment_read_states_last_read_at`.

| Column | Type | Nullable | Description |
| :--- | :--- | :--- | :--- |
| `pin_id` | `uuid` | NO | Primary Key (composite) → `project_pins.pin_id` |
| `user_id` | `uuid` | NO | Primary Key (composite) → `users.user_id` |
| `last_read_comment_id` | `uuid` | YES | 마지막으로 읽은 댓글 → `comments.comment_id` |
| `last_read_at` | `datetime(6)` | NO | 마지막 읽음 시각 |
| `created_at` | `datetime(6)` | NO | 생성 시각 (BaseEntity) |
| `updated_at` | `datetime(6)` | NO | 수정 시각 (BaseEntity) |

---

### 7. Notification Domain

#### `project_invitation_notifications` (ProjectInvitationNotification)

프로젝트 초대 알림 inbox. 누군가가 사용자를 프로젝트 멤버로 초대할 때 한 row 가 생성되고, 수신자 알림 UI 에서 읽으면 `is_read = true` + `read_at` 으로 갱신된다. `project_name` / `inviter_name` 은 알림 생성 당시의 값을 그대로 스냅샷 (`updatable=false`) 으로 박아둬, 이후 프로젝트 이름이 바뀌거나 초대자 이름이 바뀌어도 알림 본문은 그 시점 그대로 보존된다 — 따라서 `users` / `projects` 변경에 영향받지 않는다.

Index: `idx_project_invitation_notifications_recipient_created_at`, `idx_project_invitation_notifications_recipient_read_created_at`.

| Column | Type | Nullable | Description |
| :--- | :--- | :--- | :--- |
| `notification_id` | `uuid` | NO | Primary Key |
| `recipient_user_id` | `uuid` | NO | 알림 수신자 → `users.user_id` (insert-only) |
| `inviter_user_id` | `uuid` | NO | 초대자 → `users.user_id` (insert-only) |
| `project_id` | `uuid` | NO | 초대된 프로젝트 → `projects.project_id` (insert-only) |
| `project_name` | `varchar(100)` | NO | 초대 시점 프로젝트 이름 (insert-only 스냅샷) |
| `inviter_name` | `varchar(100)` | NO | 초대 시점 초대자 이름 (insert-only 스냅샷) |
| `is_read` | `boolean` | NO | 읽음 여부 |
| `read_at` | `datetime(6)` | YES | 읽은 시각 |
| `created_at` | `datetime(6)` | NO | 생성 시각 (BaseEntity) |
| `updated_at` | `datetime(6)` | NO | 수정 시각 (BaseEntity) |

---

### Enum 정리

| Enum | 값 |
| :--- | :--- |
| `UserType` | `DESIGNER`, `CUSTOMER` |
| `UserStatus` | `ACTIVE`, `WITHDRAWN`, `BLOCKED` |
| `ProjectMemberRole` | `CLIENT` |
| `PhaseStatus` | `BUBBLE_DRAFT`, `CONVERTING`, `IFC_EDIT` |
| `PinStatus` | `OPEN`, `RESOLVED` |

## 참고

- **BaseEntity 미상속 테이블**: `revisions`, `revision_scene_states`, `jobs`, `job_steps`, `artifacts` — `updated_at` 없음, `created_at` 만 직접 컬럼.
- **공유 물리 테이블**: `jobs` / `job_steps` / `artifacts` 는 FloorPlan, IfcEdit, Render 도메인 3종 + JobRecord(read-model) 가 같은 테이블을 매핑. 도메인 구분은 `job_type` 컬럼.
- **논리 FK**: `revisions`, `revision_scene_states`, `jobs`, `job_steps`, `artifacts`, `project_invitation_notifications` 는 JPA `@ManyToOne` 대신 UUID 컬럼으로만 참조. DB 레벨 FK 제약은 마이그레이션 정책에 따름.
- **읽음 추적 테이블**: `project_pin_read_states`, `pin_comment_read_states` 는 composite-PK (`@IdClass`) 구조.