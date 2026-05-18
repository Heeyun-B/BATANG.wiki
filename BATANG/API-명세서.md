`BE/src/main/java/com/a204/batang/**/controller/*.java` 기준 REST + STOMP 엔드포인트 정리.

- **공통 prefix**: 모든 REST 경로는 `/api/v1` 시작.
- **인증**: `/api/v1/auth/*`, `/api/v1/test/*`, `/api/v1/projects/{id}/workspace/floor-plan/webhook` 를 제외한 모든 엔드포인트는 Spring Security 보호. JWT access token 필요. `@AuthenticationPrincipal UUID` (REST) 또는 `Principal` (STOMP).
- **에러 응답**: 전역 `GlobalExceptionHandler` 에서 모두 `ErrorResponse { status, code, message }` 로 응답.
- **공통 상태 코드**: 200 / 201 / 400 / 401 / 403 / 404 / 409 / 500 / 502. 표의 `Status` 열은 200/201 외에 가능한 코드만 명시.
- **Auth 열 표기**: ✓ = 토큰 필요, ✕ = 공개, ⚠ = webhook (별도 정책 필요).

---

## 1. Auth (`/api/v1/auth`)

| Method | Path | Purpose | Request | Response | Status | Auth |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| POST | `/email/send-code` | 인증 코드 발송 | Body `SendEmailCodeRequest { email }` | `SendEmailCodeResponse { message, expiresAt }` | 200 / 400 | ✕ |
| POST | `/email/verify-code` | 코드 검증 → 1회용 verifiedToken | Body `VerifyEmailCodeRequest { email, code }` | `VerifyEmailCodeResponse { verifiedToken }` | 200 / 400 | ✕ |
| POST | `/signup` | 회원 가입 (verifiedToken 필수) | Body `SignupRequest { email, password, name, userType, verifiedToken }` | `SignupResponse { userId, email, name, userType }` | 201 / 400 / 409 | ✕ |
| POST | `/login` | 로그인 → access/refresh 발급 | Body `LoginRequest { email, password }` | `LoginResponse { accessToken, refreshToken, user{...} }` | 200 / 401 | ✕ |
| POST | `/refresh` | refresh 회전 + access 재발급 | Body `RefreshTokenRequest { refreshToken }` | `RefreshTokenResponse { accessToken, refreshToken }` | 200 / 401 | ✕ |
| POST | `/logout` | 현재 토큰 폐기 | — | — | 200 | ✓ |
| GET | `/me` | 내 정보 조회 | — | `MemberInfoResponse { userId, email, name, userType }` | 200 | ✓ |
| DELETE | `/me` | 회원 탈퇴 (비번 재확인) | Body `WithdrawRequest { password }` | — | 200 / 401 | ✓ |

---

## 2. Test Seed (`/api/v1/test/users`) — 개발용

| Method | Path | Purpose | Request | Response | Status | Auth |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| POST | `/seed` | 테스트 계정 6명 일괄 생성 | — | `SeedTestUsersResponse { createdUsers[] }` | 200 | ✕ |

---

## 3. Project (`/api/v1/projects`)

| Method | Path | Purpose | Request | Response | Status | Auth |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| POST | `` | 프로젝트 생성 (호출자 = owner) | Body `CreateProjectRequest { projectName, description }` | `CreateProjectResponse { projectId, projectName, ownerId, createdAt }` | 201 / 400 | ✓ |
| PATCH | `/{projectId}` | 이름/설명 수정 (owner만) | Body `UpdateProjectRequest { projectName, description }` | `UpdateProjectResponse { projectId, projectName, updatedAt }` | 200 / 403 / 404 | ✓ |
| GET | `` | 접근 가능 프로젝트 목록 (1-base) | Query `page=1` | `ProjectListResponse { projects[], page, totalPages }` | 200 | ✓ |
| GET | `/{projectId}` | 워크스페이스 진입 상세 | — | `ProjectDetailResponse { projectId, projectName, phase, siteInfo, bubbleSnapshot/ifcUrl, participants[] }` | 200 / 403 / 404 | ✓ |
| GET | `/search` | 내 프로젝트 이름 검색 (1-base) | Query `keyword*`, `page=1` | `ProjectListResponse` | 200 / 400 | ✓ |
| DELETE | `` | 다수 프로젝트 soft delete | Body `DeleteProjectsRequest { projectIds[] }` | `DeleteProjectsResponse { deletedCount }` | 200 / 403 | ✓ |
| POST | `/{projectId}/site` | 지번/주소/폴리곤 등록 | Body `RegisterProjectSiteRequest { address, cadastralData }` | `ProjectSiteResponse { siteId, address, createdAt }` | 200 / 400 / 403 / 404 | ✓ |
| POST | `/{projectId}/invitations` | 사용자를 CLIENT 로 초대 | Body `ProjectInvitationRequest { inviteeEmail }` | `ProjectInvitationResponse { invitationId, inviteeEmail, status }` | 201 / 403 / 404 / 409 | ✓ (owner) |
| DELETE | `/{projectId}/members/{userId}` | CLIENT 멤버 제거 | — | `ProjectMemberRemovalResponse { removedUserId }` | 200 / 403 / 404 | ✓ (owner) |

---

## 4. User Search (`/api/v1/users`)

| Method | Path | Purpose | Request | Response | Status | Auth |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| GET | `/search` | 초대용 사용자 email 검색 | Query `email*` | `List<UserSearchResponse> [{ userId, email, name, userType }]` | 200 / 400 | ✓ |

---

## 5. Workspace (`/api/v1/projects/{projectId}/workspace`)

| Method | Path | Purpose | Request | Response | Status | Auth |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| GET | `/history` | Redis 최신 스냅샷 일괄 조회 | — | `WorkspaceHistorySnapshotResponse { phase, siteInfo, bubbleSnapshot, floorPlanSnapshot }` | 200 / 403 / 404 | ✓ |
| POST | `/bubble/save` | 버블 다이어그램 RDB 영속 | Body `SaveBubbleSnapshotRequest { bubbleData }` | `SaveBubbleSnapshotResponse { snapshotId, savedAt }` | 200 / 400 / 403 / 404 | ✓ |
| POST | `/floor-plan/webhook` | AI worker 완료 콜백 → PubSub 발행 | Body `PublishFloorPlanUpdatedRequest { jobId, status, imageUrl }` | — | 200 | ⚠ |
| POST | `/floor-plan/save` | 2D/3D 편집 결과 IFC 영속 | Body `SaveFloorPlanSnapshotRequest { ifcData, metadata }` | `SaveFloorPlanSnapshotResponse { snapshotId, savedAt }` | 200 / 400 / 403 / 404 | ✓ |

---

## 6. IFC Export (`/api/v1/projects/{projectId}/ifc`)

| Method | Path | Purpose | Request | Response | Status | Auth |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| GET | `/export` | IFC presigned URL 발급 | — | `ExportFloorPlanIfcResponse { downloadUrl, expiresAt }` | 200 / 403 / 404 / 502 | ✓ |

---

## 7. Floor Plan (`/api/v1/projects`)

| Method | Path | Purpose | Request | Response | Status | Auth |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| POST | `/{projectId}/floor-plans/generate` | 비동기 평면도 생성 잡 등록 | Body `CreateFloorPlanGenerateRequest { layoutImport? }` | `CreateFloorPlanGenerateResponse { jobId, jobStepId, targetRevisionId, expectedOutputArtifactId }` | 200 / 400 / 403 / 404 / 409 / 502 | ✓ |

---

## 8. IFC Edit (`/api/v1/projects`)

| Method | Path | Purpose | Request | Response | Status | Auth |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| POST | `/{projectId}/chat-commands` | 자연어 채팅 편집 (sceneType 으로 2D/3D 분기) | Body `ChatCommandRequest { content, sceneType }` | `IfcEditJobResponse { jobId, jobStepId, targetRevisionId }` | 200 / 400 / 403 / 404 / 409 / 502 | ✓ |
| POST | `/{projectId}/ifc-edit/direct` | LLM 우회 raw payload | Body `DirectIfcEditRequest { payload }` | `IfcEditJobResponse` | 200 / 400 / 403 / 404 / 409 / 502 | ✓ |
| POST | `/{projectId}/ifc-edit/2d-llm` | 2D LLM 편집 (LLM → Edit Apply 2 step) | Body `LlmIfcEditRequest { instruction }` | `IfcEditJobResponse` | 200 / 400 / 403 / 404 / 409 / 502 | ✓ |
| POST | `/{projectId}/ifc-edit/3d-llm` | 3D LLM 편집 (LLM → Edit Apply 2 step) | Body `LlmIfcEditRequest { instruction }` | `IfcEditJobResponse` | 200 / 400 / 403 / 404 / 409 / 502 | ✓ |

---

## 9. Render (`/api/v1/projects`)

| Method | Path | Purpose | Request | Response | Status | Auth |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| GET | `/{projectId}/renders` | 렌더 결과 리스트 (최신순, UTC ISO-8601) | — | `List<ProjectRenderResponse> [{ jobId, imageUrl, status, createdAt, completedAt }]` | 200 / 400 / 403 / 404 | ✓ |
| GET | `/{projectId}/renders/{renderId}` | 단일 렌더 (imageUrl = presigned) | — | `ProjectRenderResponse` | 200 / 400 / 403 / 404 / 502 | ✓ |
| POST | `/{projectId}/renders` | SD 렌더 잡 생성 (soft_lock + H-3) | Body `CreateRenderRequest { cameraPosition, lighting, style }` | `CreateRenderResponse { jobId, jobStepId, status }` | 200 / 400 / 403 / 404 / 409 / 502 | ✓ |

---

## 10. Job (`/api/v1/jobs`)

| Method | Path | Purpose | Request | Response | Status | Auth |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| GET | `/{jobId}` | 단일 잡 상태 조회 (도메인 무관 통합) | — | `GetJobStatusResponse { jobId, status, type, resultIdentifiers }` | 200 / 400 / 403 / 404 | ✓ |

---

## 11. Pin (`/api/v1/projects/{projectId}/pins`)

| Method | Path | Purpose | Request | Response | Status | Auth |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| GET | `` | 핀 목록 페이지 (1-base) | Query `page=1`, `size=20` | `GetProjectPinsResponse { pins[], page, totalPages }` | 200 / 403 / 404 | ✓ |
| POST | `/read` | 프로젝트 핀 전체 읽음 처리 | — | — | 200 | ✓ |
| POST | `` | 핀 생성 | Body `CreatePinRequest { cameraPosition, worldPosition, targetElementId, content }` | `CreatePinResponse { pinId, status, createdAt }` | 201 / 400 / 403 / 404 | ✓ |
| PATCH | `/{pinId}/position` | 카메라/월드 좌표 갱신 | Body `UpdatePinPositionRequest { cameraPosition, worldPosition }` | `UpdatePinPositionResponse { pinId, cameraPosition, worldPosition, updatedAt }` | 200 / 400 / 403 / 404 / 409 | ✓ |
| PATCH | `/{pinId}/resolve` | 핀 RESOLVED 전환 | — | `ResolvePinResponse { pinId, status, resolvedAt }` | 200 / 403 / 404 / 409 | ✓ |
| DELETE | `/{pinId}` | 핀 + 하위 댓글 soft delete | — | — | 200 / 403 / 404 | ✓ |

---

## 12. Pin Comment (`/api/v1/projects/{projectId}/pins/{pinId}/comments`)

| Method | Path | Purpose | Request | Response | Status | Auth |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| GET | `` | 댓글 목록 페이지 (1-base) | Query `page=1`, `size=20` | `GetPinCommentsResponse { comments[], page, totalPages }` | 200 / 403 / 404 | ✓ |
| POST | `` | 댓글 작성 (부모 핀 비정규화 갱신) | Body `CreatePinCommentRequest { content }` | `CreatePinCommentResponse { commentId, content, createdAt }` | 201 / 400 / 403 / 404 | ✓ |
| PATCH | `/{commentId}` | 댓글 본문 수정 | Body `UpdatePinCommentRequest { content }` | `UpdatePinCommentResponse { commentId, content, updatedAt }` | 200 / 400 / 403 / 404 | ✓ |
| PATCH | `/{commentId}/resolve` | 댓글 RESOLVED (핀과 독립) | — | `ResolvePinCommentResponse { commentId, status, resolvedAt }` | 200 / 403 / 404 | ✓ |
| DELETE | `/{commentId}` | 댓글 soft delete | — | — | 200 / 403 / 404 | ✓ |
| POST | `/read` | 핀 댓글 전체 읽음 처리 | — | — | 200 | ✓ |

---

## 13. Chat Log (`/api/v1/projects`)

| Method | Path | Purpose | Request | Response | Status | Auth |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| GET | `/{projectId}/chat-logs` | 채팅(virtual job) 로그 페이지 **(0-base ⚠)** | Query `page=0`, `size=50` (1–100) | `GetProjectChatLogsResponse { chatLogs[], currentPage, totalPages }` | 200 / 403 / 404 | ✓ |

---

## 14. Notification (`/api/v1/notifications`)

| Method | Path | Purpose | Request | Response | Status | Auth |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| GET | `/invitations` | 초대 알림 목록 (`isRead` 필터) | Query `isRead?` | `ProjectInvitationNotificationListResponse { notifications[], unreadCount }` | 200 | ✓ |
| PATCH | `/invitations/{notificationId}/read` | 알림 1건 읽음 처리 | — | `ProjectInvitationNotificationReadResponse { notificationId, isRead }` | 200 / 403 / 404 | ✓ |
| GET | `/stream` | SSE 알림 스트림 (keep-alive / no-cache) | — | `SseEmitter (text/event-stream)` | 200 | ✓ |

---

## 15. WebSocket (STOMP) — `WorkspaceStompController`

협업 실시간 채널. 클라이언트는 `/app/...` 로 publish, 서버가 `/topic/...` 또는 `/user/queue/...` 로 push.

| Destination | Purpose | Payload | Response 라우팅 | Auth |
| :--- | :--- | :--- | :--- | :--- |
| `/app/project/{projectId}/chat/command` | 채팅 기반 IFC 편집 요청 | `ChatCommandRequest` | `/user/queue/chat/accepted` ← `IfcEditJobResponse` | Principal |
| `/app/project/{projectId}/bubble/update` | 버블 draft 업데이트 relay | `BubbleUpdateRequest` | PubSub broadcast | Principal |
| `/app/project/{projectId}/bubble/undo` | 버블 undo | `BubbleUndoRequest` | PubSub broadcast | Principal |
| `/app/project/{projectId}/bubble/redo` | 버블 redo | `BubbleRedoRequest` | PubSub broadcast | Principal |
| `/app/project/{projectId}/floor-plan/update` | 2D/3D draft 업데이트 relay | `FloorPlanRealtimeUpdateRequest` | PubSub broadcast | Principal |
| `/app/project/{projectId}/floor-plan/undo` | 2D/3D undo | `FloorPlanUndoRequest` | PubSub broadcast | Principal |
| `/app/project/{projectId}/floor-plan/redo` | 2D/3D redo | `FloorPlanRedoRequest` | PubSub broadcast | Principal |
| `/app/project/{projectId}/command` | 워크스페이스 명령 envelope 접수 | `WorkspaceCommandEnvelope` | `/user/queue/command/accepted` ← `WorkspaceCommandAckResponse` | Principal |

### STOMP 에러 라우팅

| Exception | 라우팅 | Payload |
| :--- | :--- | :--- |
| `CustomException` | `/user/queue/errors` | `ErrorResponse` |
| `MethodArgumentNotValidException` | `/user/queue/errors` | `ErrorResponse` |
| `Exception` (미처리) | `/user/queue/errors` | `ErrorResponse` |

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

- **페이지네이션**: 대부분 **1-base** (`projects`, `pins`, `comments`) 인데 **`chat-logs` 만 0-base** — FE 통합 시 주의.
- **비동기 잡 패턴**: floorplan / ifc-edit / render 는 잡 등록 API 가 `(jobId, jobStepId, …)` 만 반환. 진행 상태는 `GET /api/v1/jobs/{jobId}` 폴링, SSE (`/api/v1/notifications/stream`), 또는 STOMP push 로 fan-out.
- **실시간 채널 분리**: 동기 작업 결과는 `/user/queue/*` 사용자별 큐, 협업 draft 는 `/topic/*` broadcast.
- **Webhook (`⚠`)**: `/workspace/floor-plan/webhook` 만 인증 면제. 운영 환경에서는 별도 시그니처 검증 정책 필요.
- **DTO 필드명**: 위 표의 필드명은 컨트롤러·DTO 시그니처 기준. 실제 JSON 직렬화 이름이 다르면 `@JsonProperty` 적용 여부 확인.
- **Query 표기**: `*` = required, `=N` = default 값.