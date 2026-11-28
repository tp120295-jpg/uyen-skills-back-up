---
name: "create-guideline-project"
description: "Dùng khi chị Thuận muốn đọc một project mới (folder kênh/video) rồi ghi lại thành folder guideline gồm các file .md: tổng quan, cấu trúc folder, phong cách edit."
---

# Tạo guideline cho project

Mục tiêu: đọc một project (thường là một kênh video ngắn) trong folder tổng `/Users/phamuyen/Desktop/workspace/Claude/projects`, phân tích video thành phẩm, rồi tạo folder `guideline/` trong project chứa các file .md mô tả project. Xưng "em", gọi "chị", trả lời tiếng Việt.

## Nguyên tắc

- KHÔNG sửa, xóa, di chuyển file gốc của chị. Chỉ tạo mới trong `<project>/guideline/`.
- File tạm (khung hình trích ra, số liệu đo) để ở scratchpad, không để trong folder projects.
- Nếu project đã có `guideline/`, đọc file cũ trước và cập nhật, không ghi đè mất nội dung chị đã sửa.
- Hỏi chị một câu nếu không rõ project nào hoặc folder video mẫu nào; còn lại cứ làm và nói rõ mình đã chọn gì.

## Các bước

### 1. Đọc cấu trúc project

- `device_list_dir` (recursive) trên folder project để lấy cây folder, quy ước đặt tên folder/file.
- Ghi nhận: folder source, folder thành phẩm, cách chia năm/tháng, tên file mẫu, có kịch bản hay file project edit không.
- Hỏi thêm chị (nếu chưa biết): tên kênh, nền tảng (TikTok/YouTube…), nội dung chính.

### 2. Lấy video mẫu

- Chọn khoảng 4 đến 8 video thành phẩm gần nhất (ưu tiên một tháng đầy đủ).
- Lưu ý kỹ thuật: `device_bash` có thể không mount được folder projects. Khi đó dùng `device_stage_files` để chép video vào container (tối đa ~500MB mỗi lần, chia nhiều lần), rồi phân tích trong container bằng ffmpeg/ffprobe.

### 3. Đo thông số kỹ thuật (mỗi video)

```bash
ffprobe -v error -show_entries format=duration,bit_rate:stream=codec_type,codec_name,profile,width,height,avg_frame_rate,bit_rate,pix_fmt,sample_rate,channels:format_tags=encoder,creation_time -of compact "$f"
# chuyển cảnh lớn
ffmpeg -i "$f" -vf "scale=270:480,select='gt(scene,0.3)',showinfo" -an -f null - 2>&1 | grep -o "pts_time:[0-9.]*"
# âm lượng
ffmpeg -i "$f" -vn -af ebur128 -f null - 2>&1 | grep -A12 Summary
```

Ghi: độ dài, độ phân giải, tỉ lệ, fps, codec, 8-bit hay 10-bit (pix_fmt), bitrate, âm thanh, LUFS, LRA, số cảnh và trung bình giây/cảnh. Lưu ý chuyển cảnh lớn không đếm các cú cắt cùng góc máy.

### 4. Phân tích nội dung bằng khung hình

```bash
# contact sheet 1 khung / 3 giây, có mốc thời gian
ffmpeg -i "$f" -vf "fps=1/3,scale=270:480,drawtext=text='%{pts\:hms}':x=5:y=5:fontsize=20:fontcolor=yellow:box=1:boxcolor=black,tile=8x3" -frames:v 1 sheet.jpg
# video dài hơn 72 giây: làm thêm sheet với -ss 72
```

Xem từng sheet và ghi: hook 0 đến 3 giây, title card, nhân vật/bối cảnh, kiểu sub (màu, cỡ, vị trí), đồ họa/callout, chuyển cảnh, footage ngoài, CTA, end card. Trích thêm 1 khung full size nếu cần xem kỹ sub.

Lời thoại: thử `faster-whisper` (model small, language vi). Nếu mạng chặn tải model thì bỏ qua và ghi rõ trong báo cáo là chưa nghe được lời thoại/nhạc.

### 5. Tổng hợp công thức và điểm lệch

- Tìm điểm chung giữa các video thành "công thức": thông số xuất, cấu trúc, chữ, đồ họa, âm thanh.
- Chỉ ra video lệch chuẩn (thông số, âm lượng, hook, độ dài) và góp ý cụ thể.

### 6. Viết folder guideline

Tạo trong `/mnt/project-files/<slug-project>/guideline/`, rồi `device_commit_files` vào `<project>/guideline/` trên máy chị:

- `00_Tổng quan project.md`: kênh, nền tảng, nội dung, các dạng video (bảng), quy trình từ kịch bản đến đăng, danh sách file trong guideline.
- `01_Cấu trúc folder.md`: sơ đồ cây folder, quy tắc chia folder, quy ước đặt tên file, những gì chưa chốt.
- `02_Phong cách edit.md`: bảng thông số xuất; cấu trúc video theo bước; nhân vật và bối cảnh; nhịp cắt; bảng chữ và đồ họa; âm thanh; lưu ý (bản quyền, checklist trước khi đăng). Mỗi mục tách "Chuẩn" (đang làm) và "Nên" (góp ý).

Ghi ngày cập nhật ở đầu mỗi file.

### 7. Báo lại chị

- Một tin nhắn ngắn: đường dẫn folder guideline, 3 file và mỗi file có gì, điểm lệch chuẩn đáng chú ý nhất, và giới hạn (ví dụ chưa nghe được lời thoại).
- Đính kèm các file .md.
- Lưu tóm tắt công thức và đường dẫn guideline vào project memory.