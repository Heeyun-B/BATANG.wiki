## 1. Auth (`/api/v1/auth`)

회원가입과 로그인 토큰 발급/회전을 담당하는 인증 핵심 영역. 비로그인 흐름이 대부분이고, `/me` 와 `/logout`, 회원 탈퇴만 로그인 사용자가 호출한다.

| Method | Path | 사용 대상 | 설명 | Request | Response | Status / Auth |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| POST | `/email/send-code` | 비로그인 사용자, 회원가입 페이지 | 가입 폼에서 입력한 이메일이 본인 소유인지 확인하기 위해 6자리 인증 코드를 발송한다. 동일 이메일로 짧은 시간 내 재요청 시 throttle 적용을 고려할 영역. | Body `SendEmailCodeRequest { email }` | `SendEmailCodeResponse { message, expiresAt }` | 200 / 400 · ✕ |
| POST | `/email/verify-code` | 비로그인 사용자, 회원가입 페이지 | 발송된 코드를 검증해 1회용 `verifiedToken` 을 발급. 이 토큰은 같은 세션의 다음 단계 (`/signup`) 에서만 유효하며, 코드 자체는 검증 후 즉시 폐기된다. | Body `VerifyEmailCodeRequest { email, code }` | `VerifyEmailCodeResponse { verifiedToken }` | 200 / 400 · ✕ |
| POST | `/signup` | 비로그인 사용자, 회원가입 최종 제출 | 이메일·비밀번호·이름·역할 (DESIGNER/CUSTOMER) + 위 단계의 `verifiedToken` 을 함께 보내 계정을 생성. 이메일 unique 충돌은 409. 생성된 계정은 별도 로그인 흐름을 다시 거쳐 토큰 발급. | Body `SignupRequest { email, password, name, userType, verifiedToken }` | `SignupResponse { userId, email, name, userType }` | 201 / 400 / 409 · ✕ |
| POST | `/login` | 비로그인 사용자, 로그인 페이지 | 이메일·비밀번호 검증 후 access + refresh 토큰 쌍 발급. refresh 토큰은 디바이스별로 `refresh_tokens` 테이블에 해시로 저장된다. | Body `LoginRequest { email, password }` | `LoginResponse { accessToken, refreshToken, user { userId, email, name, userType } }` | 200 / 401 · ✕ |
| POST | `/refresh` | 모든 클라이언트 (FE 자동 호출) | access 토큰 만료 직전/직후에 호출. 받은 refresh 토큰을 해시 비교해 폐기하고 새 토큰 쌍을 발급하는 rotation 방식. 한 번 사용된 refresh 는 재사용 불가. | Body `RefreshTokenRequest { refreshToken }` | `RefreshTokenResponse { accessToken, refreshToken }` | 200 / 401 · ✕ |
| POST | `/logout` | 로그인 사용자, 헤더 로그아웃 버튼 | 현재 토큰을 폐기 처리. 멀티 디바이스에 별도 세션이 있더라도 그 세션은 영향받지 않는다. | — | — | 200 · ✓ |
| GET | `/me` | 로그인 사용자, 앱 초기 로딩 / 헤더 | 토큰으로부터 식별된 사용자의 기본 프로필 (역할 포함) 을 반환. FE 가 로그인 상태 복원할 때 사용. | — | `MemberInfoResponse { userId, email, name, userType }` | 200 · ✓ |
| DELETE | `/me` | 로그인 사용자, 마이페이지 회원 탈퇴 | 비밀번호 재확인 후 `users.status = WITHDRAWN` 으로 변경. 실제 row 는 보존돼 작성한 핀/댓글 등 흔적은 남는다. | Body `WithdrawRequest { password }` | — | 200 / 401 · ✓ |

---

## 2. Test Seed (`/api/v1/test/users`) — 개발 전용

| Method | Path | 사용 대상 | 설명 | Request | Response | Status / Auth |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| POST | `/seed` | 개발자 / E2E 테스트 스크립트 | 로컬·개발 환경에서 협업·초대 시나리오를 즉시 만들기 위해 미리 정의된 테스트 계정 6명을 일괄 생성한다. 운영 환경에서는 비활성화 권장. | — | `SeedTestUsersResponse { createdUsers[] }` | 200 · ✕ |

---

## 3. Project (`/api/v1/projects`)

프로젝트 라이프사이클 (생성 / 수정 / 검색 / 삭제 / 멤버 관리) 의 hub. 거의 모든 작업이 여기서 시작되며, 일부 액션은 owner 권한이 강제된다.

| Method | Path | 사용 대상 | 설명 | Request | Response | Status / Auth |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| POST | `` | 로그인 사용자, 대시보드 "새 프로젝트" | 새 프로젝트를 만들고 호출자를 owner 로 지정. 빈 워크스페이스 (`project_workspaces`) 가 함께 생성돼 곧장 BUBBLE_DRAFT 단계로 진입할 수 있다. | Body `CreateProjectRequest { projectName, description }` | `CreateProjectResponse { projectId, projectName, ownerId, createdAt }` | 201 / 400 · ✓ |
| PATCH | `/{projectId}` | Owner, 프로젝트 설정 | 프로젝트 이름·설명만 수정. 다른 도메인 데이터 (씬·핀 등) 와 영향 없는 가벼운 메타 변경. | Body `UpdateProjectRequest { projectName, description }` | `UpdateProjectResponse { projectId, projectName, updatedAt }` | 200 / 403 / 404 · ✓ |
| GET | `` | 로그인 사용자, 대시보드 메인 | 호출자가 owner 거나 멤버인 프로젝트를 1-base 페이지로 반환. 워크스페이스 phase 와 마지막 수정 시각 등 카드 표시용 메타 포함. | Query `page=1` | `ProjectListResponse { projects[], page, totalPages }` | 200 · ✓ |
| GET | `/{projectId}` | 로그인 사용자, 워크스페이스 진입 | 워크스페이스 화면을 그리는 데 필요한 모든 정보를 한 번에 반환. `phase` 가 BUBBLE_DRAFT 면 `bubbleSnapshot`, IFC_EDIT 면 `ifcUrl` 이 포함된다. | — | `ProjectDetailResponse { projectId, projectName, phase, siteInfo, bubbleSnapshot/ifcUrl, participants[] }` | 200 / 403 / 404 · ✓ |
| GET | `/search` | 로그인 사용자, 대시보드 검색바 | 자신의 프로젝트만 이름 키워드로 검색. 협업 멤버로 들어가 있는 프로젝트는 별도 정책 — 현재 구현은 owner 기준. | Query `keyword*`, `page=1` | `ProjectListResponse` | 200 / 400 · ✓ |
| GET | `/{projectId}` | (위 항목과 동일) | — | — | — | — |
| DELETE | `` | Owner, 다중 선택 삭제 | 선택된 프로젝트들을 soft delete (`projects.deleted_at`). 실제 row 와 산출물은 보존돼 복구·감사 가능. | Body `DeleteProjectsRequest { projectIds[] }` | `DeleteProjectsResponse { deletedCount }` | 200 / 403 · ✓ |
| POST | `/{projectId}/site` | Owner, 부지 등록 모달 | 지번 PNU / 주소 / 폴리곤 (GeoJSON 다중 polygon 좌표) 을 등록. 등록 후에는 버블 다이어그램·평면도 작업의 부지 기준으로 작동. | Body `RegisterProjectSiteRequest { address, cadastralData }` | `ProjectSiteResponse { siteId, address, createdAt }` | 200 / 400 / 403 / 404 · ✓ |
| POST | `/{projectId}/invitations` | Owner, 협업 초대 모달 | 가입된 사용자를 email 로 찾아 `CLIENT` 멤버로 추가하고 `project_invitation_notifications` row 를 만든다. 동일 사용자 재초대는 409. | Body `ProjectInvitationRequest { inviteeEmail }` | `ProjectInvitationResponse { invitationId, inviteeEmail, status }` | 201 / 403 / 404 / 409 · ✓ (owner) |
| DELETE | `/{projectId}/members/{userId}` | Owner, 멤버 관리 화면 | 특정 CLIENT 멤버를 강퇴. 멤버가 남긴 핀/댓글 등은 그대로 보존되고, 단순히 접근 권한만 회수된다. | — | `ProjectMemberRemovalResponse { removedUserId }` | 200 / 403 / 404 · ✓ (owner) |

---

## 4. User Search (`/api/v1/users`)

| Method | Path | 사용 대상 | 설명 | Request | Response | Status / Auth |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| GET | `/search` | Owner, 협업 초대 모달의 사용자 lookup | 초대 가능한 가입자를 email 부분 일치로 검색해 후보 리스트 반환. 이미 멤버인 사용자는 결과에서 제외하거나 표시만 다르게 한다. | Query `email*` | `List<UserSearchResponse> [{ userId, email, name, userType }]` | 200 / 400 · ✓ |

---

## 5. Workspace (`/api/v1/projects/{projectId}/workspace`)

워크스페이스에서 발생하는 상태 영속/회복/AI 콜백을 처리. 실시간 collab 이벤트는 STOMP 채널 (섹션 15) 로 분리.

| Method | Path | 사용 대상 | 설명 | Request | Response | Status / Auth |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| GET | `/history` | Project member, 워크스페이스 진입 직후 | Redis 에 캐시된 최신 워크스페이스 스냅샷 (phase·site·bubble·floorplan) 을 한 번에 조회. 워크스페이스 재방문 시 끊긴 작업을 복원하는 용도. | — | `WorkspaceHistorySnapshotResponse { phase, siteInfo, bubbleSnapshot, floorPlanSnapshot }` | 200 / 403 / 404 · ✓ |
| POST | `/bubble/save` | Project member, BUBBLE_DRAFT 단계 "저장" | 사용자가 명시적으로 누른 저장 액션 — Redis 임시 상태를 RDB `project_workspaces.bubble_snapshot_json` 에 영속. 자동 저장과 분리해 사용자가 의도한 시점만 정식 기록. | Body `SaveBubbleSnapshotRequest { bubbleData }` | `SaveBubbleSnapshotResponse { snapshotId, savedAt }` | 200 / 400 / 403 / 404 · ✓ |
| POST | `/floor-plan/webhook` | AI 워커 (Python) | 평면도 / IFC 변환 잡이 완료되면 워커가 호출. BE 는 그 시점에 PubSub 으로 STOMP 클라이언트에게 실시간 알림을 발행한다. 외부에서 들어오므로 시그니처·IP 화이트리스트 등 별도 정책 필요. | Body `PublishFloorPlanUpdatedRequest { jobId, status, imageUrl }` | — | 200 · ⚠ |
| POST | `/floor-plan/save` | Project member, IFC_EDIT 단계 "저장" | 2D/3D 편집기에서 사용자가 누른 저장 — 결과 IFC 데이터를 RDB 에 영속하고 새 revision 을 트리거한다. | Body `SaveFloorPlanSnapshotRequest { ifcData, metadata }` | `SaveFloorPlanSnapshotResponse { snapshotId, savedAt }` | 200 / 400 / 403 / 404 · ✓ |

---

## 6. IFC Export (`/api/v1/projects/{projectId}/ifc`)

| Method | Path | 사용 대상 | 설명 | Request | Response | Status / Auth |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| GET | `/export` | Project member, IFC 다운로드 버튼 | 현재 프로젝트의 IFC 파일에 대해 S3 presigned URL 을 발급한다. URL 만료 시각도 함께 반환돼 FE 는 만료 직전 재요청 가능. | — | `ExportFloorPlanIfcResponse { downloadUrl, expiresAt }` | 200 / 403 / 404 / 502 · ✓ |

---

## 7. Floor Plan (`/api/v1/projects`)

| Method | Path | 사용 대상 | 설명 | Request | Response | Status / Auth |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| POST | `/{projectId}/floor-plans/generate` | Project member, BUBBLE → 평면도 변환 트리거 | 비동기 평면도 생성 잡을 등록. body 에 `layoutImport` 가 있으면 그 데이터를, 없으면 워크스페이스 bubble snapshot 을 입력으로 사용. 결과는 진행 상태 폴링·STOMP push 로 받는다. | Body `CreateFloorPlanGenerateRequest { layoutImport? }` | `CreateFloorPlanGenerateResponse { jobId, jobStepId, targetRevisionId, expectedOutputArtifactId }` | 200 / 400 / 403 / 404 / 409 / 502 · ✓ |

---

## 8. IFC Edit (`/api/v1/projects`)

자연어 채팅 / 직접 페이로드 / 2D LLM / 3D LLM 네 가지 모드로 IFC 편집 잡을 발행. 동일 프로젝트에서 동시 active 편집 잡은 1개만 허용 (`uq_jobs_project_active_ifc_edit` Unique 로 강제, 충돌 시 409).

| Method | Path | 사용 대상 | 설명 | Request | Response | Status / Auth |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| POST | `/{projectId}/chat-commands` | Project member, IFC_EDIT 채팅 입력 | 채팅 메시지를 받아 `sceneType` (2D / 3D) 에 따라 적절한 LLM 파이프라인으로 분기. FE 는 jobId 로 진행 상태를 받는다. | Body `ChatCommandRequest { content, sceneType }` | `IfcEditJobResponse { jobId, jobStepId, targetRevisionId }` | 200 / 400 / 403 / 404 / 409 / 502 · ✓ |
| POST | `/{projectId}/ifc-edit/direct` | Project member, 디버그/디자이너 도구 | LLM 우회 — 엔진 페이로드를 직접 받는 raw 진입점. 자동화 스크립트나 디자이너용 고급 도구에서 사용. | Body `DirectIfcEditRequest { payload }` | `IfcEditJobResponse` | 200 / 400 / 403 / 404 / 409 / 502 · ✓ |
| POST | `/{projectId}/ifc-edit/2d-llm` | Project member, 2D 편집기 LLM 버튼 | 자연어 instruction → 2D LLM 이 변경 계획 생성 → Edit Apply 워커가 적용. 2-step 잡. | Body `LlmIfcEditRequest { instruction }` | `IfcEditJobResponse` | 200 / 400 / 403 / 404 / 409 / 502 · ✓ |
| POST | `/{projectId}/ifc-edit/3d-llm` | Project member, 3D 편집기 LLM 버튼 | 자연어 instruction → 3D LLM 이 변경 계획 생성 → Edit Apply 워커가 적용. 2D 와 별도 LLM 사용. | Body `LlmIfcEditRequest { instruction }` | `IfcEditJobResponse` | 200 / 400 / 403 / 404 / 409 / 502 · ✓ |

---

## 9. Render (`/api/v1/projects`)

Stable Diffusion + ControlNet soft_lock 파이프라인에 H-3 Real-ESRGAN 업스케일까지 묶은 production 렌더 경로. 워커 default 가 `run_ifc2img_soft_lock_photo_pipeline` 으로 승격됨.

| Method | Path | 사용 대상 | 설명 | Request | Response | Status / Auth |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| GET | `/{projectId}/renders` | Project member, 렌더 갤러리 페이지 | 프로젝트의 렌더 결과를 최신순으로 리스트. 각 항목의 `imageUrl` 은 S3 presigned, 타임스탬프는 UTC ISO-8601. | — | `List<ProjectRenderResponse> [{ jobId, imageUrl, status, createdAt, completedAt }]` | 200 / 400 / 403 / 404 · ✓ |
| GET | `/{projectId}/renders/{renderId}` | Project member, 렌더 상세/미리보기 | 단일 렌더 잡의 상세 조회. `imageUrl` presigned URL 은 호출 시점에 새로 발급된다. | — | `ProjectRenderResponse` | 200 / 400 / 403 / 404 / 502 · ✓ |
| POST | `/{projectId}/renders` | Project member, 렌더 생성 버튼 | SD + ControlNet soft_lock 렌더 잡을 큐잉. 카메라·조명·스타일 입력은 prompt 빌드와 시드 결정에 영향. 단일 호출 = 하나의 시각/스타일 산출물. | Body `CreateRenderRequest { cameraPosition, lighting, style }` | `CreateRenderResponse { jobId, jobStepId, status }` | 200 / 400 / 403 / 404 / 409 / 502 · ✓ |

---

## 10. Job (`/api/v1/jobs`)

| Method | Path | 사용 대상 | 설명 | Request | Response | Status / Auth |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| GET | `/{jobId}` | 모든 비동기 잡 호출자, FE 폴링 | floorplan / ifc-edit / render 도메인 잡의 상태를 공통 응답 shape 으로 반환. `type` 필드로 도메인 구분, `resultIdentifiers` 로 산출물 위치 힌트 제공. | — | `GetJobStatusResponse { jobId, status, type, resultIdentifiers }` | 200 / 400 / 403 / 404 · ✓ |

---

## 11. Pin (`/api/v1/projects/{projectId}/pins`)

IFC 뷰어 위의 코멘트 핀. 카메라/월드 좌표 + IFC element 타겟을 묶어 저장하므로 클릭 시 원래 시점으로 카메라 복원 가능. 모든 사용 대상은 동일 프로젝트의 owner 또는 CLIENT 멤버.

| Method | Path | 사용 대상 | 설명 | Request | Response | Status / Auth |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| GET | `` | Project member, 핀 사이드 패널 | 프로젝트 핀 목록을 1-base 페이지로. 비정규화된 `commentCount` / `lastCommentAt` 가 카드 표시에 사용된다. | Query `page=1`, `size=20` | `GetProjectPinsResponse { pins[], page, totalPages }` | 200 / 403 / 404 · ✓ |
| POST | `/read` | Project member, 핀 패널 열림 이벤트 | 프로젝트 핀 전체를 읽음 처리 — `project_pin_read_states` 의 (project_id, user_id) row 를 upsert. 이후 새 핀 뱃지 카운트 기준점. | — | — | 200 · ✓ |
| POST | `` | Project member, IFC 뷰어에서 핀 찍기 | 카메라 위치 + 월드 좌표 + 지목한 IFC element id + 본문을 받아 핀 생성. 작성자는 토큰의 사용자로 자동 지정. | Body `CreatePinRequest { cameraPosition, worldPosition, targetElementId, content }` | `CreatePinResponse { pinId, status, createdAt }` | 201 / 400 / 403 / 404 · ✓ |
| PATCH | `/{pinId}/position` | Project member, 핀 위치 보정 | 카메라/월드 좌표를 새로 덮어쓴다. `@Version` 낙관적 락이 적용돼 동시 수정 시 409. | Body `UpdatePinPositionRequest { cameraPosition, worldPosition }` | `UpdatePinPositionResponse { pinId, cameraPosition, worldPosition, updatedAt }` | 200 / 400 / 403 / 404 / 409 · ✓ |
| PATCH | `/{pinId}/resolve` | Project member, 핀 해결 버튼 | 핀을 `RESOLVED` 로 전환하고 `resolvedAt` / `resolvedByUserId` 를 기록. 댓글의 resolve 와 별개 — 핀 단위 종결 상태. | — | `ResolvePinResponse { pinId, status, resolvedAt }` | 200 / 403 / 404 / 409 · ✓ |
| DELETE | `/{pinId}` | Project member (작성자 또는 owner) | 핀과 하위 댓글을 soft delete (`deleted_at`). 실제 row 는 보존되어 감사 / 복구 가능. | — | — | 200 / 403 / 404 · ✓ |

---

## 12. Pin Comment (`/api/v1/projects/{projectId}/pins/{pinId}/comments`)

핀 스레드의 댓글. 댓글이 추가될 때 부모 핀의 `comment_count` / `last_comment_at` 가 같이 갱신돼 핀 카드 표시 성능을 보장한다.

| Method | Path | 사용 대상 | 설명 | Request | Response | Status / Auth |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| GET | `` | Project member, 핀 상세 패널 | 한 핀의 댓글 페이지 조회 (1-base). 작성자 정보·resolve 상태 포함. | Query `page=1`, `size=20` | `GetPinCommentsResponse { comments[], page, totalPages }` | 200 / 403 / 404 · ✓ |
| POST | `` | Project member, 댓글 작성 폼 | 댓글 row 생성 + 부모 핀 비정규화 필드 (`comment_count`, `last_comment_*`) 갱신을 서비스 레이어에서 함께 수행. | Body `CreatePinCommentRequest { content }` | `CreatePinCommentResponse { commentId, content, createdAt }` | 201 / 400 / 403 / 404 · ✓ |
| PATCH | `/{commentId}` | Project member (작성자) | 댓글 본문 수정. 작성자 본인만 허용. | Body `UpdatePinCommentRequest { content }` | `UpdatePinCommentResponse { commentId, content, updatedAt }` | 200 / 400 / 403 / 404 · ✓ |
| PATCH | `/{commentId}/resolve` | Project member, 댓글 해결 버튼 | 댓글 단위로 `RESOLVED` 처리. 핀 전체 resolve 와 독립적으로 동작해, 핀이 OPEN 상태여도 일부 댓글만 RESOLVED 일 수 있다. | — | `ResolvePinCommentResponse { commentId, status, resolvedAt }` | 200 / 403 / 404 · ✓ |
| DELETE | `/{commentId}` | Project member (작성자 또는 owner) | 댓글 soft delete. 부모 핀의 `comment_count` 는 별도 정책 (집계 조회 시 deleted_at 필터). | — | — | 200 / 403 / 404 · ✓ |
| POST | `/read` | Project member, 핀 상세 진입 시 | 해당 핀 댓글을 모두 읽음 처리 — `pin_comment_read_states` upsert. 댓글 뱃지 카운트 기준점. | — | — | 200 · ✓ |

---

## 13. Chat Log (`/api/v1/projects`)

| Method | Path | 사용 대상 | 설명 | Request | Response | Status / Auth |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| GET | `/{projectId}/chat-logs` | Project member, IFC_EDIT 채팅 히스토리 | 채팅 명령으로 발행된 잡 (virtual job) 의 시간순 로그를 페이지로. **0-base 페이지네이션** — 다른 도메인과 다르니 FE 통합 시 주의. | Query `page=0`, `size=50` (1–100) | `GetProjectChatLogsResponse { chatLogs[], currentPage, totalPages }` | 200 / 403 / 404 · ✓ |

---

## 14. Notification (`/api/v1/notifications`)

| Method | Path | 사용 대상 | 설명 | Request | Response | Status / Auth |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| GET | `/invitations` | 로그인 사용자, 알림 드롭다운 | 호출자가 수신한 프로젝트 초대 알림 목록. `isRead` 쿼리로 안 읽음/읽음/전체 필터링. | Query `isRead?` | `ProjectInvitationNotificationListResponse { notifications[], unreadCount }` | 200 · ✓ |
| PATCH | `/invitations/{notificationId}/read` | 로그인 사용자, 알림 클릭 | 알림 1건을 읽음으로 표시. 알림 본문은 초대 시점 스냅샷이라 프로젝트 이름 / 초대자 이름이 추후 바뀌어도 영향 없음. | — | `ProjectInvitationNotificationReadResponse { notificationId, isRead }` | 200 / 403 / 404 · ✓ |
| GET | `/stream` | 로그인 사용자, 앱 마운트 후 상시 연결 | 사용자 단일 SSE 채널. keep-alive 와 no-cache 헤더가 설정돼 프록시·브라우저 캐싱을 회피. 새 알림이 발생하면 서버가 push. | — | `SseEmitter (text/event-stream)` | 200 · ✓ |

---

## 15. WebSocket (STOMP) — `WorkspaceStompController`

협업 실시간 채널. 클라이언트는 `/app/...` 로 publish, 서버가 `/topic/...` 또는 `/user/queue/...` 로 push. 사용 대상은 모두 같은 프로젝트의 owner 또는 CLIENT 멤버.

| Destination | 사용 대상 | 설명 | Payload | Response 라우팅 | Auth |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `/app/project/{projectId}/chat/command` | Project member, 채팅 입력 (실시간 모드) | 채팅 명령을 STOMP 로 보내고 사용자별 큐로 잡 ID 를 받는다. REST `/chat-commands` 의 실시간 변종. | `ChatCommandRequest` | `/user/queue/chat/accepted` ← `IfcEditJobResponse` | Principal |
| `/app/project/{projectId}/bubble/update` | Project member, 버블 다이어그램 편집 중 | 버블 draft 업데이트 이벤트를 같은 프로젝트의 다른 세션에 relay. PubSub broadcast. | `BubbleUpdateRequest` | PubSub broadcast | Principal |
| `/app/project/{projectId}/bubble/undo` | Project member, 버블 Ctrl+Z | 버블 다이어그램 undo 명령 — 클라이언트 간 동기화. | `BubbleUndoRequest` | PubSub broadcast | Principal |
| `/app/project/{projectId}/bubble/redo` | Project member, 버블 Ctrl+Y | 버블 다이어그램 redo. | `BubbleRedoRequest` | PubSub broadcast | Principal |
| `/app/project/{projectId}/floor-plan/update` | Project member, 2D/3D 편집 중 | 2D/3D draft 업데이트 relay. 카메라 위치·선택된 객체 등 ephemeral 상태도 포함될 수 있음. | `FloorPlanRealtimeUpdateRequest` | PubSub broadcast | Principal |
| `/app/project/{projectId}/floor-plan/undo` | Project member, 2D/3D Ctrl+Z | 2D/3D 편집 undo. | `FloorPlanUndoRequest` | PubSub broadcast | Principal |
| `/app/project/{projectId}/floor-plan/redo` | Project member, 2D/3D Ctrl+Y | 2D/3D 편집 redo. | `FloorPlanRedoRequest` | PubSub broadcast | Principal |
| `/app/project/{projectId}/command` | Project member, 워크스페이스 명령 envelope | 구조화된 작업 의도 (예: 도구 전환, 모드 전환) 를 envelope 형태로 접수. 서버가 사용자 큐로 ack 응답. | `WorkspaceCommandEnvelope` | `/user/queue/command/accepted` ← `WorkspaceCommandAckResponse` | Principal |

### STOMP 에러 라우팅

| Exception | 사용 대상 | 라우팅 | Payload |
| :--- | :--- | :--- | :--- |
| `CustomException` | 도메인 검증 실패 시 사용자 본인 | `/user/queue/errors` | `ErrorResponse` |
| `MethodArgumentNotValidException` | 잘못된 payload 보낸 사용자 본인 | `/user/queue/errors` | `ErrorResponse` |
| `Exception` (미처리) | 모든 사용자 본인 | `/user/queue/errors` | `ErrorResponse` |

---

## 공통 에러 응답 (Global Exception Handler)

모두 `ErrorResponse { status, code, message }` shape.

| Exception | HTTP | Code |
| :--- | :--- | :--- |
| `MethodArgumentNotValidException` | 400 | `INVALID_REQUEST` |
| `IllegalArgumentException` | 400 | `INVALID_REQUEST` |
| `ConstraintViolationException` | 400 | `INVALID_REQUEST` |
| `HttpMessageNotReadableException` | 400 | `INVALID_REQUEST` |
| `MissingServletRequestParameterException` | 400 | `INVALID_REQUEST` |
| `MethodArgumentTypeMismatchException` | 400 | `INVALID_REQUEST` |
| `CustomException` | varies (`ErrorCode.getStatus()`) | varies |
| `DataIntegrityViolationException` (uq_jobs_project_active_ifc_edit) | 409 | `IFC_EDIT_JOB_CONFLICT` |
| `DataIntegrityViolationException` (other) | 409 | `CONCURRENT_MODIFICATION` |
| `ObjectOptimisticLockingFailureException` | 409 | `CONCURRENT_MODIFICATION` |
| `OptimisticLockingFailureException` | 409 | `CONCURRENT_MODIFICATION` |
| `NullPointerException` | 500 | `INTERNAL_SERVER_ERROR` |
| `Exception` (unhandled) | 500 | `INTERNAL_SERVER_ERROR` |
| `AsyncRequestNotUsableException` (SSE disconnect) | — | (no body) |

---

## 비고

- **사용 대상 표기**: "Project member" 는 해당 프로젝트의 owner 또는 CLIENT 멤버 모두를 포괄. owner 전용 액션은 `Auth: ✓ (owner)` 로 별도 표기.
- **페이지네이션**: 대부분 **1-base** (`projects`, `pins`, `comments`) 인데 **`chat-logs` 만 0-base** — FE 통합 시 주의.
- **비동기 잡 패턴**: floorplan / ifc-edit / render 는 잡 등록 API 가 `(jobId, jobStepId, …)` 만 반환. 진행 상태는 `GET /api/v1/jobs/{jobId}` 폴링, SSE (`/api/v1/notifications/stream`), 또는 STOMP push 로 fan-out.
- **실시간 채널 분리**: 동기 작업 결과는 `/user/queue/*` (사용자별 큐), 협업 draft 는 `/topic/*` 또는 PubSub broadcast.
- **Webhook (`⚠`)**: `/workspace/floor-plan/webhook` 만 인증 면제. 운영 환경에서는 별도 시그니처 검증 / IP 화이트리스트 정책 필요.
- **동시성 제약**: 한 프로젝트에서 active 상태의 IFC edit 잡은 1개로 강제 (`uq_jobs_project_active_ifc_edit`). 사용자가 연속 호출하면 두 번째는 409 `IFC_EDIT_JOB_CONFLICT`.
- **DTO 필드명**: 위 표의 필드명은 컨트롤러·DTO 시그니처 기준. 실제 JSON 직렬화 이름이 다르면 `@JsonProperty` 적용 여부 확인.
- **Query 표기**: `*` = required, `=N` = default 값.
