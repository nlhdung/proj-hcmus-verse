# Xóm Ú · HCMUS Verse

Khuôn viên Trường Đại học Khoa học Tự nhiên, ĐHQG-HCM (cơ sở Linh Trung) dựng thành thế giới 3D để học lập trình. Sinh viên có thể:
- đi dạo quanh trường, gặp và trò chuyện với các bạn đang chơi cùng lúc;
- vào phòng học, bật màn chiếu xem video bài giảng;
- học C++ theo khoá học 11 chương: mỗi người một đề riêng ở các bảng bài, code được chấm tự động;
- nhặt vật phẩm năng lượng quanh trường, trả lời câu hỏi ôn tập theo chương và theo ngành của khoa;
- làm nhiệm vụ hằng ngày, hằng tuần, nhận điểm, kinh nghiệm, thành tựu;
- đọc đề thi cũ của các khoa và hỏi trợ lý giải đề ngay trong game;
- làm bài kiểm tra C/C++ ở **[Phòng thi](https://ú.llms.vn/phongthi)** bằng tài khoản game, khi giáo viên mở bài thi cho lớp;
- xem pháo hoa trên khắp khuôn viên, 5 phút một màn.

Chơi ngay trên trình duyệt, hoặc cài ứng dụng Android: **Xóm Ú** (nhẹ) hay **Xóm Ú 3D** (đồ hoạ Unreal Engine 5, thử nghiệm). Repo này chỉ chứa **bản phát hành** để dùng: link chơi, link tải và ghi chú cập nhật. Không có mã nguồn.

## Chơi trên web

**https://ú.llms.vn**

Trình duyệt không mở được tên miền có dấu thì dùng https://xn--rda.llms.vn.

- **Máy tính:** Chrome, Edge hoặc Firefox bản mới, card đồ hoạ hỗ trợ WebGL 2.
- **Điện thoại, máy tính bảng:**
  - Safari (iPhone, iPad) hoặc Chrome (Android).
  - Có điều khiển cảm ứng; nên xoay ngang máy.
  - Điện thoại Android cài được ứng dụng (mục dưới).
- **Lần đầu mở:**
  - tải khoảng 270 MB (qua mạng được nén còn khoảng 170 MB);
  - trình duyệt cần thêm khoảng một phút để chuẩn bị đồ hoạ.
- **Lần sau:** vào nhanh, vì trình duyệt giữ lại phần đã tải.
- **Các nhóm sinh viên có sẵn trong khuôn viên** được tải dần sau khi bạn vào game (khoảng 25 MB, nhóm gần trước). Điện thoại tải 6 nhóm gần nhất.
- So với bản Windows, bản web không có xe chạy trên đường và còn thiếu vài mẫu đồ vật.

## Ứng dụng Android

Có hai ứng dụng, cài riêng hay cài cả hai đều được:
- **Xóm Ú** (`XomU.apk`, khoảng 259 MB): nhẹ, chạy trên hầu hết điện thoại.
- **Xóm Ú 3D** (`XomU3D.apk`, khoảng 2 GB): khuôn viên dựng lại bằng Unreal Engine 5, đẹp hơn nhiều nhưng cần máy mạnh hơn; đang thử nghiệm.

### Xóm Ú

**[Tải XomU.apk](https://github.com/nlhdung/proj-hcmus-verse/releases/latest/download/XomU.apk)** (khoảng 259 MB). Các bản cũ hơn có ở [Releases](https://github.com/nlhdung/proj-hcmus-verse/releases).

- **Máy cần:**
  - Android 7.0 trở lên, chip 64-bit (arm64), tức hầu hết điện thoại từ khoảng năm 2017;
  - còn trống khoảng 600 MB.
- **Cài đặt:**
  1. Mở link tải bằng Chrome trên điện thoại.
  2. Mở tệp `XomU.apk` vừa tải.
  3. Android hỏi về cài ứng dụng từ nguồn này thì bật **Cho phép** cho Chrome (hay trình quản lý tệp), rồi bấm **Cài đặt**.
  4. Ứng dụng có tên **Xóm Ú**.
- **Bản mới:** tải APK mới rồi cài đè lên bản cũ. Tài khoản và tiến độ nằm trên máy chủ nên không mất.
- **Cách chạy:**
  - Toàn bộ khuôn viên nằm sẵn trong ứng dụng, mở lên là vào, không phải tải thêm.
  - Cần mạng để đăng nhập, chơi cùng bạn bè và chấm bài.
  - Dùng chung tài khoản và tiến độ với bản web và bản Windows.
- **Hình và điều khiển:**
  - Đồ hoạ nhẹ như bản web trên điện thoại.
  - Có điều khiển cảm ứng; màn hình tự xoay ngang.
  - Video bài giảng: màn chiếu hiện hình của video, nút "Xem trên YouTube" mở video trong ứng dụng YouTube.

### Xóm Ú 3D: bản Unreal Engine (thử nghiệm)

**[Tải XomU3D.apk](https://github.com/nlhdung/proj-hcmus-verse/releases/latest/download/XomU3D.apk)** (khoảng 2 GB, nên tải bằng Wi-Fi).

- **Khác gì ứng dụng Xóm Ú:**
  - đồ hoạ Unreal Engine 5: cây và cỏ dày, xe chạy trên đường, nhân vật chi tiết hơn;
  - tháp hoa giữa hồ Túy Xuân với chậu gốm men lam và hoa cúc vạn thọ, trụ đề thi cũ có thân kim loại, mặt kính và dải sáng màu khoa;
  - ánh sáng ngày và đêm, đèn quanh hồ, cổng trường.
- **Máy cần:**
  - Android 8.0 trở lên, chip 64-bit (arm64), điện thoại tầm trung trở lên;
  - còn trống khoảng 4,5 GB lúc cài; cài xong xoá tệp `XomU3D.apk` đã tải để lấy lại 2 GB.
- **Cài đặt:**
  - Làm như ứng dụng Xóm Ú ở trên, với tệp `XomU3D.apk`.
  - Ứng dụng có tên **Xóm Ú 3D**, cài song song với **Xóm Ú** chứ không thay thế.
- **Cách chạy:**
  - Toàn bộ khuôn viên nằm sẵn trong ứng dụng.
  - Dùng chung tài khoản, tiến độ và khuôn viên với bản web và ứng dụng Xóm Ú: thấy nhau và trò chuyện với nhau.
  - Điều khiển cảm ứng: cần ảo bên trái để đi, kéo bên phải để xoay camera, cột nút E, Chạy, Nhảy, Kho, Bản đồ, Nhiệm vụ, Bảng vàng, Tài khoản, Chat. Màn hình tự xoay ngang.
  - Có đủ năng lượng làm bài, câu hỏi ôn tập, nhiệm vụ và Bảng vàng như ứng dụng Xóm Ú.
- **Đang thử nghiệm:**
  - Chưa thử trên nhiều điện thoại.
  - Máy không mở được hoặc chạy giật thì dùng ứng dụng Xóm Ú hay bản web.
  - Góp ý cho tác giả (mục GÓP Ý của bản web), ghi kèm tên điện thoại.

## Bản Windows

Một tệp `XomU.exe`, chạy được trên Windows 10 và 11. Link tải sẽ được cập nhật ở đây.

## Cách chơi

- **Phím (máy tính):**
  - WASD: đi; chuột: xoay camera; R: chạy;
  - E: mở bài tập, bật công tắc màn chiếu, mở bảng đề thi cũ;
  - Enter: trò chuyện (Tab đổi giữa Gần và Toàn trường);
  - I: kho đồ; M: bản đồ; J: nhiệm vụ; B: Bảng vàng; N: nhận xét của giáo viên; T: tài khoản;
  - G: góp ý; Esc: đóng.
- **Điện thoại:** kéo vòng tròn bên trái để đi, vuốt phần còn lại của màn hình để xoay camera. Các nút: E, Chạy, Kho, Bản đồ, Nhiệm vụ, Tài khoản, Nhận xét, Chat, Góp ý (Bảng vàng mở từ cửa sổ Nhiệm vụ).
- **Tài khoản:**
  - Đăng nhập bằng MSSV, tên tài khoản hoặc email, hoặc tạo tài khoản mới (mã xác nhận gửi về email).
  - Ô mật khẩu có nút **Hiện/Ẩn** để xem lại mật khẩu đang gõ.
  - Quên mật khẩu: lấy lại bằng mã gửi về email, hoặc nhờ giáo viên đặt lại (giáo viên có thể gửi mật khẩu mới tới email bạn muốn).
  - Chọn **Khám phá tự do** để dạo trường không cần tài khoản.
  - Mỗi tài khoản chỉ chơi trên một thiết bị: đăng nhập ở máy khác thì máy trước tự thoát.
  - Trong Tài khoản (T): ghi **mã lớp** giáo viên cho (nếu chưa có trong danh sách lớp), chọn **khoa** của bạn.
- **Khoá học:**
  - 11 chương, từ Nhập xuất tới Danh sách liên kết, 85 bài; xong đủ bài của một chương thì mở chương sau.
  - Mỗi chương là một kho bài: bạn được bốc một đề riêng ở bảng của chương, bạn đứng cạnh làm đề khác.
  - Cửa sổ bài có đề, video bài giảng của chương, gợi ý, lịch sử các lần nộp và nhận xét của giáo viên.
  - Khung code **chỉ nhận gõ tay**: không sao chép, cắt hay dán.
- **Năng lượng làm bài:**
  - Mỗi bài lấy 10 năng lượng ở lần nộp đầu; các lần nộp sau không tốn. Tài khoản mới có 30.
  - Thiếu năng lượng thì đi tìm **vật phẩm năng lượng** quanh trường: quả táo, bánh mì, chai nước suối, hộp cơm (vật lớn hay nằm xa bảng bài).
  - Nhặt một vật thì trả lời 3 câu hỏi ôn tập của chương đang học (có khoa thì có câu theo ngành của khoa): đúng bao nhiêu phần, nhận bấy nhiêu phần năng lượng.
  - Vật phẩm ở đâu thì mọi người đều thấy như nhau; bạn lấy rồi thì chỉ mất với bạn. Mỗi khu đổi chỗ vật phẩm 5 phút một lần.
- **Nhiệm vụ (J):** ba nhiệm vụ mỗi ngày và hai nhiệm vụ mỗi tuần, của riêng bạn (nhặt vật ở một khu, trả lời đúng N câu, ghé một nơi, qua một bài code...). Xong là nhận thưởng; mỗi ngày đổi được một nhiệm vụ.
- **Bảng vàng (B):** thông báo chung, và phản hồi của tác giả cho góp ý của bạn. Có thông báo mới thì Bảng vàng tự mở khi bạn vào game.
- **Nhân vật và tên:**
  - Lần đầu vào, chọn nhân vật; đổi lại được trong Tài khoản (T).
  - Tên hiện trên đầu nhân vật là **tên hiển thị**: mặc định là một từ tiếng Anh ngẫu nhiên, đổi được trong Tài khoản (T). Họ tên thật không hiện cho người khác.
- **Trò chuyện:** kênh **Gần** tới các bạn đứng trong 5 m, kênh **Toàn trường** tới mọi người đang chơi. Lời nói hiện trong khung chat và thành bong bóng trên đầu người nói. Cần đăng nhập.
- **Đề thi cũ:**
  - Các bảng đề đặt quanh tháp hoa giữa hồ Túy Xuân, mỗi khoa một bảng.
  - Đến gần bảng, bấm E rồi trả lời đúng 3 câu hỏi để mở bảng của khoa đó.
  - Tìm đề theo môn, mã học phần, năm hoặc nội dung.
  - Cột **Trợ lý giải đề** bên cạnh đề:
    - hỏi bất cứ điều gì về đề, hoặc dùng các nút nhanh "Giải trang này", "Gợi ý", "Cần ôn gì?";
    - trợ lý là AI và có thể sai, nên tự kiểm tra lại.
- **Buổi tối** (từ 18:00 đến 05:00 theo giờ máy): trời tối, đèn đường, đèn quanh hồ, đèn cổng trường và quán Bon Bon sáng lên.
- **Góp ý cho tác giả:** chọn mục GÓP Ý ở màn hình chính hoặc bấm G khi đang chơi; gửi kèm được tối đa 2 hình.

## Cập nhật

### 22/11/2026: khoá học đầy đủ, năng lượng làm bài, nhiệm vụ, Bảng vàng

- **Khoá học 11 chương, 85 bài:**
  - thêm các chương Rẽ nhánh, Tập tin văn bản, Danh sách liên kết;
  - mỗi chương là một kho bài, mỗi người một đề riêng;
  - video bài giảng cho mọi chương, chương chưa có video thì có bài tóm tắt.
- **Năng lượng làm bài:**
  - mỗi bài lấy 10 năng lượng ở lần nộp đầu;
  - nạp năng lượng bằng cách nhặt quả táo, bánh mì, chai nước suối, hộp cơm quanh trường và trả lời 3 câu hỏi ôn tập.
- **2750 câu hỏi ôn tập**, 250 câu mỗi chương. Có câu chung và câu đặt trong ngành của từng khoa; chương đã xong thì không hỏi nữa.
- **Vật phẩm theo khu:** khuôn viên chia 22 khu. Mọi người thấy cùng vật phẩm; mỗi khu đổi chỗ vật phẩm 5 phút một lần.
- **Nhiệm vụ hằng ngày, hằng tuần** (phím J), mỗi người một bộ riêng, có thưởng thêm khi xong cả.
- **Bảng vàng** (phím B): thông báo, và phản hồi cho góp ý bạn đã gửi.
- **Nhận xét của giáo viên** trên bài nộp: đọc ở phím N và ở đầu đề bài, có báo khi có nhận xét mới.
- **Lớp và khoa:** ghi mã lớp giáo viên cho trong Tài khoản (mã sai sẽ được báo), chọn khoa để có câu hỏi theo ngành.
- **Khung code chỉ nhận gõ tay**, không sao chép hay dán.
- **Ô mật khẩu có nút Hiện/Ẩn.** Quên mật khẩu có thể nhờ giáo viên đặt lại, mật khẩu mới gửi tới email bạn muốn.
- **Xóm Ú 3D:**
  - có đủ năng lượng, câu hỏi ôn tập, nhiệm vụ, Bảng vàng như Xóm Ú;
  - vật phẩm không còn bị chìm dưới đất ở chỗ đất cao gần cổng;
  - nhặt vật phẩm thường đã nhận đúng vào kho.
- Bản web đã có các thay đổi này. Ứng dụng Android cài bản mới (`XomU.apk`, `XomU3D.apk`) để có đủ.

### 19/11/2026: Xóm Ú 3D cho Android (bản Unreal Engine, thử nghiệm)

- **Ứng dụng Xóm Ú 3D** (`XomU3D.apk`):
  - khuôn viên dựng lại bằng Unreal Engine 5;
  - cài song song với Xóm Ú, dùng chung tài khoản và tiến độ.
- **Tháp hoa giữa hồ** trong Xóm Ú 3D: chậu gốm men lam, cúc vạn thọ vàng cam rực rỡ.
- **Trụ đề thi cũ** trong Xóm Ú 3D: thân kim loại bo tròn, đế đá, mặt kính, dải sáng theo màu khoa.
- **Nhân vật** (bản web và Xóm Ú 3D):
  - chọn được cô gái áo nỉ trắng, quần jean (trước đứng cùng bạn nam ở trạm xe buýt); đây là nhân vật nữ mặc định;
  - ba bạn ngồi ghế đá mặc váy dài chấm cỏ.
- Ứng dụng Xóm Ú (`XomU.apk`) giữ nguyên bản 17/11.

### 17/11/2026: ứng dụng Android, đề thi cũ, trợ lý giải đề, đèn đêm

- **Ứng dụng Android** (`XomU.apk`): cài thẳng lên điện thoại, khuôn viên nằm sẵn trong ứng dụng, dùng chung tài khoản với bản web.
- **Đề thi cũ của các khoa:**
  - bảng đề quanh tháp hoa ở hồ Túy Xuân, gần 1.000 đề;
  - trả lời 3 câu hỏi để mở bảng của mỗi khoa;
  - đề hiện bằng chữ, đầy đủ ký hiệu toán; tìm được theo cả nội dung đề.
- **Trợ lý giải đề** ngay cạnh đề:
  - giải từng bước, gợi ý, chỉ ra phần cần ôn;
  - câu trả lời hiện dần khi trợ lý đang viết, công thức hiện thành ký hiệu toán.
- **Hồ Túy Xuân:** giữa hồ có tháp hoa, mặt hồ phản chiếu cây, nhà và tháp. Phản chiếu và bóng cây bật tắt được trong Cài đặt, kể cả trên web.
- **Đèn đêm:**
  - quanh hồ sáng nhất khuôn viên, có đèn lồng sân vườn quanh bờ;
  - cổng trường có đèn trên lối vào và đèn rọi bảng tên;
  - quán Bon Bon sáng bảng hiệu, mái hiên và trong quán.
- **Khuôn viên:**
  - căn tin thông nhau, có lầu trên ngồi được;
  - dãy C thấp hơn sân nửa tầng, có đường dốc xuống;
  - tầng hầm dưới dãy C đậu xe buýt, có ghế chờ.
- **Nhân vật:** chọn được mọi nhân vật, người khác thấy đúng nhân vật bạn chọn; tay nhân vật nữ buông tự nhiên hơn.

### 07/11/2026: chơi cùng nhau, trò chuyện, điện thoại

- **Nhiều người chơi cùng lúc:** thấy các bạn khác đi lại trong khuôn viên, và số sinh viên đang có mặt.
- **Trò chuyện** bằng chữ: kênh Gần (5 m) và Toàn trường, bong bóng lời trên đầu, lọc từ tục.
- **Tên hiển thị** trên đầu mỗi nhân vật, tự đặt trong Tài khoản.
- **Chọn nhân vật nam hoặc nữ**, giữ theo tài khoản. Dáng đứng tự nhiên; nhân vật nam có tỉ lệ chân dài hơn.
- **Chơi trên điện thoại và máy tính bảng** với joystick và nút cảm ứng.
- **Các nhóm sinh viên có sẵn** trong khuôn viên giờ có cả trên web (đôi bạn chờ xe buýt, các nhóm đứng trò chuyện, người mặc vest ở quán Bon Bon, hai tượng ở cổng), tải dần sau khi vào game.
- **Nhanh hơn khoảng ba lần** trên web.
- **Bản đồ nhỏ** hình tròn có viền vàng.
- **Một tài khoản một thiết bị.**
- **Sửa lỗi:** chuột biến mất khi chọn nhân vật ngay sau khi đăng nhập.

### 07/11/2026: bản web đầu tiên

- **Chơi ngay trên trình duyệt** tại https://ú.llms.vn, dùng chung tài khoản và tiến độ với bản Windows.
- **Màn chiếu trong phòng học** phát video bài giảng YouTube ngay trên màn, có tiếng.
  - Chọn khoa, môn, bài; ai cũng xem được, kể cả khi chưa đăng nhập.
  - Video tự dừng khi đi xa khỏi phòng.
  - Nút "Xem trên YouTube" mở video trong trình duyệt.
- **Hộp thoại góp ý:** viết chữ, kèm tối đa 2 hình, gửi thẳng cho tác giả.
- **Quên mật khẩu:** mã đặt lại gửi về email.
- **Camera** quay theo chuột chậm và dễ điều khiển hơn.
- **Khuôn viên:**
  - cầu nối có mái che từ dãy D sang dãy C ở tầng 2;
  - trạm xe bus và bảng tin bên lề đường, có đôi bạn đứng chờ xe;
  - bàn giáo viên dời vào góc phòng, không che màn chiếu.

## Giấy phép của phần mềm bên thứ ba

- Godot Engine (MIT), cùng các thư viện Android đi kèm bản Android của Godot (Apache 2.0)
- Godot WRY (MIT), chỉ trong bản Windows
- Unreal® Engine, chỉ trong Xóm Ú 3D. Xóm Ú 3D uses the Unreal® Engine. Unreal® is a trademark or registered trademark of Epic Games, Inc. in the United States of America and elsewhere. Unreal® Engine, Copyright 1998–2026, Epic Games, Inc. All rights reserved.
- MetaHuman (giấy phép MetaHuman của Epic Games) và phông Roboto (Apache 2.0), chỉ trong Xóm Ú 3D
- Phông Be Vietnam Pro và JetBrains Mono (SIL Open Font License), DejaVu Sans (giấy phép Bitstream Vera / DejaVu)
- Video bài giảng thuộc kênh YouTube của giảng viên
