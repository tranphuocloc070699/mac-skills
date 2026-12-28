# Mac Skills

[English](./README.md)

Bộ skill nhỏ giúp AI dọn máy Mac cho anh em. Nó cho xem trước sẽ xóa cái gì, rồi hỏi mới xóa.
Phần dọn dẹp là do [Mole](https://github.com/tw93/Mole) làm, một công cụ mã nguồn mở của tw93.

## Cài đặt

Dán câu này vào Claude Code, Codex hoặc Cursor:

```text
Clone https://github.com/tranphuocloc070699/mac-skills rồi làm theo phần "For AI agents" trong README.
```

Hoặc tự chạy lệnh:

```bash
npx skills add tranphuocloc070699/mac-skills -g
```

Sau đó hỏi AI: "Cái gì đang chiếm dung lượng máy?" hoặc "Dọn máy Mac giúp tôi".

## Các skill

| Thư mục | Skill | Làm gì |
|---|---|---|
| `setup` | `setup-mole` | Cài Mole và kiểm tra |
| `inspect` | `disk-usage` | Xem cái gì chiếm dung lượng, không xóa gì |
| `cleanup` | `clean-mac` | Xem trước, hỏi, rồi mới dọn |
| `cleanup` | `uninstall-app` | Gỡ app và các file liên quan |
| `cleanup` | `keep-folder` | Giữ lại một thư mục, không cho xóa |

## Lưu ý

- Chỉ dùng cho macOS.
- `mo clean` xóa vĩnh viễn và dọn luôn Thùng rác, nên lúc nào cũng xem trước.
