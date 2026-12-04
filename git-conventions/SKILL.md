---
name: git-conventions
description: >-
  Mandatory skill for Git branching/sync workflow and authoring Git commit messages following
  Conventional Commits / Commitizen with a mandatory Jira ticket scope and atomic commit discipline.
  Auto-triggers whenever the prompt involves: git commit, commit message, Commitizen,
  Conventional Commits, staging/committing changes, squash/rebase commit messages, Jira ticket scopes,
  create branch, new branch, branch naming, git branch, git switch, git checkout, git fetch, git pull, git push.
  Tự động kích hoạt khi prompt tiếng Việt liên quan đến: commit code, viết commit message,
  tạo commit, git commit, chuẩn Commitizen, Conventional Commits, scope mã Jira,
  tách commit refactor/feat, sửa hoặc gộp commit message, tạo nhánh mới, tạo branch,
  đặt tên branch, đặt tên nhánh, chuyển nhánh, fetch code, pull code, push code.
  Agent MUST read this SKILL.md before creating a new branch, running git commit, or drafting commit messages.
---

# Git Commit & Branch Workflow Conventions

Quy chuẩn bắt buộc cho AI Agent khi **tạo nhánh mới**, **đồng bộ code (`fetch` / `pull` / `push`)** và **viết commit message** qua `git commit`.
Mục tiêu là luôn tách nhánh từ nền mới nhất, bảo vệ thay đổi local khỏi mất mát/conflict khi đồng bộ, giữ lịch sử Git sạch trên `git log --oneline` và truy vết 1-1 tới Jira ticket.

---

## 1. Quy Trình Đồng Bộ Git (Tạo Nhánh Mới & Commit / Push)

> Nguyên tắc cốt lõi: **`git fetch` chạy lúc nào cũng an toàn** (chỉ tải dữ liệu về `origin/<branch>`, không sửa file local). Còn **`git pull` chỉ chạy trên working tree sạch** — tức là **trước khi bắt đầu code** hoặc **sau khi đã `commit`**.

### 1.1. Khi có yêu cầu tạo nhánh mới

1. Kiểm tra `git status` để chắc chắn working tree sạch (hoặc xác nhận rõ với người dùng nếu đang có file sửa dở cần giữ sang nhánh mới hay `git stash`).
2. Cập nhật nhánh gốc (base branch như `main`, `develop`...) lên bản mới nhất trước khi tách nhánh:
   ```bash
   git switch <base-branch>
   git fetch
   git pull
   ```
3. Tạo nhánh mới từ nền vừa cập nhật theo đúng quy chuẩn đặt tên ở Mục 2:
   ```bash
   git switch -c <type>/<JIRA-TICKET>-<mo-ta-kebab-case>
   ```

### 1.2. Khi có yêu cầu commit (và push) code

1. **Không `git pull` trước khi commit** khi working tree đang có thay đổi chưa lưu:
   - Nếu cần xem remote có commit mới không, chỉ dùng `git fetch` + `git log HEAD..origin/<branch> --oneline`.
   - Không chạy `git pull` hoặc `git pull --autostash` đè lên code chưa commit để tránh Git chặn hoặc sinh conflict chồng chéo khó khôi phục trên thay đổi chưa có snapshot.
2. **Kiểm tra & Commit trước** để chốt snapshot an toàn vào lịch sử Git:
   - Soát `git status` và `git diff` (không dính secret, code debug, file rác).
   - Stage và chạy `git commit` tuân thủ đúng chuẩn Commitizen + Jira scope ở Mục 3 & Mục 4.
3. **Đồng bộ trước khi `push`** (nếu nhánh có upstream trên remote):
   - Với commit local **chưa push** (nhánh cá nhân / feature branch): ưu tiên `git pull --rebase` để giữ lịch sử thẳng hàng, sau đó `git push`.
   - Nếu nhánh đang có nhiều người cùng làm và không muốn viết lại lịch sử, dùng `git pull --no-rebase` (merge commit) thay cho `--rebase`.
   - Nếu xảy ra conflict, dừng lại xử lý dứt điểm (hoặc `git rebase --abort` để quay về nguyên trạng commit vừa tạo), **tuyệt đối không force-push** trừ khi người dùng yêu cầu rõ.

---

## 2. Quy Chuẩn Đặt Tên Branch (Đọc Sau 6 Tháng Vẫn Hiểu)

Mục tiêu của tên branch là **nhìn thoáng qua trong danh sách PR/Git log sau 6 tháng vẫn biết ngay ngữ cảnh**: thuộc loại công việc gì, gắn với ticket nghiệp vụ nào, và xử lý vấn đề cụ thể gì mà không cần mở diff.

### Cấu trúc chuẩn

```text
<type>/<JIRA-TICKET>-<mo-ta-ngan-kebab-case>
```

- **Nhánh dài hạn (`main`, `develop`, `staging`)**: giữ nguyên tên gốc, không gắn prefix.
- **Nhánh phát hành / vá nóng đặc thù**: dùng `hotfix/<JIRA-TICKET>-<mo-ta>` (vá lỗi khẩn cấp tách từ production) hoặc `release/v<major>.<minor>.<patch>` (nếu dự án dùng release branch).

### 5 quy tắc bắt buộc khi đặt tên branch

1. **`<type>/` đồng bộ với Commitizen**:
   - Dùng `feat`, `fix`, `hotfix`, `refactor`, `docs`, `test`, `chore`, `perf` (chọn dạng ngắn `feat`/`fix` thay vì `feature`/`bugfix` để khớp 1-1 với commit `type` và tiết kiệm độ dài).
   - Dấu `/` giúp GitHub/GitLab/Git GUI tự động gom nhóm các nhánh theo thư mục.
2. **Mã Jira viết HOA (`<JIRA-TICKET>`)**:
   - Ví dụ: `feat/PH-1289-momo-aio-edc-payment`.
   - **Vì sao viết hoa phần Jira key dù phần còn lại viết thường?** Các tích hợp GitLab/GitHub ↔ Jira DVCS và Smart Commits đối chiếu issue key theo chuẩn viết hoa (`PROJ-123`); viết thường dễ làm mất liên kết tự động trên bảng Development của Jira.
   - Nếu **không có mã Jira ticket** trong ngữ cảnh: **hỏi người dùng trước khi tạo nhánh**. Chỉ bỏ `<JIRA-TICKET>` (dùng `<type>/<mo-ta>`) nếu người dùng xác nhận công việc nội bộ không có ticket (ví dụ `docs/update-onboarding-guide`).
3. **Mô tả ngắn tự giải thích (`<mo-ta-ngan-kebab-case>`)**:
   - Viết bằng **tiếng Anh không dấu, chữ thường (`a-z`, `0-9`), nối bằng dấu gạch ngang đơn (`-`)**.
   - Dùng **3–6 từ khóa cụ thể** theo mẫu `<hanh-dong>-<doi-tuong>[-<boi-canh>]` hoặc `<doi-tuong>-<van-de>` để trả lời rõ *"sửa/làm cái gì, ở đâu?"*.
   - **Cấm** đặt tên theo tên người (`feat/tinh-payment`), ngày tháng (`fix/2026-12-04`), hoặc từ mơ hồ (`fix/PH-1289-bug`, `feat/PH-1289-update-code`, `chore/PH-1289-misc`).
4. **An toàn ký tự & giới hạn độ dài (≤ 50–60 ký tự)**:
   - Không dùng khoảng trắng, dấu tiếng Việt, gạch dưới `_`, dấu `--` liên tiếp, dấu `-` ở đầu/cuối, hay ký tự Git cấm (`~`, `^`, `:`, `?`, `*`, `[`, `\`, `..`).
   - Giữ tổng độ dài tên branch **≤ 50–60 ký tự** để không bị cắt trên `git branch` / UI MR, và an toàn dưới ngưỡng **63 ký tự** (giới hạn DNS label RFC 1123 khi pipeline CI/CD dùng tên branch làm preview URL hoặc Docker/Helm tag).
5. **1 branch = 1 mục tiêu (Atomic Scope)**:
   - Không tái sử dụng branch cũ đã merge cho ticket mới; không nhồi nhiều ticket không liên quan vào cùng một branch.

### Ví dụ đặt tên branch

| ✅ Dễ hiểu sau 6 tháng | ❌ Khó hiểu / sai chuẩn | Lý do |
| :--- | :--- | :--- |
| `feat/PH-1289-momo-aio-edc-payment` | `feat/tinh-momo` | Đặt theo tên người, thiếu Jira, không rõ làm gì |
| `fix/FI-12345-null-serial-number` | `fix/FI-12345-fix-bug` | Lặp từ `fix`, "bug" quá mơ hồ |
| `hotfix/FI-12399-double-ipn-charge` | `hotfix/urgent-20261204` | Đặt theo ngày, thiếu ngữ cảnh lỗi & ticket |
| `refactor/PH-1305-split-momo-dtos` | `refactor/clean_code_v2` | Dùng `_`, chung chung, đánh số `v2` |
| `chore/PH-1310-upgrade-efcore-9` | `feat/ph-1310-update` | Jira key viết thường, sai `type`, mô tả mơ hồ |

---

## 3. Cấu Trúc Commit Chuẩn (Commitizen + Jira Scope)

Mọi commit phải tuân thủ [Conventional Commits](https://www.conventionalcommits.org/) theo format Commitizen, trong đó **scope bắt buộc là mã Jira ticket** (viết hoa, ví dụ `PH-1289`).

```text
<type>(<JIRA-TICKET>): <mô tả ngắn gọn>

[optional body]

[optional footer]
```

### Các `type` hợp lệ

| `type` | Dùng khi |
| :--- | :--- |
| `feat` | Thêm tính năng mới |
| `fix` | Sửa bug |
| `refactor` | Refactor code không thay đổi hành vi |
| `docs` | Chỉ sửa documentation |
| `style` | Sửa format, whitespace, không thay đổi logic |
| `test` | Thêm hoặc sửa test |
| `chore` | Công việc maintenance (dependency, CI config, build script...) |
| `perf` | Cải thiện performance |

---

## 4. Quy Tắc Bắt Buộc Cho Commit Message

1. **Scope bắt buộc là mã Jira ticket (viết hoa)**:
   - Ví dụ hợp lệ: `feat(PH-1289): ...`, `fix(FI-12345): ...`.
   - Nếu **không có mã Jira ticket** trong ngữ cảnh hiện tại, AI **phải hỏi người dùng** trước khi commit — tuyệt đối không tự bịa scope, không dùng tên module/feature làm scope và không bỏ trống scope.
   - Nếu một commit liên quan nhiều ticket: dùng ticket chính làm scope, liệt kê các ticket phụ ở footer: `Refs: PH-1290, PH-1291`.

2. **Giới hạn độ dài Subject ≤ 50 ký tự**:
   - Tính cả phần tiền tố `<type>(<JIRA-TICKET>): `.
   - Viết thường chữ cái đầu phần mô tả (trừ tên riêng/thuật ngữ viết hoa), **không** đặt dấu chấm `.` ở cuối dòng subject.
   - **Vì sao 50 ký tự?** Đây là ngưỡng hiển thị trọn vẹn không bị cắt trên `git log --oneline`, `git shortlog` và danh sách commit của GitLab/GitHub (Commitizen cũng cảnh báo tại mốc này). Nếu vượt 50 ký tự, phần đuôi — thường là thông tin phân biệt commit — sẽ bị cắt mất.
   - Khi vượt 50 ký tự: **rút ngắn subject và đẩy chi tiết xuống body**, tuyệt đối không cắt bớt scope hay bỏ `type`.

3. **Định dạng & Nội dung Body / Footer (Đọc Sau 6 Tháng Vẫn Hiểu)**:
   - Cách dòng subject bằng **1 dòng trống**, wrap mỗi dòng **≤ 100 ký tự** để đọc gọn trên `git log` / terminal.
   - **Bắt buộc có body** với mọi commit `feat`, `fix`, `refactor`, `perf` hoặc thay đổi logic/nhiều file (chỉ bỏ qua khi commit hiển nhiên 100% từ subject, như sửa typo comment).
   - Trình bày đủ 3 lớp thông tin **"Why → What → Impact"** (không cần mở diff hay Jira vẫn hiểu ngay commit đã làm gì):
     - **Why (Bối cảnh / Vấn đề gốc)**: Trước khi sửa thì hệ thống thiếu gì, lỗi ở điều kiện nào, hoặc ràng buộc nào dẫn đến thay đổi này.
     - **What (Những gì đã làm ở mức hành vi/luồng)**: Tóm tắt cụ thể từng thay đổi về logic, endpoint, config, test... bằng động từ rõ nghĩa. **Cấm** liệt kê sáo rỗng kiểu `- Update OrderService.cs` (vì `git show --stat` đã liệt kê tên file rồi).
     - **Impact / Notes (Tác động & đánh đổi nếu có)**: Ghi chú nếu cần migration DB, key config/env mới, đổi contract API, hoặc lưu ý rủi ro khi `git revert`.
   - Footer dùng cho tham chiếu ticket phụ (`Refs: ...`) hoặc `BREAKING CHANGE: ...` nếu có.

4. **Atomic Commit — Tách riêng `refactor` và `feat`/`fix`**:
   - Commit refactor (`refactor(<JIRA>): ...`) phải tách riêng khỏi commit thêm tính năng (`feat(<JIRA>): ...`) hoặc sửa lỗi (`fix(<JIRA>): ...`).
   - Trộn hai việc vào một commit khiến reviewer khó kiểm tra hành vi và không thể `git revert` riêng phần thay đổi logic khi có sự cố.

5. **Kiểm tra an toàn trước khi commit**:
   - Không stage/commit secret, API key, token, PII khách hàng, code debug (`Console.WriteLine`, `console.log`), hay file rác (`.DS_Store`, `bin/`, `obj/`, `artifacts/`).

---

## 5. Ví Dụ Chính Diện & Phản Diện (Commit Message)

### ✅ ĐÚNG

```text
feat(PH-1289): integrate MoMo AIO on EDC device

Cửa hàng cần thanh toán MoMo AIO trực tiếp trên máy EDC thay cho luồng QR tĩnh cũ.

- Add MoMoAIOService implementing create/query payment flow with HMAC-SHA256 signing
- Expose POST /momo-aio/payments endpoint and register MoMoAIO appsettings section
- Add unit tests covering signature verification and gateway timeout handling

Impact: Requires MoMoAIO:PartnerCode and SecretKey configured per environment before deploy.
```

```text
fix(FI-12345): handle null serialNumber

MoMo AIO trả serialNumber = null khi thiết bị chưa kích hoạt, gây NullReferenceException
lúc build payload gửi sang cổng thanh toán.

- Fallback serialNumber to empty string and validate device registration status before signing
- Add regression unit test for unregistered EDC device payload
```

```text
refactor(PH-1289): split MoMoAIO DTOs

Các DTO request/response trước đây nằm chung một file gây khó tái sử dụng giữa API và worker.

- Move CreatePaymentRequestDto, PaymentResponseDto into dedicated files matching class names
- Preserve existing JSON property names and serialization behavior without contract changes
```

### ❌ SAI

```text
update momo code              ← thiếu type, thiếu scope, mô tả chung chung
feat: add momo aio            ← thiếu scope (mã Jira)
feat(momo): add aio payment   ← scope phải là mã Jira, không phải tên feature
FEAT(PH-1289): Add payment    ← type phải viết thường (lowercase)
fix(PH-1289): handle null serialNumber when device is unregistered in production.  ← quá 50 ký tự và có dấu chấm cuối

feat(PH-1289): integrate MoMo AIO
- Update PaymentService.cs    ← body sáo rỗng, chỉ liệt kê tên file, 6 tháng sau đọc không hiểu đã làm gì và vì sao
- Fix some bugs
```

---

## 📋 Checklist Trước Khi Tạo Nhánh / Commit / Push

- [ ] **Tạo nhánh mới**: Đã `git fetch` + `git pull` cập nhật nhánh gốc mới nhất trước khi `git switch -c`
- [ ] **Tên nhánh chuẩn**: Đúng format `<type>/<JIRA-TICKET>-<mo-ta-kebab-case>`, Jira key viết HOA, mô tả 3–6 từ rõ ngữ cảnh (không tên người/ngày/từ mơ hồ), tổng độ dài ≤ 50–60 ký tự
- [ ] **An toàn working tree**: Không chạy `git pull` đè lên thay đổi chưa commit (chỉ `commit` xong mới `pull --rebase` trước khi `push`)
- [ ] Có mã Jira ticket hợp lệ từ người dùng/ngữ cảnh (không tự bịa scope)
- [ ] Đúng cú pháp `<type>(<JIRA-TICKET>): <description>` với `type` viết thường thuộc danh sách hợp lệ
- [ ] Subject ≤ 50 ký tự (tính cả `type(scope): `), không chấm câu cuối; chi tiết dài đã đẩy xuống body
- [ ] **Body tự giải thích (Why → What → Impact)**: Cách subject 1 dòng trống, wrap ≤ 100 ký tự/dòng; nêu rõ bối cảnh/lý do, các thay đổi hành vi cụ thể (không chép lại tên file vô hồn) và tác động cấu hình/migration (nếu có) để 6 tháng sau đọc lại vẫn hiểu ngay
- [ ] Ticket phụ (nếu có) được liệt kê ở footer `Refs: ...`
- [ ] Commit mang tính atomic (tách riêng `refactor` khỏi `feat`/`fix`)
- [ ] Đã kiểm tra `git status` / `git diff`: không chứa secret, code debug hoặc file build/rác
