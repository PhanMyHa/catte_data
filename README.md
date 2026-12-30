# Catte data

Các bảng dữ liệu của game Catte, mỗi bảng một file trong `tables/`.

- Định dạng: TSV (cột cách nhau bằng tab), UTF-8, xuống dòng CRLF.
- Dòng tên cột nằm ngay trên dòng `[Table]`; dữ liệu bắt đầu sau dòng đó.
- Khi sửa bằng Excel, giữ nguyên thứ tự cột và lưu lại dạng TSV UTF-8.

## Màn vẽ nhạc (`draw_music/`)

Các file JSON ghi đường dẫn tương đối; app ghép với
`https://raw.githubusercontent.com/PhanMyHa/catte_data/main/draw_music/` rồi tải từng file.

| Đường dẫn | Nội dung |
| --- | --- |
| `sound_library.json`, `sound_effects/`, `icon_cat_project/` | Tiếng động vật và icon |
| `soundfonts/GeneralUser-GS.sf2`, `segmented_manifest.json` | Bộ 274 nhạc cụ và danh mục |
| `instrument_color_map.json`, `instrument_icons/` | Màu, nhóm và icon nhạc cụ |
| `backgrounds.json`, `background/` | Ảnh nền |
| `app_sounds/` | Hiệu ứng bấm, bánh xe (tên file ghi trong code) |

- Thêm nội dung: thêm file, thêm mục vào JSON, rồi push lên `main`.
- Thay nội dung một file: đặt **tên file mới** và sửa đường dẫn trong JSON. App không tải lại file trùng tên.
- JSON được làm mới mỗi lần mở màn vẽ, có hiệu lực từ lần mở sau.
- `.gitattributes` loại thư mục này khỏi file zip bảng dữ liệu; đừng xoá dòng `export-ignore`.
