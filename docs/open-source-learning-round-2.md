# Open-source learning: video, voice và media AI

Ngày rà soát: 2026-11-29

## Phạm vi và QC

Đã xem metadata, README, giấy phép và các phần kiến trúc/mã nguồn liên quan ở các repo bên dưới. Đây là tổng hợp kỹ thuật để định hướng app ai-editor; không phải benchmark đầy đủ. Chưa clone/cài/chạy toàn bộ upstream projects, nên không tuyên bố đã xác nhận chất lượng thực tế của chúng. Không sao chép mã nguồn upstream vào app.

QC của hướng tích hợp: giữ EditPlan có version làm định dạng timeline chuẩn; thao tác cắt/ghép/render phải lặp lại được và kiểm tra được; AI chỉ đề xuất nội dung/shot khi cần hiểu ngữ nghĩa. Mọi đề xuất cần có bằng chứng từ footage, thời điểm, lý do, và cho người dùng sửa trước khi render.

## Repo đã rà soát và bài học

| Repo | License repo | Bài học có thể áp dụng | Lưu ý |
|---|---|---|---|
| mltframework/shotcut | GPL-3.0 | Tư duy timeline/NLE, preview và thao tác trực tiếp | Không nhập code vào app đóng nếu chưa xử lý nghĩa vụ GPL |
| OpenCut-app/OpenCut | MIT | Tách editor, API và khả năng automation | Kiểm tra tình trạng repo/phiên bản trước khi chọn dependency |
| MakeMyClip/editor | MIT | Composition có kiểu dữ liệu, dùng chung giữa UI và agent; undo/history | Tích hợp từng ý tưởng, không cần kéo nguyên editor |
| WeftCut/WeftCut | MIT | Kiểm thử end-to-end tạo, trim, di chuyển clip và export | Mượn mô hình test, không coi là benchmark chất lượng dựng |
| znyupup/ai-video-editing-skill | MIT | Quy trình evidence → story → preview → render | Phụ thuộc vision/model; theo dõi chi phí và nguồn dữ liệu |
| cjpais/Handy | MIT | UX chép lời offline | Ứng dụng desktop; cần đánh giá riêng nếu muốn nhúng |
| tamphamdesigner92-tb/CrabbyCut | GPL-3.0 | Ghép transcript có timestamp với script/take | Không tái sử dụng code nếu chưa chấp nhận điều kiện GPL |
| jamiepine/voicebox | MIT | Thử nghiệm voice workflow local | Model/giọng nói có điều khoản riêng; cần consent và quyền sử dụng |
| debpalash/VoiceStudio | AGPL-3.0 | Tham khảo dubbing/TTS | Phải đánh giá nghĩa vụ AGPL trước khi tích hợp/phân phối |
| Comfy-Org/ComfyUI | GPL-3.0 | Graph workflow có thể version hóa, chạy như dịch vụ phụ trợ | Không nên là đường render mặc định; đánh giá GPL nếu phân phối kết hợp |
| upscayl/upscayl | AGPL-3.0 | Nâng chất lượng ảnh tĩnh/cover | Không phải giải pháp nâng video trực tiếp; lưu ý AGPL |
| renezander030/capcut-cli | MIT | Tham khảo tạo/chỉnh draft CapCut/JianYing local | Công cụ cộng đồng, không phải API chính thức; thử trên bản sao và fixture theo phiên bản |
| 0xsline/OpenChatCut | AGPL-3.0 | Tham khảo phiên chat/MCP điều khiển editor | Không tích hợp code nếu chưa chấp nhận nghĩa vụ AGPL |

## Quyết định kiến trúc cho ai-editor

1. Duy trì EditPlan JSON có version làm nguồn sự thật cho timeline. Mỗi clip có asset, in/out, vị trí, crop/layout, âm thanh, caption và nguồn gợi ý.
2. Tách planner khỏi renderer: planner chọn shot và kể chuyện; renderer thực thi kế hoạch xác định bằng FFmpeg/local media pipeline.
3. Mỗi gợi ý shot ghi timestamp, vai trò trong câu chuyện, tín hiệu hình/âm thanh và điểm tin cậy; bỏ shot không có vai trò thay vì kéo đủ mọi footage vào video.
4. Tạo preview nhẹ, QC tự động (khung hình, thời lượng, audio, caption, black frame, clip trùng) rồi mới render final.
5. Lưu decision log và phiên bản EditPlan để sửa, so sánh và dựng lại.
6. Giữ voice, nhạc, font, model và asset ở các adapter riêng; quyền của chúng không tự động được cấp bởi license repo.

## Tình trạng áp dụng và xác minh local

Trong working copy local, đã bổ sung validation EditPlan: giới hạn 500 clip, kiểm tra kích thước composition chẵn, layout 9:16/16:9 và chế độ blur/contain. Renderer hiện đọc layout đã chọn. Đã chạy kiểm tra cú pháp Ruby (ruby -c server.rb: Syntax OK) và fixture chấp nhận plan hợp lệ, từ chối composition không hợp lệ.

Whisper.cpp CLI có trên máy nhưng chưa có model weights, nên ASR chưa chạy và độ chính xác tiếng Việt chưa được QC. Các thay đổi local này chưa được đồng bộ vào repo ai-editor trên GitHub.

## Quyền sử dụng và giới hạn

License của mã nguồn không tự động bao gồm quyền dùng weights, giọng nói, nhạc, font, footage hay thương hiệu. Trước khi đưa tính năng vào sản phẩm phân phối, cần rà soát điều khoản của đúng phiên bản, dependency, model và dịch vụ. Đây là ghi chú kỹ thuật, không phải tư vấn pháp lý.

## Nguồn

- https://github.com/mltframework/shotcut
- https://github.com/OpenCut-app/OpenCut
- https://github.com/MakeMyClip/editor
- https://github.com/WeftCut/WeftCut
- https://github.com/znyupup/ai-video-editing-skill
- https://github.com/cjpais/Handy
- https://github.com/tamphamdesigner92-tb/CrabbyCut
- https://github.com/jamiepine/voicebox
- https://github.com/debpalash/VoiceStudio
- https://github.com/Comfy-Org/ComfyUI
- https://github.com/upscayl/upscayl
- https://github.com/renezander030/capcut-cli
- https://github.com/0xsline/OpenChatCut
