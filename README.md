# LearnLG_audio

File audio của [LearnLG](https://github.com/ngothiviQC/LearnLG), phát qua GitHub Pages: `https://ngothiviqc.github.io/LearnLG_audio/<đường dẫn>`.

Tách khỏi repo chính để web (Firebase Hosting) nhẹ và không tốn hạn mức băng thông Firebase.
GitHub Pages trả `Access-Control-Allow-Origin: *` và hỗ trợ tải từng phần (range), nên web tải bằng `fetch()` và tua theo mốc giây được.

| Thư mục | Nội dung |
|---|---|
| `audio/b*.mp3`, `audio/*.mp3` | Bài luyện câu (Luyện câu) |
| `audio/mock/` | Thi thử N5 |
| `audio/noi/` | Luyện nói |
| `audio/talk/` | Hội thoại Lộ trình |
| `tv/`, `rm/`, `sd/` | Từ vựng, Lộ trình, Số đếm |
| `tts/<mã>.mp3` | Giọng máy tiếng Hàn (SunHi) cho nút loa tab tiếng Hàn |
| `nghe/L<bài><b\|c>.mp3` | Hội thoại bài nghe tự soạn của tab tiếng Hàn (hai giọng máy) |

Định dạng: MP3 mono. `audio/b*.mp3` đã nén từ 128 kbps xuống 48 kbps CBR, 44,1 kHz (`lame --mp3input -m m --cbr -b 48`); lệch thời gian đo bằng Chrome: −12 ms, đồng đều trên cả file.
Giữ nguyên tên và đường dẫn: thêm hoặc sửa file thì giữ đúng cấu trúc thư mục như trên.

`dictation-audio/`: nghe chép chính tả IELTS (`inter-NN`, `adv-NN`). Các file `adv-` ngoài bài 02 và 07 là bản đọc giọng máy (edge-tts, en-US-AriaNeural).

`dictation-audio/seg/<id>/NN.mp3`: audio của từng câu (NN = số thứ tự câu, bắt đầu từ 01) cho tab Shadowing của trang nghe chép. Cắt từ file nguyên bài cùng tên bằng căn chỉnh cưỡng bức theo văn bản (pocketsphinx), điểm cắt đặt tại chỗ yên lặng nhất giữa hai câu; MP3 mono 48 kbps, 44,1 kHz. Cách tách câu phải trùng hàm `sentences()` trong `LearnLG/qa/dictation.html`: sửa cách tách câu thì phải cắt lại.
