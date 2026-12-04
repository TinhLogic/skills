---
name: git-commit-conventions
description: >-
  Mandatory skill for Git branching/sync workflow and authoring Git commit messages following
  Conventional Commits / Commitizen with a mandatory Jira ticket scope and atomic commit discipline.
  Auto-triggers whenever the prompt involves: git commit, commit message, Commitizen,
  Conventional Commits, staging/committing changes, squash/rebase commit messages, Jira ticket scopes,
  create branch, new branch, git branch, git switch, git checkout, git fetch, git pull, git push.
  Tự động kích hoạt khi prompt tiếng Việt liên quan đến: commit code, viết commit message,
  tạo commit, git commit, chuẩn Commitizen, Conventional Commits, scope mã Jira,
  tách commit refactor/feat, sửa hoặc gộp commit message, tạo nhánh mới, tạo branch,
  chuyển nhánh, fetch code, pull code, push code.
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
3. Tạo nhánh mới từ nền vừa cập nhật:
   ```bash
   git switch -c <new-branch>
   ```

### 1.2. Khi có yêu cầu commit (và push) code

1. **Không `git pull` trước khi commit** khi working tree đang có thay đổi chưa lưu:
   - Nếu cần xem remote có commit mới không, chỉ dùng `git fetch` + `git log HEAD..origin/<branch> --oneline`.
   - Không chạy `git pull` hoặc `git pull --autostash` đè lên code chưa commit để tránh Git chặn hoặc sinh conflict chồng chéo khó khôi phục trên thay đổi chưa có snapshot.
2. **Kiểm tra & Commit trước** để chốt snapshot an toàn vào lịch sử Git:
   - Soát `git status` và `git diff` (không dính secret, code debug, file rác).
   - Stage và chạy `git commit` tuân thủ đúng chuẩn Commitizen + Jira scope ở Mục 2 & Mục 3.
3. **Đồng bộ trước khi `push`** (nếu nhánh có upstream trên remote):
   - Với commit local **chưa push** (nhánh cá nhân / feature branch): ưu tiên `git pull --rebase` để giữ lịch sử thẳng hàng, sau đó `git push`.
   - Nếu nhánh đang có nhiều người cùng làm và không muốn viết lại lịch sử, dùng `git pull --no-rebase` (merge commit) thay cho `--rebase`.
   - Nếu xảy ra conflict, dừng lại xử lý dứt điểm (hoặc `git rebase --abort` để quay về nguyên trạng commit vừa tạo), **tuyệt đối không force-push** trừ khi người dùng yêu cầu rõ.

---

## 2. Cấu Trúc Chuẩn (Commitizen + Jira Scope)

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

## 3. Quy Tắc Bắt Buộc Cho Commit Message

1. **Scope bắt buộc là mã Jira ticket (viết hoa)**:
   - Ví dụ hợp lệ: `feat(PH-1289): ...`, `fix(FI-12345): ...`.
   - Nếu **không có mã Jira ticket** trong ngữ cảnh hiện tại, AI **phải hỏi người dùng** trước khi commit — tuyệt đối không tự bịa scope, không dùng tên module/feature làm scope và không bỏ trống scope.
   - Nếu một commit liên quan nhiều ticket: dùng ticket chính làm scope, liệt kê các ticket phụ ở footer: `Refs: PH-1290, PH-1291`.

2. **Giới hạn độ dài Subject ≤ 50 ký tự**:
   - Tính cả phần tiền tố `<type>(<JIRA-TICKET>): `.
   - Viết thường chữ cái đầu phần mô tả (trừ tên riêng/thuật ngữ viết hoa), **không** đặt dấu chấm `.` ở cuối dòng subject.
   - **Vì sao 50 ký tự?** Đây là ngưỡng hiển thị trọn vẹn không bị cắt trên `git log --oneline`, `git shortlog` và danh sách commit của GitLab/GitHub (Commitizen cũng cảnh báo tại mốc này). Nếu vượt 50 ký tự, phần đuôi — thường là thông tin phân biệt commit — sẽ bị cắt mất.
   - Khi vượt 50 ký tự: **rút ngắn subject và đẩy chi tiết xuống body**, tuyệt đối không cắt bớt scope hay bỏ `type`.

3. **Định dạng Body & Footer**:
   - Cách dòng subject bằng **1 dòng trống**.
   - Body wrap ở **100 ký tự** mỗi dòng, giải thích **vì sao** thay đổi hoặc tóm tắt các điểm chính khi subject không đủ chỗ.
   - Footer dùng cho tham chiếu ticket phụ (`Refs: ...`) hoặc `BREAKING CHANGE: ...` nếu có.

4. **Atomic Commit — Tách riêng `refactor` và `feat`/`fix`**:
   - Commit refactor (`refactor(<JIRA>): ...`) phải tách riêng khỏi commit thêm tính năng (`feat(<JIRA>): ...`) hoặc sửa lỗi (`fix(<JIRA>): ...`).
   - Trộn hai việc vào một commit khiến reviewer khó kiểm tra hành vi và không thể `git revert` riêng phần thay đổi logic khi có sự cố.

5. **Kiểm tra an toàn trước khi commit**:
   - Không stage/commit secret, API key, token, PII khách hàng, code debug (`Console.WriteLine`, `console.log`), hay file rác (`.DS_Store`, `bin/`, `obj/`, `artifacts/`).

---

## 4. Ví Dụ Chính Diện & Phản Diện

### ✅ ĐÚNG

```text
feat(PH-1289): integrate MoMo AIO on EDC device

- Add MoMoAIOService with create payment flow
- Add appsettings MoMoAIO section
- Add controller endpoint POST /momo-aio/payments
```

```text
fix(FI-12345): handle null serialNumber

MoMo AIO trả serialNumber = null khi thiết bị chưa đăng ký, gây NullReferenceException lúc build request.
```

```text
refactor(PH-1289): split MoMoAIO DTOs
```

### ❌ SAI

```text
update momo code              ← thiếu type, thiếu scope, mô tả chung chung
feat: add momo aio            ← thiếu scope (mã Jira)
feat(momo): add aio payment   ← scope phải là mã Jira, không phải tên feature
FEAT(PH-1289): Add payment    ← type phải viết thường (lowercase)
fix(PH-1289): handle null serialNumber when device is unregistered in production.  ← quá 50 ký tự và có dấu chấm cuối
```

---

## 📋 Checklist Trước Khi Tạo Nhánh / Commit / Push

- [ ] **Tạo nhánh mới**: Đã `git fetch` + `git pull` cập nhật nhánh gốc mới nhất trước khi `git switch -c`
- [ ] **An toàn working tree**: Không chạy `git pull` đè lên thay đổi chưa commit (chỉ `commit` xong mới `pull --rebase` trước khi `push`)
- [ ] Có mã Jira ticket hợp lệ từ người dùng/ngữ cảnh (không tự bịa scope)
- [ ] Đúng cú pháp `<type>(<JIRA-TICKET>): <description>` với `type` viết thường thuộc danh sách hợp lệ
- [ ] Subject ≤ 50 ký tự (tính cả `type(scope): `), không chấm câu cuối; chi tiết dài đã đẩy xuống body
- [ ] Body (nếu có) cách subject 1 dòng trống và wrap ≤ 100 ký tự mỗi dòng
- [ ] Ticket phụ (nếu có) được liệt kê ở footer `Refs: ...`
- [ ] Commit mang tính atomic (tách riêng `refactor` khỏi `feat`/`fix`)
- [ ] Đã kiểm tra `git status` / `git diff`: không chứa secret, code debug hoặc file build/rác
