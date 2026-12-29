# Catte – dữ liệu chế độ vẽ nhạc

Nhánh này tách khỏi `main` để lượt tải bảng dữ liệu của game không phải kéo theo âm thanh.

| Đường dẫn | Nội dung |
| --- | --- |
| `sound_library.json`, `sound_effects/`, `icon_cat_project/` | Tiếng động vật và icon |
| `soundfonts/GeneralUser-GS.sf2`, `segmented_manifest.json` | Bộ 274 nhạc cụ và danh mục |
| `instrument_color_map.json`, `instrument_icons/` | Màu, nhóm và icon nhạc cụ |
| `backgrounds.json`, `background/` | Ảnh nền |
| `app_sounds/` | Hiệu ứng bấm, bánh xe |

App tải đúng một commit rồi giữ lại để chạy offline. Sửa dữ liệu xong thì đặt mã commit mới vào key
Remote Config `catte_draw_music`; chưa có key đó thì app dùng commit ghi sẵn trong code.
