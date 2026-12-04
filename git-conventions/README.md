# Git Conventions

> **Ngôn ngữ / Languages**: [Tiếng Việt](#ti%E1%BA%BFng-vi%E1%BB%87t) | [English](#english)

---

# Tiếng Việt

Bộ quy chuẩn viết Git commit message thống nhất theo **Conventional Commits / Commitizen**, sử dụng **scope bắt buộc là mã Jira ticket** và nguyên tắc **Atomic Commit**.

Tài liệu quy tắc đầy đủ và checklist nghiệm thu nằm tại [`SKILL.md`](./SKILL.md).

## 🎯 Nguyên Tắc Cốt Lõi
- **Đồng bộ & tạo nhánh an toàn**: `git fetch` + `git pull` cập nhật nhánh gốc trước khi tạo nhánh mới; khi đã sửa code thì **commit trước** để chốt snapshot rồi mới `git pull --rebase` → `git push`.
- **Tên branch tự giải thích**: `<type>/<JIRA-TICKET>-<mo-ta-ngan-kebab-case>` (≤ 50–60 ký tự, mô tả rõ làm gì, không đặt theo tên người hay ngày tháng) để 6 tháng sau đọc lại vẫn hiểu ngay ngữ cảnh.
- **Format chuẩn**: `<type>(<JIRA-TICKET>): <mô tả ngắn gọn>` (ví dụ: `feat(PH-1289): integrate MoMo AIO on EDC device`).
- **Scope bắt buộc**: Mã Jira viết hoa; nếu thiếu mã Jira, AI bắt buộc hỏi người dùng trước khi commit.
- **Subject ≤ 50 ký tự, Body tự giải thích**: Giữ dòng tiêu đề gọn để không bị cắt trên `git log --oneline`; body (wrap 100 ký tự) phải nêu rõ **Why → What → Impact** (không chép tên file sáo rỗng) để 6 tháng sau đọc lại vẫn hiểu commit đã làm gì.
- **Atomic Commit**: Tách riêng commit `refactor(<JIRA>)` khỏi `feat(<JIRA>)` / `fix(<JIRA>)`.

## 🛠 Cài Đặt

```bash
ln -s ~/Documents/Github/skills/git-conventions ~/.gemini/config/skills/git-conventions
```

---

# English

Mandatory Git commit message standards following **Conventional Commits / Commitizen** with a **required Jira ticket scope** and **Atomic Commit** discipline.

The full specification and pre-commit checklist live in [`SKILL.md`](./SKILL.md).

## 🎯 Core Principles
- **Safe sync & branching**: Run `git fetch` + `git pull` on the base branch before creating a new branch; when you have local changes, **commit first** to lock in a safe snapshot before running `git pull --rebase` → `git push`.
- **Self-explanatory branch naming**: `<type>/<JIRA-TICKET>-<short-kebab-description>` (≤ 50–60 chars, clear domain context, no author names or dates) so anyone understands what the branch did 6 months later.
- **Standard format**: `<type>(<JIRA-TICKET>): <short description>` (e.g., `feat(PH-1289): integrate MoMo AIO on EDC device`).
- **Mandatory Jira scope**: Uppercase Jira ticket ID; if missing, the agent must ask the user before committing.
- **Subject ≤ 50 chars, self-explanatory Body**: Keep the header concise for `git log --oneline` and GitLab/GitHub UIs; the body (wrapped at 100 chars) must explain **Why → What → Impact** (not just file names) so anyone understands what the commit did 6 months later.
- **Atomic Commits**: Keep `refactor(<JIRA>)` commits separate from `feat(<JIRA>)` / `fix(<JIRA>)` commits.

## 🛠 Setup

```bash
ln -s ~/Documents/Github/skills/git-conventions ~/.gemini/config/skills/git-conventions
```
