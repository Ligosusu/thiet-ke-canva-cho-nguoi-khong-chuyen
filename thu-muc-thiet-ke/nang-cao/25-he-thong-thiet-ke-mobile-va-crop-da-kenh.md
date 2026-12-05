# Hệ thống thiết kế mobile và crop đa kênh

## Mục tiêu

Một nội dung có thể xuất hiện trên màn hình dọc, bài vuông, video ngang và các giao diện khác nhau. Làm một tệp rồi cắt tự động thường khiến chữ mất, sản phẩm lệch hoặc lời kêu gọi bị che. Mục tiêu của chương này là xây dựng một hệ thống thiết kế thích ứng: giữ nguyên thông điệp và nhận diện cốt lõi, nhưng tổ chức lại bố cục cho từng khung hình và nơi đăng. “Responsive” ở đây là cách gọi thực hành cho khả năng bố cục tự điều chỉnh theo diện tích hiển thị; “adaptive” là chủ động tạo biến thể bố cục có quy tắc cho các kích cỡ hoặc ngữ cảnh cụ thể. Người làm nội dung không cần viết mã để áp dụng hai ý tưởng này.

Ta không tối ưu cho một con số pixel bất biến. Ta thiết kế theo mục đích, tỷ lệ, giao diện phủ lên nội dung và cách người xem lướt trên điện thoại. Thông số nền tảng thay đổi; vì vậy, kiểm tra lại hướng dẫn và màn hình xem trước ngay trước lần xuất bản là một bước trong quy trình, không phải việc phụ.

## Tư duy bố cục: giữ điều gì, thay đổi điều gì

Trước khi tạo kích thước, tách nội dung thành ba tầng. Tầng một là điều không được mất: sản phẩm, lời hứa chính đã được xác nhận, thương hiệu và hành động cần làm. Tầng hai là nội dung hỗ trợ: một lợi ích, một con số, giá hoặc điều kiện ưu đãi. Tầng ba là phần có thể chuyển sang chú thích, lời thoại hoặc trang tiếp theo: diễn giải dài, thông tin nền và chi tiết không cần thiết để hiểu hình đầu tiên. Khi khung nhỏ đi, bỏ hoặc chuyển tầng ba trước; không thu mọi thứ thành chữ li ti.

Hãy tạo một “vùng lõi” ở giữa khung, nơi đặt sản phẩm và thông tin quan trọng nhất. Vùng này không phải một con số an toàn được mọi nền tảng bảo đảm. Nó là biên thiết kế nội bộ để chịu được thay đổi giao diện, cắt ảnh, xem trước trên nhiều thiết bị và chuyển khung. Có thể bắt đầu bằng việc dành khoảng 8–10% mỗi cạnh cho khoảng thở trên ảnh tĩnh; với video dọc, cần dè dặt hơn ở đầu và cuối khung vì tên tài khoản, nút hành động, chú thích và điều khiển có thể phủ lên hình. Đây là lề thử nghiệm, không phải cam kết vùng UI cố định. Với quảng cáo Meta, hướng dẫn hiện hành yêu cầu để mép trên, dưới và hai bên thông thoáng cho nội dung 9:16; nội dung quan trọng nên ở sâu bên trong vùng an toàn. Nếu quảng cáo Reels có tuyên bố miễn trừ, Meta khuyên để 40% phần dưới không có chữ, logo hay yếu tố chủ chốt.[1]

Thứ bậc thị giác cũng cần bền khi crop: mắt người xem nhận ra sản phẩm trước, sau đó đọc tiêu đề, rồi mới đến giá hoặc hành động. Đừng gắn ý nghĩa vào một vị trí duy nhất, chẳng hạn luôn đặt giá sát góc dưới bên phải. Hãy để mỗi nhóm thông tin tự đứng được và có khoảng cách rõ ràng với mép. Nếu dùng hình người, chừa khoảng cho khuôn mặt và tay; nếu dùng ảnh sản phẩm, giữ trọn hình dáng và chi tiết giúp nhận diện. Một khung dọc thường cho phép tiêu đề nằm trên sản phẩm; khung vuông có thể cần rút tiêu đề hoặc chuyển nó xuống một dải riêng; khung ngang thường cần xếp sản phẩm lệch một bên, để bên kia cho chữ.

## Kích thước tham khảo và quy tắc kiểm tra

Bảng dưới đây là các khung làm việc thuận tiện, không phải cam kết rằng mọi vị trí sẽ hiển thị y nguyên. Nền tảng có thể cắt ảnh, thu nhỏ, thêm khoảng đệm hoặc có quy định riêng cho quảng cáo. Khi mục tiêu là chạy quảng cáo, đối chiếu đúng vị trí trong Ads Guide hoặc trình tải lên của nền tảng.

| Tình huống | Tỷ lệ và khung làm việc gợi ý | Ghi chú khi kiểm tra |
|---|---:|---|
| Bài dọc feed / ảnh chân dung | 4:5, 1080 × 1350 px | Instagram hiện giữ ảnh rộng 1080 px nếu tỷ lệ từ 1.91:1 đến 3:4; ảnh ngoài dải sẽ bị cắt. 4:5 nằm trong dải này.[2] |
| Ảnh vuông / ô danh mục | 1:1, 1080 × 1080 px | Thường thuận tiện cho lưới và danh mục. Xem thêm hình thu nhỏ trên trang hồ sơ. |
| Story, Reel, video ngắn dọc | 9:16, 1080 × 1920 px | Đây là khung làm việc phổ biến, không phải mức tối thiểu phổ quát. Instagram Reels chấp nhận tỷ lệ 1.91:1 đến 9:16, tối thiểu 720 px và 30 hình/giây; hướng dẫn Meta Ads khuyến nghị 9:16 cho Reels/Stories.[3] |
| Video ngang / trình phát rộng | 16:9, 1920 × 1080 px | YouTube tự thích nghi trình phát với tỷ lệ video và thiết bị; tránh nhúng dải đen vào chính tệp video.[4] |
| TikTok Auction In-Feed Ads | Dọc 9:16 từ 540 × 960; vuông từ 640 × 640; ngang 16:9 từ 960 × 540 | Đây là thông số quảng cáo Non-Spark đã công bố tháng 6/2026, không nên suy diễn thành quy tắc cho mọi nội dung TikTok hữu cơ.[5] |

Bảng Meta Ads có các lựa chọn tỷ lệ theo từng vị trí: Facebook Feed khuyến nghị 4:5; Instagram Feed khuyến nghị 4:5 cho ảnh và 9:16 cho video; Reels khuyến nghị 9:16. Hỗ trợ một tỷ lệ không có nghĩa nó được khuyến nghị cho mọi mục tiêu. Meta cũng lưu ý màn hình cao hơn 9:16 có thể phóng hình, làm mất phần ngoài vùng an toàn.[6] Vì thế, khi dùng một bộ tệp cho cả bài thường và quảng cáo, hãy dùng thông số vị trí đăng thực tế thay vì chỉ nhìn tên nền tảng.

## Hệ mô-đun: một chiến dịch, nhiều bố cục

Hãy thiết kế từ các mô-đun có thể di chuyển, thay vì một tấm hình duy nhất với mọi thành phần khóa cứng. Một mô-đun có thể là ảnh sản phẩm, tiêu đề, thẻ giá, nhãn ưu đãi, logo và nút hành động. Quy định trước những gì được đổi: vị trí, kích cỡ tương đối, số dòng, màu nền phụ. Quy định những gì không được đổi tùy tiện: màu thương hiệu chính, cách viết tên sản phẩm, điều kiện giá, ngày hết hạn, hình dáng thực của hàng hóa và ý nghĩa của thông điệp.

Tạo một bộ nền tảng gồm ba trang gốc: 9:16, 1:1 và 16:9. Nếu 4:5 là vị trí ưu tiên, thêm trang 4:5 thay vì ép nó từ ảnh vuông. Trên mỗi trang, tạo vùng đặt sản phẩm, tiêu đề, nội dung phụ và hành động. Giữ thước đo khoảng cách bằng một đơn vị nội bộ, chẳng hạn “gấp đôi chiều cao chữ chú thích” cho lề bên; đơn vị tương đối sẽ linh hoạt hơn quy tắc chỉ ghi số pixel. Chọn 1–2 cỡ chữ chính có quan hệ rõ ràng; khi chuyển khung, thay số dòng hoặc vị trí trước khi giảm cỡ chữ. Có thể tạo nhiều trang trong cùng tài liệu hoặc sao chép trang rồi chỉnh thủ công. Không cần dựa vào chức năng Magic Resize hay tính năng trả phí nào.

Với chiến dịch có nhiều sản phẩm, dùng cùng một cấu trúc mô-đun nhưng đổi ảnh và nội dung đã kiểm tra. Đặt tên trang theo kênh và tỷ lệ, chẳng hạn `01_IG-feed_4x5`, `02_Story_9x16`, `03_Web_16x9`. Tránh gọi tệp “final-final”. Đặt phiên bản gốc có thể sửa riêng khỏi bản xuất, và ghi rõ ai duyệt giá, ai duyệt hình, ngày cập nhật. Nếu thông điệp dài, giữ phần lời giải thích trong chú thích bài đăng hoặc tạo chuỗi trang; đừng thu nhỏ đến mức không đọc được để nhồi vào một ảnh.

## Quy trình thực hiện từng bước

1. **Chốt mục tiêu và đích đến.** Ghi hành động mong muốn, nhóm người xem, kênh, vị trí hiển thị (feed, story, quảng cáo, trang hồ sơ) và loại tệp. “Đăng Instagram” chưa đủ cụ thể: ảnh feed, Reel và quảng cáo Reels có thể khác cách cắt và lớp giao diện.
2. **Xác nhận dữ kiện.** Người phụ trách kiểm tra tên sản phẩm, giá, điều kiện khuyến mãi, ngày, đường dẫn và tuyên bố. Đưa thông tin phức tạp ra khỏi hình nếu người xem cần thêm ngữ cảnh.
3. **Phân tầng nội dung.** Đánh dấu yếu tố bắt buộc, nên có và có thể bỏ. Chọn một thông điệp duy nhất cho mỗi khung. Một trang không nên vừa thông báo giảm giá, vừa kể lịch sử thương hiệu, vừa giới thiệu nhiều sản phẩm không liên quan.
4. **Kiểm tra thông số hiện hành.** Mở hướng dẫn chính thức của nền tảng hoặc phần xem trước khi tải lên; ghi tỷ lệ, chiều rộng/cao tối thiểu và mọi hạn chế liên quan. Bảng ở trên chỉ là điểm khởi đầu. Nếu cần quảng cáo nhiều vị trí, xem trước từng placement riêng.
5. **Làm bố cục gốc.** Đặt sản phẩm và thông điệp trong vùng lõi. Tạo một bản không có chữ hoặc bản nền sạch nếu nhóm cần dùng lại hình. Kiểm tra tương phản chữ với nền, đặc biệt khi xem ở kích thước điện thoại.
6. **Tạo từng biến thể bằng sắp xếp lại.** Sao chép trang, thay tỷ lệ khung, phóng/thu ảnh có chủ đích, chỉnh vị trí mô-đun và rút nội dung. Không kéo méo ảnh để lấp khung. Với ảnh, chọn lại điểm crop. Với video, kiểm tra phần chuyển động và điểm kết ở từng khung.
7. **Đặt vùng giao diện và vùng crop thử.** Bật lớp hướng dẫn do nền tảng cung cấp nếu có; nếu không, dùng một hình chữ nhật bán trong suốt do nhóm tự tạo làm lề cảnh báo, rồi ẩn trước khi xuất. Không coi một lớp mẫu tự vẽ là vùng an toàn chính thức.
8. **Thử trên điện thoại và màn hình xem trước.** Xem bài trong đúng luồng, trang hồ sơ và màn hình quảng cáo nếu có. Kiểm tra xem tên người dùng, biểu tượng, phụ đề, nút kêu gọi hoặc thanh điều khiển có che thông tin không. Với quảng cáo Meta, bật Safe Zone guardrail trong Ads Manager nếu tùy chọn đó có ở tài khoản, nhưng vẫn cần xem bản preview thực tế.[1]
9. **Xuất bản thử và kiểm tra sau tải lên.** Mở hình đã đăng bằng tài khoản xem thông thường. Kiểm tra crop thumbnail, chữ nhỏ, màu, âm thanh/phụ đề và hành động. Nếu phát hiện lỗi, sửa bản gốc và xuất lại biến thể bị ảnh hưởng.
10. **Lưu và ghi nhận.** Lưu trang gốc, biến thể, ngày kiểm tra thông số, tên người duyệt và vị trí dự kiến. Khi quy cách nền tảng đổi, chỉ cập nhật trang bị ảnh hưởng nhưng phải thử lại toàn bộ placement liên quan.

## Tình huống SME: tiệm trà đóng chai “Mộc Vị”

Ví dụ giả định: tiệm có ngân sách sản xuất nội dung hạn chế và muốn giới thiệu trà tắc chai 330 ml trong một tuần. Mục tiêu là giúp khách nhận ra sản phẩm, biết giá 29.000 đồng và nhắn tin đặt hàng. Nhóm có ảnh chai tự chụp, logo và nội dung khuyến mãi “mua 4 miễn phí giao trong bán kính 3 km”. Đây là con số minh họa để luyện thiết kế, không phải dữ liệu thị trường.

Nhóm làm ba biến thể. Bản 4:5 cho feed đặt chai lớn ở giữa lệch trái, tiêu đề “Trà tắc ủ lạnh”, giá ở cụm bên phải, điều kiện khuyến mãi ở cuối nhưng cách mép. Bản 9:16 đặt tiêu đề ở vùng trên nhưng không sát viền, chai ở giữa và lời kêu gọi “Nhắn tin đặt” ở dưới vùng chữ giao diện. Bản vuông chỉ giữ chai, tên và giá; phần ưu đãi chuyển sang chú thích nếu khung quá chật. Trong bản ngang, chai đặt ở một phần ba bên trái và phần chữ ở bên phải. Hình ảnh, màu chai và giá không thay đổi giữa các phiên bản.

| Biến thể | Vai trò | Nội dung giữ trong hình | Kiểm tra bắt buộc |
|---|---|---|---|
| 4:5 feed | Dừng lướt và giới thiệu | Chai, tên, giá, ưu đãi gọn | Cắt xem trong feed; chữ cuối không sát đáy |
| 9:16 story/reel | Xem toàn màn hình, tạo hành động | Chai, tên, một lợi ích, CTA | Vùng UI trên/dưới; kiểm tra Safe Zone khi chạy quảng cáo |
| 1:1 | Chia sẻ nhanh và dùng lại | Chai, tên, giá | Không mất nắp/chai; thumbnail nhìn rõ |
| 16:9 | Màn hình rộng hoặc bìa nội dung | Chai ở trái, tên và lời mời ở phải | Không có khoảng trống giả bằng dải đen |

Trong tuần thử nghiệm, giả sử nhóm ghi nhận 1.200 lượt hiển thị cho mỗi biến thể; tỷ lệ nhấn vào hồ sơ lần lượt là 2,1%, 2,8%, 1,7% và 1,9%. Con số mô phỏng này không chứng minh khung dọc luôn thắng, vì nội dung, thời điểm và vị trí khác nhau. Nó gợi ý cần so sánh trên cùng mục tiêu, ngân sách, khoảng thời gian và nội dung; nếu một biến thể có nhiều nhắn tin hơn nhưng tỷ lệ xem thấp hơn, hãy đánh giá theo hành động kinh doanh chứ không chỉ lượt thích. Ghi cả chi phí và số đơn đã xác nhận, thay vì tuyên bố “hiệu quả hơn” từ một lần thử nhỏ.

## Bài tập và lời giải mẫu

**Bài tập.** Một tiệm bánh đăng bánh quy hộp quà có dòng tiêu đề 7 từ, giá, bốn vị, ngày đặt trước, địa chỉ, mã QR và hai lời kêu gọi. Hãy tạo ý tưởng cho bản 4:5, 1:1 và 9:16. Chọn nội dung bắt buộc trong ảnh và chỉ ra phần cần chuyển sang chú thích.

**Lời giải mẫu.** Bắt buộc là ảnh hộp thật, tên hộp, một lời kêu gọi duy nhất, giá hoặc cách nhận giá, hạn đặt nếu là ưu đãi theo thời gian. Trước hết cần xác minh mã QR có cần thiết không; nếu xem trên cùng điện thoại, người xem khó quét mã đang hiển thị trên màn hình đó, nên thay bằng “Nhắn tin để đặt” hoặc liên kết hồ sơ. Bản 4:5 dùng hộp ở khoảng giữa, tiêu đề rút còn “Hộp bánh quy 4 vị”, giá và ngày đặt ở chân nhưng có lề. Bản 1:1 bỏ địa chỉ và mô tả bốn vị chi tiết, chỉ giữ số lượng vị; thông tin chi tiết nằm trong chú thích. Bản 9:16 chia bố cục theo chiều dọc: tiêu đề, hộp, giá, CTA; bỏ địa chỉ dài và đặt ở chú thích, tránh đặt CTA sát mép dưới. Thử crop thumbnail, xem chữ ở điện thoại và hỏi người khác đọc lại giá, hạn đặt trước khi xuất.

## Lỗi thường gặp và cách sửa

- **Chỉ đổi kích thước nhưng không đổi bố cục:** chữ và hình bị dồn vào một góc. Hãy dựng lại thứ tự mô-đun, chuyển chữ dài ra khỏi hình và thử một điểm crop mới.
- **Thu nhỏ mọi thứ để giữ đủ nội dung:** người xem không đọc được. Bỏ thông tin phụ hoặc chia thành trang tiếp theo; đừng dùng cỡ chữ thấp chỉ để “đủ chỗ”.
- **Đặt CTA ở mép dưới video dọc:** giao diện che mất. Đưa CTA lên cao hơn vùng điều khiển và kiểm tra bản xem trước thực tế.
- **Dựa vào một vùng an toàn cố định trên mạng:** các giao diện thay đổi theo vị trí, thiết bị và lựa chọn quảng cáo. Dùng tài liệu chính thức mới nhất, công cụ Safe Zone nếu có và thử tải lên riêng.
- **Để logo, giá hoặc dấu hiệu nhận biết sát khung:** khi cắt thumbnail sẽ mất một phần. Đưa chúng vào vùng lõi và chụp lại bản thu nhỏ.
- **Kéo méo sản phẩm để lấp khung:** làm sai hình dáng, gây nghi ngờ. Giữ tỷ lệ ảnh, thêm nền hoặc chọn lại crop.
- **Dùng một tệp xuất cho mọi kênh:** mỗi nơi có thể nén, hiển thị hoặc crop khác. Lưu tệp theo biến thể và xem lại nơi nhận cuối.
- **Nhầm tỷ lệ được chấp nhận với tỷ lệ tối ưu:** đọc bảng placement đúng mục tiêu, không suy ra từ việc nút tải lên chấp nhận tệp.

## Checklist trước khi đăng

- [ ] Đã ghi rõ kênh, vị trí đăng, mục tiêu và hành động mong muốn.
- [ ] Tỷ lệ và kích thước được đối chiếu với tài liệu hiện hành của đúng placement.
- [ ] Có phiên bản riêng cho các tỷ lệ quan trọng; không chỉ kéo giãn một tệp.
- [ ] Sản phẩm, giá, điều kiện, ngày và CTA vẫn đúng ở tất cả biến thể.
- [ ] Chữ dễ đọc khi thu nhỏ; tương phản đủ rõ.
- [ ] Thành phần quan trọng nằm sâu trong khung, tránh giao diện phủ và crop thumbnail.
- [ ] Đã xem trước trên điện thoại và luồng đăng/quảng cáo thật.
- [ ] Bản gốc, bản xuất, người duyệt và ngày kiểm tra được lưu đúng tên.

## Mẫu phiếu chuẩn bị đa kênh

| Trường cần ghi | Nội dung điền |
|---|---|
| Tên chiến dịch / sản phẩm |  |
| Mục tiêu và CTA duy nhất |  |
| Kênh, vị trí hiển thị, đối tượng |  |
| Tệp gốc và người có quyền sử dụng |  |
| Yếu tố bắt buộc / nên có / chuyển sang caption |  |
| Tỷ lệ, kích thước, ngày kiểm tra thông số |  |
| Crop hoặc vùng giao diện cần lưu ý |  |
| Người duyệt thông tin, người duyệt hình |  |
| Tên các bản xuất và ngày đăng |  |

## Ghi chú công cụ

Trong Canva hoặc công cụ tương tự, có thể tạo trang theo kích thước tùy chỉnh nếu lựa chọn đó được cung cấp, sao chép trang, kéo thả mô-đun, đặt hướng dẫn lề và xuất từng trang. Nếu tùy chỉnh kích thước hoặc đổi tự động không có trong gói đang dùng, hãy tạo thiết kế mới theo đúng kích thước, sao chép nội dung thủ công rồi căn lại. Không cần dùng Magic Resize, mẫu trả phí, ảnh stock trả phí hay tính năng AI. Tên nút thay đổi theo phiên bản. Chỉ sử dụng ảnh, font, nhạc và đồ họa mà nhóm có quyền dùng trong đúng mục đích; lưu nguồn và kiểm tra điều khoản trước khi xuất.

## Tài liệu tham khảo

[1]: https://www.facebook.com/business/help/980593475366490 "About text overlays and the safe zone for ads on Facebook and Instagram"
[2]: https://help.instagram.com/1631821640426723/ "Image resolution of photos you share on Instagram"
[3]: https://help.instagram.com/1038071743007909 "Reel size and aspect ratios on Instagram"
[4]: https://support.google.com/youtube/answer/6375112?hl=en "Video resolution and aspect ratios"
[5]: https://ads.tiktok.com/help/article/tiktok-auction-in-feed-ads "TikTok Auction In-Feed Ads specifications"
[6]: https://www.facebook.com/business/help/682655495435254 "Aspect ratios supported by placements in Meta Ads Manager"
