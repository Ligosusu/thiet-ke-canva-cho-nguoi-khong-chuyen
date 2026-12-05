# Design system và quản trị mẫu cho nhóm nhỏ

## Mục tiêu

Một nhóm nhỏ không cần xây một hệ thống thiết kế phức tạp như doanh nghiệp lớn mới có thể làm hình ảnh nhất quán. Điều cần thiết là một bộ quy tắc đủ nhỏ để mọi người hiểu, dùng lại và sửa mà không làm hỏng nhận diện hoặc thông tin. Chương này hướng dẫn cách tổ chức token, thành phần, biến thể, quy tắc đặt tên, thư viện mẫu dùng chung, quyền chỉnh sửa, phiên bản, bàn giao và QA. Có thể áp dụng trong Canva hoặc công cụ thiết kế trực quan khác; tên nút, khả năng chia sẻ và lựa chọn xuất thay đổi theo công cụ, phiên bản, thiết bị và gói sử dụng. Không bài nào giả định một tính năng cụ thể luôn có sẵn.

Design system trong ngữ cảnh này là **bộ quy tắc và tài sản thiết kế có thể tái sử dụng**, không nhất thiết là phần mềm hay một thư viện kỹ thuật. Mục tiêu không phải ép mọi ấn phẩm trông giống hệt nhau, mà làm cho những quyết định lặp lại trở nên dễ, còn quyết định quan trọng được kiểm soát. Một mẫu tốt giúp người mới thay nội dung an toàn; một hệ thống tốt còn cho biết khi nào không nên dùng mẫu đó.

## Thành phần của một hệ thống thiết kế nhỏ

### Token: quy ước trước khi trang trí

Token là tên gọi ổn định cho một giá trị hoặc lựa chọn thiết kế. Với nhóm không viết mã, token có thể chỉ là một bảng hướng dẫn: màu thương hiệu chính, màu nền, màu chữ, cỡ chữ tiêu đề, cỡ chữ nội dung, khoảng cách, bo góc, kiểu đường viền và cách dùng logo. Lợi ích của tên token là người làm việc có thể nói “dùng màu nền phụ” thay vì đoán màu gần giống.

Hãy bắt đầu với vài nhóm tối thiểu:

- **Màu:** `color.brand.primary`, `color.brand.secondary`, `color.text.primary`, `color.surface`, `color.status.warning`. Ghi mã màu nếu nhóm có quyết định dùng mã, nhưng xem đó là chuẩn nội bộ trên màn hình chứ không phải bảo đảm màu in.
- **Chữ:** `type.heading`, `type.body`, `type.caption`, kèm tên kiểu chữ, độ đậm, khoảng dòng và ví dụ sử dụng. Kiểm tra đủ dấu tiếng Việt trên thiết bị và ứng dụng thật.
- **Khoảng cách:** chọn một thang đơn giản như `space.1`, `space.2`, `space.3` và ghi quan hệ hoặc giá trị quy ước. Thang có thể dựa trên đơn vị tương đối để linh hoạt theo khung.
- **Hình ảnh và hình khối:** cách dùng nền, bo góc, bóng, nét viền, khung ảnh, tỷ lệ đặt logo và vùng trống quanh logo.
- **Nội dung:** cách viết tên sản phẩm, giá, đơn vị, CTA, ngày, chú thích ảnh và điều kiện ưu đãi.

Không cần tạo quá nhiều token. Nếu người dùng phải mở một bảng dài để tìm màu cho một bài đăng, hệ thống đang vượt quá nhu cầu. Mỗi quy ước nên trả lời một vấn đề lặp lại; nếu chỉ được dùng một lần, có thể không phải token.

### Thành phần, biến thể và mẫu hoàn chỉnh

**Thành phần** là một đơn vị được lặp lại, chẳng hạn thẻ giá, nhãn “mới”, khối CTA, dải thông tin liên hệ, tiêu đề, chân trang hoặc khung ảnh sản phẩm. Thành phần nên có cấu trúc và quy tắc: nội dung nào được sửa, tối đa mấy dòng, tương phản cần giữ ra sao, hình nào được thay và yếu tố nào không được kéo méo.

**Biến thể** là các lựa chọn có chủ đích của cùng thành phần: thẻ giá nền sáng/tối, CTA chính/phụ, bố cục ngang/dọc, ảnh nền/ảnh tách nền. Không tạo biến thể chỉ vì ai đó muốn một màu tùy hứng; mỗi biến thể cần tình huống sử dụng. Ghi rõ điều kiện, ví dụ `price-card--sale` chỉ dùng khi mức giảm và thời hạn đã được xác nhận.

**Mẫu** là bố cục đã kết hợp nhiều thành phần cho một nhu cầu, như bài giới thiệu sản phẩm, thông báo lịch nghỉ, bảng giá hoặc story. Mẫu không phải là luật cứng. Nó là điểm xuất phát, có thể cần biên tập lại theo nội dung, kênh và đối tượng. Tách ba cấp độ này giúp nhóm biết thay một token khác với thay cấu trúc thành phần hay tạo hẳn một mẫu mới.

### Quy tắc đặt tên và tìm kiếm

Tên tệp cần cho biết mục đích, kênh hoặc tỷ lệ, trạng thái và phiên bản khi thích hợp. Dùng một cấu trúc thống nhất, ví dụ:

`[thương-hiệu]_[loại-nội-dung]_[kênh-hoặc-tỷ-lệ]_[trạng-thái]_v[phiên-bản]`

Tên mẫu như `MocVi_product-feed_4x5_APPROVED_v1.2` dễ tìm và có ý nghĩa hơn `mau-moi-final2`. Dùng số thứ tự nếu cần sắp xếp; viết thường hoặc cách phân tách nhất quán, tránh ký tự gây lỗi đồng bộ. Tên trạng thái có thể gồm `DRAFT`, `REVIEW`, `APPROVED`, `ARCHIVED`; định nghĩa ngắn gọn ai được chuyển từ trạng thái này sang trạng thái khác. Không ghi dữ liệu nhạy cảm của khách hàng hoặc thông tin cá nhân vào tên tệp.

## Ví dụ minh họa: tiệm bánh “Bếp Mơ”

Tình huống giả định: Bếp Mơ có một quản lý, một nhân viên nội dung và hai nhân viên cửa hàng thay ca. Trong một tháng họ làm khoảng 24 ấn phẩm: 12 bài sản phẩm, 6 story khuyến mãi, 4 thông báo lịch và 2 bảng giá. Trước khi chuẩn hóa, ba người dùng ba sắc xanh gần giống nhau, giá đặt ở vị trí khác nhau và đôi khi nhân viên sửa nhầm nội dung mẫu. Các con số dưới đây dùng để minh họa cách đo quy trình, không phải chuẩn năng suất chung.

Nhóm thống nhất 5 token màu, 3 kiểu chữ, 4 mức khoảng cách và 6 thành phần cơ bản. Từ đó dựng 4 mẫu được duyệt: sản phẩm 4:5, story 9:16, khuyến mãi và lịch nghỉ. Có thêm một trang “bắt đầu ở đây” ghi quy tắc. Trong 4 tuần thử nghiệm, thời gian làm trung bình cho một bài sản phẩm giảm theo bảng minh họa; không kết luận điều này chỉ nhờ mẫu vì số bài và độ khó mỗi tuần có thể khác nhau.

| Chỉ số nội bộ | Trước thử nghiệm | Sau 4 tuần thử nghiệm | Cách hiểu thận trọng |
|---|---:|---:|---|
| Thời gian làm một bài sản phẩm (phút) | 42 | 28 | Ghi thời gian thực; so sánh các việc có độ khó gần nhau |
| Lần sửa do sai giá/CTA trong 12 bài | 5 | 2 | Cần ghi nguyên nhân; không đồng nhất mọi lỗi với thiết kế |
| Màu xanh khác nhau trong mẫu được rà | 7 | 3 | Mục tiêu là phân loại rõ, không buộc tất cả màu phải biến mất |
| Mẫu được dùng lại ít nhất một lần | 1/4 | 4/4 | Có thể cho thấy mẫu hữu ích, chưa nói lên hiệu quả bán hàng |

Quy ước mới: giá, ngày và điều kiện khuyến mãi luôn có người phụ trách nội dung xác nhận; nhân viên cửa hàng chỉ được thay trường được đánh dấu. Nhân viên có thể tạo bản sao để làm bài mới, nhưng không sửa mẫu gốc. Quản lý giữ trách nhiệm duyệt nội dung và quyết định thay đổi token. Nếu cần một ngoại lệ, người tạo ghi lý do thay vì lén phá bố cục.

## Quản trị thư viện mẫu, quyền và phiên bản

Một thư viện dùng chung cần có **nguồn chuẩn duy nhất**: vị trí mà nhóm quy định là nơi lấy bản mẫu hiện hành. Nếu tồn tại nhiều bản sao cùng được coi là bản gốc, người làm nội dung sẽ không biết đâu là bản đúng. Thư mục có thể chia thành `00_Huong-dan`, `01_Tokens-va-thanh-phan`, `02_Mau-duoc-duyet`, `03_Dang-thu-nghiem`, `99_Luu-tru`. Tổ chức theo công cụ hiện có; nếu công cụ không hỗ trợ cấu trúc đó, dùng tên rõ ràng và một tài liệu chỉ đường.

Phân quyền theo công việc, không theo cấp bậc danh nghĩa. Người **quản trị hệ thống** quản lý nguồn chuẩn, quyền truy cập và phiên bản. Người **biên tập mẫu** được chỉnh mẫu gốc sau khi có yêu cầu và rà soát. Người **tạo nội dung** sao chép mẫu và điền nội dung đã xác nhận. Người **duyệt** kiểm tra thông tin, nhận diện và sẵn sàng phát hành. Một người có thể kiêm nhiều vai trò trong nhóm nhỏ, nhưng nên nói rõ vai trò nào đang thực hiện ở từng lần duyệt. Cấp quyền thấp nhất đủ để làm việc; khi nhân sự nghỉ hoặc đổi nhiệm vụ, rà lại quyền truy cập theo quy trình nội bộ.

Quản lý phiên bản cần phân biệt thay đổi nhỏ và thay đổi có ảnh hưởng. Có thể dùng `MAJOR.MINOR.PATCH`: thay đổi cấu trúc, màu/kiểu chữ nền tảng hoặc yêu cầu khiến mẫu cũ không còn tương thích thì tăng số chính; bổ sung thành phần hoặc biến thể tương thích thì tăng số phụ; sửa chính tả trong hướng dẫn không đổi cách dùng thì tăng số vá. Đây là quy ước nội bộ, không phải tiêu chuẩn bắt buộc. Mỗi bản phát hành ghi ngày, người thay đổi, nội dung, lý do, ảnh hưởng đến tệp đang làm và kế hoạch xử lý bản cũ. Không ghi đè âm thầm lên bản đã được duyệt cho một chiến dịch đang chạy.

## Quy trình triển khai từng bước

1. **Kiểm kê ấn phẩm lặp lại.** Xem những tệp nhóm đã làm trong vài tuần gần nhất. Ghi loại nội dung, kênh, yếu tố thương hiệu, lỗi lặp, ai sửa và việc nào tốn thời gian. Bỏ qua các chi tiết chỉ xuất hiện một lần.
2. **Chọn phạm vi tối thiểu.** Ưu tiên 3–5 loại ấn phẩm tạo đều đặn hoặc có rủi ro sai giá/ngày cao. Không chuẩn hóa mọi thứ cùng lúc. Đặt mục tiêu có thể quan sát, như giảm số lần sửa sai dữ kiện hoặc rút ngắn thời gian tìm mẫu.
3. **Chốt token cùng người có trách nhiệm.** Thu logo và tư liệu có nguồn; thống nhất màu, chữ, khoảng cách và quy tắc hình ảnh. Ghi cả trường hợp không nên dùng. Thử dấu tiếng Việt, chữ trên nền, xem ở kích thước nhỏ và in thử nếu mục đích là in.
4. **Dựng thành phần, rồi ghép mẫu.** Làm từng khối với nội dung giả lập trước; kiểm tra co giãn, dòng chữ dài, tên dài và ảnh khác tỷ lệ. Sau đó xây mẫu cho đúng kênh. Tránh dùng nội dung thử có thể bị nhầm thành giá hoặc ưu đãi thật.
5. **Đặt quy tắc tên và cấu trúc thư viện.** Tạo một bản chỉ đường: nguồn chuẩn nằm ở đâu, mẫu nào đã duyệt, người liên hệ là ai, cách tạo bản sao, nơi lưu bản xuất và quy tắc lưu trữ phiên bản cũ.
6. **Thiết lập quyền và luồng duyệt.** Xác định ai được xem, dùng, sửa mẫu gốc, xuất bản và phê duyệt. Có thể dùng một bước duyệt nhẹ cho bài thường và hai người duyệt cho nội dung có giá, điều kiện hoặc tuyên bố quan trọng. Cách chia quyền phụ thuộc công cụ; nếu không thể tách quyền kỹ thuật, ghi quy trình bù trừ bằng tài liệu và kiểm tra.
7. **Thử với việc thật có rủi ro thấp.** Chọn một nội dung thực, nhưng chưa phát hành, rồi để một người khác làm theo hướng dẫn. Ghi lại chỗ họ hỏi, sửa nhầm hoặc không tìm thấy. Quan sát việc dùng thật hữu ích hơn việc người tạo mẫu tự kiểm tra mình.
8. **QA trước khi phát hành.** Kiểm tra nội dung, bố cục, kích thước theo kênh, phiên bản mẫu, quyền dùng tư liệu, tương phản, dấu tiếng Việt, crop, liên kết và tệp xuất. Xem ở thiết bị/đích đến phù hợp. Người tạo không nên là người duy nhất tự xác nhận mọi dữ kiện.
9. **Phát hành và hướng dẫn bàn giao.** Đánh dấu mẫu hiện hành, ngày duyệt, phạm vi dùng, trường có thể sửa và trường khóa theo quy ước. Bàn giao bản gốc, bản xuất, nguồn tài sản, lịch sử thay đổi, người phụ trách và cách xin sửa.
10. **Rà soát định kỳ.** Theo lịch phù hợp với tần suất sản xuất, xem mẫu nào được dùng, nội dung nào lỗi, mẫu nào lỗi thời và nhân sự nào cần quyền. Thu hồi hoặc đánh dấu lưu trữ rõ ràng; không để mẫu cũ trông như bản mới.

## QA và bàn giao: kiểm tra cái gì?

QA không chỉ là hỏi “đẹp chưa?”. Hãy rà bốn lớp: **đúng nội dung** (tên, giá, đơn vị, ngày, điều kiện, liên hệ); **đúng hệ thống** (token, logo, kiểu chữ, thành phần); **đúng phương tiện** (tỷ lệ, vùng giao diện, kích thước, định dạng và crop theo thông số hiện hành); **đúng quy trình** (nguồn tài sản, quyền, trạng thái duyệt, phiên bản và tên tệp). Kiểm tra xem mẫu có chịu được nội dung dài hơn bình thường, giá nhiều chữ số, ảnh sáng/tối khác nhau và điện thoại màn hình nhỏ hay không.

Bàn giao cho người mới nên có một bài thực hành ngắn: tạo bản sao, thay tên sản phẩm và ảnh, giữ nguyên các trường không được sửa, gửi duyệt rồi lưu bản đã duyệt đúng chỗ. Nếu người mới cần người tạo mẫu đứng cạnh để hoàn tất, tài liệu hoặc cấu trúc đang thiếu. Bàn giao gồm: mục tiêu hệ thống, liên kết/vị trí nguồn chuẩn, danh sách token, hướng dẫn các mẫu, quyền và vai trò, quy tắc tên, lịch sử phiên bản, checklist QA, nguồn tư liệu và đầu mối hỗ trợ. Không bàn giao bằng một liên kết duy nhất mà không giải thích người nhận được làm gì.

## Bài tập thực hành và đáp án gợi ý

**Bài tập:** Một quán cà phê tại Đà Nẵng có 3 nhân viên luân phiên làm nội dung. Mỗi tuần có 8 bài đăng, 2 bài khuyến mãi và một thông báo sự kiện. Các bản hiện tại dùng 5 sắc nâu gần nhau; nhân viên thường sửa mẫu gốc và có hai tệp tên `final-khuyen-mai` ở hai nơi. Hãy đề xuất phạm vi hệ thống khởi đầu, cách phân quyền, cách đặt tên/phiên bản và một quy trình duyệt đủ nhẹ. Giải thích cách đo hiệu quả sau một tháng.

**Đáp án gợi ý:** Không bắt đầu bằng việc làm lại toàn bộ nhận diện. Kiểm kê khoảng hai tuần nội dung và chọn ba nhu cầu lặp lại: bài sản phẩm, khuyến mãi và sự kiện. Quản lý cùng người phụ trách thương hiệu chọn một bảng màu có tên rõ ràng, giữ lại màu chỉ khi có chức năng riêng; quy định 2–3 kiểu chữ có đủ dấu; dựng thành phần cho tiêu đề, giá, nhãn và CTA. Tạo 3 mẫu theo vị trí thực tế, cộng một trang hướng dẫn. Xác định một thư mục nguồn chuẩn, chuyển hai bản trùng vào lưu trữ với ghi chú “không dùng”, và đặt tên như `CafeSong_product_4x5_APPROVED_v1.0`. Quản lý là quản trị viên; một nhân viên được biên tập mẫu sau khi có đề xuất; cả ba nhân viên có thể sao chép mẫu và thay trường được đánh dấu. Giá, ngày, điều kiện và thông tin sự kiện cần người chịu trách nhiệm xác nhận; quản lý duyệt bản cuối. Với bài thường, có thể dùng một lần rà soát chéo; khuyến mãi/sự kiện cần người khác ngoài người soạn xác nhận thông tin then chốt. Ghi phiên bản và ngày, không sửa đè bản đã duyệt. Sau bốn tuần so sánh số lần sửa do sai giá/ngày, thời gian tìm mẫu, thời gian tạo từng loại nội dung và tỷ lệ mẫu được tái sử dụng; so việc tương tự, ghi cả số mẫu thử và các yếu tố khác. Nếu thời gian làm giảm nhưng lỗi tăng, hệ thống chưa thành công. Lấy phản hồi nhân viên về phần khó hiểu rồi sửa hướng dẫn, thay vì thêm nhiều quy tắc ngay lập tức.

## Lỗi thường gặp và cách khắc phục

- **Tạo quá nhiều token ngay ngày đầu:** bảng quy tắc dài nhưng ít ai nhớ. Chọn những quyết định lặp lại nhất; bổ sung khi có bằng chứng nhu cầu.
- **Nhầm màu token với lệnh mọi hình phải có cùng màu:** nội dung thiếu linh hoạt hoặc tương phản kém. Nêu vai trò màu và trường hợp ngoại lệ; kiểm tra khả năng đọc.
- **Mẫu được chỉnh trực tiếp bởi tất cả mọi người:** bản chuẩn thay đổi ngoài ý muốn. Tách bản gốc với bản dùng, giới hạn quyền nếu được, hoặc ghi quy tắc sao chép và rà soát định kỳ.
- **Có nhiều “bản gốc” cùng tồn tại:** nhân viên lấy nhầm mẫu cũ. Chọn một nguồn chuẩn, đánh dấu bản cũ và ghi hướng dẫn di chuyển.
- **Tên tệp chỉ ghi “final”:** không biết nội dung, phiên bản, trạng thái. Dùng mẫu tên cố định và lưu ngày/người duyệt ở nơi thích hợp.
- **Chỉ bàn giao thiết kế, không bàn giao quy trình:** người nhận không biết trường nào được sửa. Kèm hướng dẫn, vai trò, ví dụ hoàn chỉnh và bài thực hành.
- **QA chỉ kiểm màu sắc:** sai giá, thiếu điều kiện, crop hoặc liên kết vẫn lọt. Dùng checklist bốn lớp; yêu cầu chủ dữ kiện xác nhận thông tin của họ.
- **Đo thành công bằng số lượt thích:** không cho biết hệ thống có giúp sản xuất an toàn hơn không. Đo lỗi, thời gian, khả năng tìm/duyệt mẫu và phản hồi người dùng; kết quả kinh doanh cần phân tích riêng.
- **Thay đổi mẫu giữa chiến dịch mà không ghi lại:** người đăng dùng hai phiên bản khác nhau. Ghi ảnh hưởng, giữ bản dùng cho chiến dịch và lên lịch chuyển đổi.

## Checklist khởi chạy và bảo trì

- [ ] Có mục tiêu và phạm vi đủ nhỏ dựa trên công việc lặp lại.
- [ ] Token có tên, vai trò, ví dụ và người chịu trách nhiệm.
- [ ] Thành phần có quy tắc thay nội dung; biến thể có lý do sử dụng.
- [ ] Mẫu thử với nội dung ngắn/dài, hình khác nhau và thiết bị phù hợp.
- [ ] Có nguồn chuẩn duy nhất, quy ước tên và nơi lưu trữ bản cũ.
- [ ] Vai trò tạo, sửa mẫu, duyệt và phát hành được xác định.
- [ ] Thay đổi được ghi phiên bản, ngày, người thực hiện, lý do và ảnh hưởng.
- [ ] Tài sản có nguồn và được kiểm tra điều kiện sử dụng cho mục đích dự kiến.
- [ ] QA kiểm nội dung, hệ thống, phương tiện và quy trình.
- [ ] Người nhận đã thử tạo và bàn giao một bản hoàn chỉnh.
- [ ] Có cách thu thập phản hồi và rà quyền/mẫu lỗi thời.

## Mẫu biểu quản trị thư viện

| Trường | Nội dung điền |
|---|---|
| Tên hệ thống / thương hiệu | … |
| Mục tiêu và nhóm dùng | … |
| Nguồn chuẩn / ngày xác nhận | … |
| Người quản trị / người dự phòng | … |
| Token màu, chữ, khoảng cách | … |
| Danh sách thành phần / quy tắc sửa | … |
| Tên mẫu / kênh / tỷ lệ / trạng thái | … |
| Vai trò xem, dùng, sửa, duyệt, phát hành | … |
| Quy tắc phiên bản và nơi lưu bản cũ | … |
| Người xác nhận giá/ngày/điều kiện | … |
| Checklist QA / người ký duyệt | … |
| Lịch rà soát và kênh nhận đề xuất | … |

Một hệ thống thiết kế nhỏ thành công khi người mới tạo được nội dung đúng mà không cần đoán, còn người quản lý nhận ra sớm khi một mẫu cần thay đổi. Hãy giữ quy tắc vừa đủ, lưu rõ quyết định và sửa hệ thống theo vấn đề quan sát được. Khi công cụ hoặc nhóm thay đổi, kiểm tra lại khả năng chia sẻ, quyền và điều kiện sử dụng theo hướng dẫn chính thức hiện hành; không giả định tên tính năng, quyền truy cập hay điều khoản của công cụ luôn như cũ.
