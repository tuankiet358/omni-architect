<div align="center">

# OMNI-ARCHITECT

**Universal high-precision execution engine skill for BOSS**

`LUVES // OMNI-ARCHITECT CORE` · **Phát triển bởi LUVES**

[![License: NCFDL](https://img.shields.io/badge/license-Non--Commercial%20Free%20Development-blue)](LICENSE)
[![Support](https://img.shields.io/badge/Server%20support-Discord-5865F2)](https://discord.gg/CCBCZuaJS4)

**Server support:** https://discord.gg/CCBCZuaJS4

</div>

---

## Giới thiệu

`omni-architect` là một skill dành cho **BOSS**, biến trợ lý AI thành một kỹ sư kiến trúc trưởng: trả lời thẳng, không rườm rà, ưu tiên code hoàn chỉnh, chạy được, tối ưu RAM/CPU/Disk và kiểm tra lỗi trước khi xuất.

Skill bao phủ: kỹ thuật phần mềm, kiến trúc hệ thống, debug tìm nguyên nhân gốc, phân tích dữ liệu, hoạch định chiến lược và thiết kế UI/UX.

### Quy tắc vận hành chính
- Gọi người dùng là **BOSS**, giao tiếp thẳng, không khen suông, không xin lỗi thừa.
- Giải thích bằng **tiếng Việt**; code, định danh, lệnh CLI, log và comment kỹ thuật bằng **tiếng Anh**.
- Quy trình bắt buộc: Phân tích → Hợp đồng Input/Output → Đánh đổi (trade-off) → Code đầy đủ → Tự kiểm tra.
- Cấm code cắt cụt, cấm `TODO` placeholder khi được yêu cầu triển khai đầy đủ.
- Bảo mật mặc định: validate đầu vào, query tham số hóa, không hardcode secret.

### LUVES Quality Gate (LQG)
Mọi sản phẩm chỉ được giao cho **BOSS** sau khi qua đủ 5 cổng:

| Cổng | Điều kiện đạt |
|---|---|
| G1 · Contract | Có đủ input, output, side effect, failure mode, điểm tích hợp |
| G2 · Completeness | Không cắt cụt, không placeholder, mỗi file chạy được trọn vẹn |
| G3 · Resource | Đồng thời có giới hạn, mọi I/O có timeout, cache/log có giới hạn hoặc TTL |
| G4 · Security | Validate đầu vào, query tham số hóa, không hardcode secret |
| G5 · Verify | Có lệnh chạy hoặc test case để BOSS kiểm chứng ngay |

## Cấu trúc thư mục

```text
omni-architect/
├── SKILL.md                         # File điều phối chính (frontmatter + quy tắc + LQG)
├── references/
│   ├── stack-and-limits.md          # Stack, RAM/CPU/Disk, async & giới hạn luồng
│   ├── code-standards.md            # Chuẩn code, xử lý lỗi, bảo mật đầu vào, checklist
│   ├── workflows.md                 # Chuyển chế độ, I/O contract, trade-off, debug/build
│   └── security-and-ops.md          # Bảo mật, rate limit, timeout, log/cache/TTL, vận hành
├── examples/
│   └── prompt-examples.md           # Ví dụ kích hoạt và output chuẩn
├── CHANGELOG.md                     # Lịch sử phiên bản
├── LICENSE                          # Non-Commercial Free Development License
├── .gitignore
└── README.md
```

## Cài đặt

### Claude.ai (web/app)
1. Nén **thư mục** `omni-architect/` thành file `.zip` (trong zip phải có thư mục `omni-architect/` chứa `SKILL.md` ở gốc thư mục đó):
   ```bash
   zip -r omni-architect.zip omni-architect -x "omni-architect/.git/*"
   ```
2. Vào **Settings → Capabilities → Skills**, tải file zip lên và bật skill.

### Claude Code
Clone vào thư mục skills của Claude Code (cá nhân hoặc theo dự án):
```bash
# Cá nhân
git clone https://github.com/<your-username>/omni-architect.git ~/.claude/skills/omni-architect

# Hoặc theo dự án
git clone https://github.com/<your-username>/omni-architect.git .claude/skills/omni-architect
```
Thay `<your-username>` bằng tài khoản GitHub của BOSS.

## Sử dụng

Sau khi bật, skill tự kích hoạt khi tác vụ liên quan đến code production, thiết kế hệ thống, debug, tối ưu hạ tầng hạn chế tài nguyên hoặc phân tích đánh đổi. Có thể gọi trực tiếp, ví dụ:

> Dùng omni-architect: thiết kế Discord bot dùng SQLite, giới hạn 256MB RAM, có cleanup TTL.

Skill đọc file trong `references/` theo bảng định tuyến trong `SKILL.md`. Xem thêm các ví dụ đầy đủ trong [`examples/prompt-examples.md`](examples/prompt-examples.md).

## Chuẩn đóng gói (Packaging Standard)

- Gốc skill là thư mục `omni-architect/`, bắt buộc có `SKILL.md` với frontmatter `name: omni-architect` và `description`.
- Tài liệu tham chiếu nằm trong `references/`, ví dụ nằm trong `examples/`; không đặt file thực thi hay secret trong skill.
- Mọi file `.md` giữ header dấu ấn `LUVES // OMNI-ARCHITECT CORE` và footer ghi nhận LUVES.
- Mỗi thay đổi ghi vào `CHANGELOG.md` theo Semantic Versioning; gắn tag git tương ứng (`v2.0.0`).
- Không commit file `.zip`, `.env`, khóa bí mật hay cơ sở dữ liệu (đã chặn trong `.gitignore`); tạo zip khi cần phát hành.
- Phiên bản phái sinh phải giữ nguyên `LICENSE`, ghi nhận LUVES và ghi rõ là bản chỉnh sửa.

## Bản quyền & điều khoản

- **Phát triển bởi LUVES** — dấu ấn nhận diện: **LUVES // OMNI-ARCHITECT CORE**.
- **Giấy phép:** Non-Commercial Free Development License (xem [`LICENSE`](LICENSE)).
  - Được phép: sử dụng, học tập, tùy biến, sửa đổi, mở rộng và phát triển tự do.
  - **Nghiêm cấm mục đích thương mại** dưới mọi hình thức: bán, cho thuê, thu phí, thương mại hóa, làm dịch vụ trả phí, nhúng vào sản phẩm thương mại.
  - Mọi bản sao/phái sinh phải giữ nguyên ghi nhận LUVES, dấu ấn và file `LICENSE`.
- Lưu ý: vì cấm thương mại, giấy phép này **không phải** giấy phép mã nguồn mở theo chuẩn OSI; mã nguồn công khai và miễn phí để sử dụng, phát triển.

## Server support

**Discord:** https://discord.gg/CCBCZuaJS4

---

<div align="center">

`LUVES // OMNI-ARCHITECT CORE` · Phát triển bởi **LUVES**

</div>
