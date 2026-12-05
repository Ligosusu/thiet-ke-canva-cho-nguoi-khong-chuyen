# Đo lường sáng tạo và AI có trách nhiệm

## Mục tiêu

Một mẫu quảng cáo đẹp chưa chắc giúp người xem hiểu đúng, nhớ thương hiệu hay thực hiện hành động mong muốn. Đo lường sáng tạo là cách kiểm tra có kỷ luật xem một lựa chọn hình ảnh hoặc thông điệp có liên quan tới mục tiêu hay không, đồng thời bảo vệ người xem và thương hiệu khỏi thông tin sai, trải nghiệm khó tiếp cận hoặc tài sản không rõ nguồn. Chương này hướng dẫn đặt giả thuyết, chỉ đổi một biến, xác định đối tượng, xác minh thông số kênh, đặt guardrail, ghi nhật ký thử nghiệm, thiết kế dễ tiếp cận và sử dụng AI tạo sinh có trách nhiệm. Không có một kích thước, chỉ số hay cách thử nào bảo đảm kết quả cho mọi doanh nghiệp.

Quy trình dưới đây là hướng dẫn thực hành, không phải tư vấn pháp lý. Điều khoản công cụ, khả năng AI, điều kiện cấp phép và quy định có thể thay đổi hoặc tùy trường hợp. Trước khi dùng công cụ tạo sinh, xem điều khoản chính thức hiện hành cho tài khoản và mục đích cụ thể; với câu hỏi quyền, dữ liệu cá nhân, quảng cáo hoặc rủi ro đáng kể, hỏi chuyên gia đủ năng lực. Không coi đầu ra do AI tạo là chính xác, độc quyền, an toàn hay được phép sử dụng chỉ vì công cụ đã tạo ra nó.

## Tư duy thử nghiệm: hỏi câu hẹp, đo điều có ý nghĩa

Bắt đầu từ mục tiêu kinh doanh hoặc truyền thông, rồi chọn hành vi gần mục tiêu nhất mà có thể quan sát. Mục tiêu có thể là khách hiểu giờ mở cửa, xem thực đơn, nhắn hỏi, đặt chỗ hoặc nhận ra một sản phẩm mới. Chỉ số phù hợp tùy kênh và khả năng đo: lượt xem có ý nghĩa, tỷ lệ nhấn, số cuộc trò chuyện đủ điều kiện, số đơn đã xác nhận, hay số người trả lời đúng một câu hỏi nhận biết. Lượt thích có thể là dấu hiệu phụ nhưng không tự chứng minh doanh thu hoặc hiệu quả.

Một giả thuyết tốt nói rõ **thay đổi nào**, **với ai**, **vì sao**, **so với phiên bản nào** và **thành công sẽ nhìn qua chỉ số gì**. Ví dụ: “Với người từng xem trang thực đơn của tiệm nhưng chưa đặt bàn, ảnh cận cảnh một món đặc trưng sẽ làm tăng tỷ lệ mở trang đặt chỗ so với ảnh toàn bàn, vì món ăn dễ nhận ra hơn; chỉ thay ảnh, giữ nguyên tiêu đề, CTA, đối tượng, ngân sách, vị trí và khoảng thời gian.” Đây là câu có thể bác bỏ bằng kết quả; “làm hình bắt mắt hơn để bán nhiều” thì chưa cụ thể.

### Vì sao chỉ nên thay một biến chính?

Nếu cùng lúc đổi ảnh, tiêu đề, màu, giá và đối tượng, kết quả khác đi không cho biết điều gì tạo khác biệt. Trong một lượt thử đơn giản, giữ mọi thứ có thể giữ ổn định và thay **một biến chính**: ảnh hero, tiêu đề, cách đặt giá, CTA, bố cục hoặc một cách diễn đạt. Đây không phải lời khẳng định rằng thử nhiều yếu tố luôn sai; thử đa biến đòi hỏi thiết kế thử nghiệm và lượng dữ liệu phù hợp hơn. Với nhóm nhỏ, tách từng câu hỏi thường giúp học được điều rõ ràng hơn.

Nếu nền tảng tự phân phối các mẫu không đều, người thấy chúng có thể khác nhau hoặc kết quả hiển thị không cùng điều kiện, đừng diễn giải chênh lệch như bằng chứng chắc chắn. Cố gắng giữ cùng đối tượng, vị trí, ngân sách, thời điểm, lời kêu gọi và điều kiện phục vụ. Khi không thể giữ, ghi rõ khác biệt. Không chạy những nội dung có thể gây hiểu nhầm chỉ để tăng tương tác. Đặt trước ngưỡng dừng, nhất là khi có nguy cơ tăng khiếu nại, chia sẻ sai, chi phí vượt mức hoặc phản ứng tiêu cực.

## Xác định đối tượng, kênh và chỉ số

“Đối tượng” không phải một nhãn mơ hồ như “mọi người ở Việt Nam”. Mô tả đủ để giải thích giả thuyết mà không gom người thành định kiến: khách mới hay khách quay lại, nhu cầu nào, bối cảnh xem, mức quen thuộc với sản phẩm, khu vực phục vụ thực tế và ngôn ngữ phù hợp. Chỉ dùng dữ liệu cần thiết, có cơ sở nội bộ phù hợp; không suy đoán thuộc tính nhạy cảm hoặc nhắm mục tiêu theo những đặc điểm khiến người xem bị tổn hại.

**Xác minh thông số kênh trước khi làm biến thể.** Ghi kênh và đúng vị trí hiển thị, tỷ lệ/khung hình, định dạng, dung lượng hoặc thời lượng nếu có, vùng giao diện phủ, giới hạn văn bản, yêu cầu âm thanh/chú thích và cách xem trước. Kiểm tra tài liệu chính thức hiện hành của nền tảng và màn hình xem trước ở thời điểm chuẩn bị; không sao chép thông số của chiến dịch cũ hoặc bài khác. Đối chiếu bằng thiết bị thực tế, vì hình có thể bị cắt, thu nhỏ, nén hoặc bị lớp giao diện che. Ghi ngày kiểm tra và liên kết/tên tài liệu để người sau có thể xác minh lại.

Chọn một **chỉ số chính** trước khi chạy, một hoặc hai chỉ số phụ, và **guardrails** (giới hạn bảo vệ). Ví dụ, chỉ số chính là số lượt đặt chỗ được xác nhận trên mỗi lượt xem trang; chỉ số phụ là tỷ lệ nhấn; guardrails gồm không có thông tin giá sai, số khiếu nại không vượt mức nhóm chấp nhận, chi tiêu không qua trần và không tăng phản hồi tiêu cực về thông điệp gây áp lực. Không đặt ngưỡng sau khi đã thấy kết quả chỉ để hợp thức hóa phiên bản mình thích.

## Ví dụ minh họa tại Việt Nam: tiệm bánh “Bếp Gạo”

Tình huống giả định: Bếp Gạo muốn tăng đơn đặt bánh bông lan vào cuối tuần qua một kênh xã hội. Chủ tiệm đang phục vụ tại hai phường lân cận; nhóm không muốn nhận đơn vượt công suất. Trong hai tuần trước đó, họ ghi nhận 80 đơn từ 2.400 lượt truy cập trang đặt bánh, tương đương khoảng 3,3% theo cách tính nội bộ. Đây là số minh họa, không phải mức chuẩn ngành. Nhóm đặt mục tiêu thử ảnh cận cảnh lát bánh so với ảnh hộp bánh, giữ nguyên tiêu đề, giá, điều kiện giao, CTA, kênh, khu vực phục vụ và lịch chạy.

| Hạng mục | Thiết lập minh họa | Vì sao ghi lại |
|---|---|---|
| Câu hỏi | Ảnh cận cảnh hay ảnh hộp rõ sản phẩm giúp người xem mở trang đặt bánh nhiều hơn? | Chỉ tập trung vào cách thể hiện ảnh |
| Biến duy nhất | Ảnh chính | Không đổi giá, tiêu đề, CTA, màu, đối tượng cùng lúc |
| Đối tượng | Người trong khu vực giao, đã quan tâm nội dung bánh; mô tả theo nhóm dùng nội bộ | Không nhắm rộng hơn năng lực phục vụ |
| Chỉ số chính | Lượt mở trang đặt bánh / lượt xem phù hợp | Gần với hành động đặt hơn lượt thích |
| Guardrails | Giá và hạn đặt đúng; đơn/ngày không vượt 18; chi tiêu tối đa 1.200.000 đồng | Giới hạn vận hành minh họa, cần chủ tiệm xác nhận |
| Kết quả mô phỏng | A: 1.050 lượt xem, 52 lượt mở trang; B: 1.080 lượt xem, 64 lượt mở trang | Chênh lệch cần diễn giải thận trọng; chưa đủ tự động kết luận nhân quả |

Tỷ lệ mô phỏng của A là 52/1.050, khoảng 5,0%; B là 64/1.080, khoảng 5,9%. B có tỷ lệ quan sát cao hơn trong lượt thử này, nhưng mẫu nhỏ, phân phối có thể không đồng đều và chất lượng người xem có thể khác. Nhóm nên xem thêm số đơn đã xác nhận, chi phí, hủy đơn, chất lượng khách, ngày trong tuần, tình trạng hết hàng và phản hồi. Nếu B tăng lượt mở trang nhưng không tăng đơn hoặc làm quá tải giao hàng, không gọi đó là chiến thắng. Kết luận hợp lý có thể chỉ là “đáng thử lại dưới điều kiện tương tự” hoặc “cần dữ liệu thêm”.

## Từng bước lập và thực hiện một lượt thử

1. **Chọn quyết định cần hỗ trợ.** Viết ra quyết định thực tế: dùng ảnh nào, thông điệp nào hoặc bố cục nào. Đừng thử chỉ vì muốn biết “mẫu nào đẹp hơn”; nếu kết quả không làm thay đổi hành động, câu hỏi chưa đủ hữu ích.
2. **Viết giả thuyết có thể kiểm tra.** Ghi đối tượng, một biến, lý do, phiên bản đối chứng, chỉ số chính và thời hạn/điều kiện. Đặt giả thuyết trước khi tạo mẫu để giảm việc chọn lời giải thích sau khi xem số liệu.
3. **Chốt dữ kiện và quyền dùng.** Xác nhận giá, ngày, địa chỉ giao, tuyên bố về sản phẩm và nguồn ảnh, font, nhạc, biểu tượng hoặc tư liệu. Xin phép người chịu trách nhiệm nội dung xác nhận dữ kiện; kiểm tra điều kiện sử dụng tư liệu theo hướng dẫn hiện hành và lưu ghi chú nguồn.
4. **Định nghĩa đối tượng và phạm vi phục vụ.** Chỉ chọn nhóm liên quan đến câu hỏi và nhóm có thể phục vụ. Không dùng thông tin nhạy cảm không cần thiết. Nếu nhóm tiếp cận được chỉ là tệp nhỏ hoặc khác nhau giữa hai phiên bản, đánh dấu giới hạn ngay trong kế hoạch.
5. **Kiểm tra kênh và định dạng.** Tìm thông số mới nhất cho đúng placement, thiết bị, loại nội dung và mục tiêu. Xác minh bằng hướng dẫn chính thức cùng màn hình xem trước; ghi ngày kiểm tra. Tạo mẫu đúng khung, thử crop, chữ, giao diện phủ, âm thanh, phụ đề và liên kết.
6. **Tạo hai phiên bản tương đương.** Giữ các yếu tố khác giống nhau; nếu một thay đổi kéo theo cần điều chỉnh để giữ nội dung dễ đọc, ghi đó là yếu tố kiểm soát/bất khả kháng. Tránh để phiên bản B có màu, độ sáng, chữ hoặc chất lượng ảnh tốt hơn ngoài biến đang thử.
7. **Duyệt khả năng tiếp cận và guardrails.** Xem tương phản, chữ nhỏ, thông tin không chỉ dựa vào màu, phụ đề, mô tả hình ảnh khi cần, ngôn ngữ đơn giản, nhấp được bằng công cụ hỗ trợ và đường dẫn hoạt động. Đặt trần ngân sách, khối lượng phục vụ, tiêu chí dừng và người có quyền dừng.
8. **Chạy thử theo kế hoạch.** Thực hiện trong cùng khoảng thời gian và điều kiện càng gần nhau càng tốt. Ghi biến động như ngày mưa, hết hàng, nghỉ lễ, sự cố kênh, đối thủ giảm giá hoặc thay đổi ngân sách. Nếu có sự cố làm so sánh vô nghĩa, tạm dừng hoặc đánh dấu lượt thử không hợp lệ.
9. **Ghi số liệu và bối cảnh.** Lưu dữ liệu thô cần thiết, ngày lấy, nguồn, cách tính, số lượng hiển thị/nhấp/chuyển đổi, chi phí, phản hồi và đơn bị hủy. Không chỉ ghi phần trăm; luôn ghi tử số và mẫu số để hiểu quy mô. Tránh thu thập quá mức dữ liệu cá nhân.
10. **Diễn giải đúng mức.** Trả lời: kết quả nào quan sát được, khác biệt nào có thể do yếu tố khác, guardrail có bị chạm không, mức độ chắc chắn ra sao và quyết định kế tiếp là gì. Một kết quả chưa rõ vẫn có giá trị nếu nêu giới hạn và câu hỏi tiếp theo.
11. **Lưu phiên bản và học hỏi.** Đặt tên tệp thử nghiệm, ghi ngày/kênh/biến thể và đánh dấu “thử nghiệm” thay vì “mẫu đã duyệt”. Chỉ đưa kết quả vào hệ thống thiết kế sau khi người có thẩm quyền duyệt; ghi cả điều gì không nên suy rộng.

## Thiết kế dễ tiếp cận là một guardrail

Khả năng tiếp cận không phải lớp trang trí sau cùng. Chữ trên ảnh cần đủ rõ khi xem ở điện thoại; tránh nhồi thông tin vào cỡ chữ nhỏ. Dùng tương phản phù hợp giữa chữ và nền, không dùng riêng màu để truyền tải trạng thái như “còn hàng” hoặc “hết”. Nếu đặt chữ lên ảnh, thêm vùng nền hoặc bố trí lại khi độ tương phản thay đổi. Kiểm tra dấu tiếng Việt, kiểu chữ, dòng dài, chữ in hoa và ký hiệu giá. Nội dung video có lời nói nên có phụ đề hoặc cách tiếp cận tương đương khi phù hợp; không che phụ đề bằng giao diện nền tảng.

Viết thay thế cho các câu sáo rỗng như “ai cũng cần” bằng thông tin cụ thể và dễ hiểu. Tránh nhấp nháy mạnh, chuyển động gây khó chịu hoặc thời gian đọc quá ngắn cho thông tin quan trọng. CTA phải mô tả hành động (“Xem thực đơn”, “Nhắn để hỏi giờ giao”) chứ không chỉ tạo áp lực. Đừng mô phỏng nút, thông báo hệ thống hay lời chứng thực khiến người xem tưởng đó là thật nếu không phải. Khi dùng hình người, tránh định kiến về ngoại hình, nghề nghiệp hoặc nhóm tuổi; nhờ người phù hợp rà soát cách thể hiện nếu nội dung có nguy cơ gây tổn thương.

## AI tạo sinh có trách nhiệm trong quy trình sáng tạo

AI có thể hỗ trợ phác thảo tiêu đề, biến thể bố cục, nền minh họa, mô tả alt, hoặc danh sách câu hỏi kiểm tra. Nó cũng có thể bịa dữ kiện, làm sai logo/chữ, thay đổi hình dáng sản phẩm, tạo bàn tay/khuôn mặt bất thường, phản ánh định kiến hoặc cho ra nội dung giống tài sản có sẵn. Xem AI như công cụ đề xuất, không phải nguồn xác nhận.

Trước khi nhập nội dung, kiểm tra xem có dữ liệu khách hàng, hình ảnh nhận dạng, bí mật kinh doanh, hợp đồng, số điện thoại riêng hoặc thông tin chưa được phép chia sẻ không. Nếu không chắc điều khoản xử lý dữ liệu cho phép, không tải lên; thay bằng ví dụ giả lập hoặc nội dung đã được phép dùng. Ghi công cụ và phiên bản nếu biết, người tạo lệnh, ngày tạo, phần nào do AI sinh và những chỉnh sửa của con người. Lưu nguồn của ảnh tham chiếu, font, nhạc, mẫu hoặc dữ liệu đầu vào; không gắn nhãn “tự tạo” nếu thực tế dựa vào tài sản bên ngoài.

Với hình ảnh sản phẩm hoặc thương hiệu, so sánh đầu ra với hàng thật: màu, kích thước tương đối, nhãn, bao bì, số lượng, nguyên liệu, hình dạng và đặc điểm an toàn. Không để AI tự đặt giá, thành phần, công dụng, chứng nhận, kết quả, lời đánh giá khách hàng, thông tin sức khỏe hoặc điều kiện bán. Nếu cần mô tả lợi ích, dùng dữ kiện đã được người có trách nhiệm xác nhận. Không tạo lời chứng thực giả hoặc dùng mặt/giọng người thật như thể họ đã ủng hộ sản phẩm. Nếu có người thật hoặc dữ liệu nhận dạng, cần cân nhắc sự đồng ý và xử lý phù hợp; hỏi chuyên gia khi chưa rõ.

Bản quyền, quyền hình ảnh, dữ liệu và điều kiện dùng là các chủ đề có thể phụ thuộc hoàn cảnh và điều khoản hiện hành; chương này không đưa ra kết luận pháp lý. Kiểm tra điều khoản chính thức của công cụ và nguồn tài sản đối với đúng mục đích, thị trường, hình thức xuất bản, quyền chỉnh sửa và sử dụng thương mại nếu liên quan. Đừng suy luận rằng AI tạo ra hình là chắc chắn không có quyền của bên khác, hay một tài khoản/công cụ luôn cho phép mọi kiểu sử dụng. Với rủi ro cao, tài sản quan trọng hoặc tranh chấp tiềm tàng, xin tư vấn người có chuyên môn. Nếu không thể xác minh nguồn hoặc độ chính xác, không dùng nội dung đó để đại diện sản phẩm.

## Bài tập và lời giải mẫu

**Bài tập:** Một tiệm mỹ phẩm thủ công ở Cần Thơ muốn thử hai quảng cáo cho xà phòng. Nhân viên đề nghị A là ảnh bánh xà phòng chụp thật với dòng “làm sạch dịu nhẹ”; B là ảnh AI tạo, thêm lá và bọt, kèm câu “trị mụn sau 3 ngày”. A dùng giá cũ, B dùng mức giảm 20%. Hãy thiết kế lại phép thử, nêu biến duy nhất, chỉ số, guardrails, kiểm tra thông số kênh và bước xử lý AI.

**Lời giải mẫu:** Không chạy hai mẫu hiện tại như một phép thử so sánh: ảnh, tuyên bố, giá và ưu đãi đều khác, còn tuyên bố của B chưa có xác nhận. Tạm giữ thông điệp điều trị cho đến khi người phụ trách xác minh căn cứ và người có chuyên môn rà soát yêu cầu áp dụng; chương này không đánh giá tính hợp pháp của tuyên bố. Chọn một câu hỏi hẹp, ví dụ “Ảnh chụp sản phẩm thật hay ảnh AI tạo bối cảnh thiên nhiên giúp khách mở trang sản phẩm nhiều hơn?” Nếu quyết định thử, chỉ đổi hình nền/bối cảnh: dùng cùng ảnh sản phẩm thật ở cùng kích thước, giữ nguyên tên, giá đã xác nhận, lời mô tả đã duyệt, CTA, đối tượng, kênh, ngân sách và thời gian. Nếu AI làm biến dạng sản phẩm hoặc nhãn, loại ảnh đó. Chọn chỉ số chính là lượt mở trang sản phẩm trên mỗi lượt xem đủ điều kiện; chỉ số phụ là đơn đã xác nhận và chi phí; guardrails gồm không có thông tin chưa duyệt, ngân sách trần, không vượt năng lực giao, số phản hồi tiêu cực/khiếu nại và kiểm tra sản phẩm không sai thực tế. Xác minh thông số hiện hành của đúng vị trí đăng/quảng cáo qua tài liệu chính thức và preview; lưu ngày kiểm tra, tỷ lệ, vùng giao diện, loại tệp và cách xem crop. Kiểm tra tương phản, cỡ chữ, cách mô tả hình và nội dung không dựa vào màu. Với AI, không nhập thông tin khách; lưu công cụ, ngày, lệnh, nguồn đầu vào và ghi nhận phần chỉnh sửa; kiểm tra điều khoản hiện hành và xin tư vấn chuyên môn nếu quyền hoặc dữ liệu chưa rõ. Nếu không thể làm hai mẫu tương đương, không tuyên bố đây là thử nghiệm một biến; ghi rõ là so sánh thăm dò. Kết quả chỉ định hướng, không chứng minh hình AI luôn tốt hơn ảnh thật.

## Lỗi thường gặp và cách sửa

- **Giả thuyết quá rộng:** “Mẫu nào bán tốt hơn?” Sửa thành câu hỏi có nhóm, một biến, hành động, so sánh và chỉ số.
- **Đổi nhiều thứ cùng lúc:** không biết lý do kết quả khác. Tách thành nhiều lượt, mỗi lượt một biến chính; nếu không thể, gọi là so sánh tổng thể và ghi giới hạn.
- **Chọn chỉ số dễ nhưng xa mục tiêu:** lượt xem hoặc lượt thích tăng nhưng đơn không đổi. Chọn hành vi gần mục tiêu; nếu không đo được, ghi rõ đó là tín hiệu trung gian.
- **So sánh hai nhóm/khung giờ không tương đồng:** kết quả bị ảnh hưởng bởi thời tiết, ngày trả lương, vị trí hoặc phân phối. Ghép điều kiện tốt nhất có thể và ghi những khác biệt còn lại.
- **Thay đổi ngân sách hoặc đối tượng giữa lượt chạy:** không thể diễn giải công bằng. Khóa biến liên quan hoặc coi lượt chạy là hai chiến dịch khác nhau.
- **Bỏ qua guardrail:** mẫu tăng lượt nhấp nhưng quá tải, có khiếu nại hoặc sai thông tin. Đặt ngưỡng dừng và người chịu trách nhiệm trước khi chạy.
- **Lấy thông số kênh từ bài cũ:** crop hoặc giao diện mới che nội dung. Xác minh hướng dẫn hiện hành và xem trước trước mỗi lần xuất bản quan trọng.
- **Dùng AI như sự thật:** hình sai bao bì, công dụng hoặc thành phần. Đối chiếu với tài sản thật; người có trách nhiệm xác nhận mọi dữ kiện.
- **Nhập dữ liệu riêng tư vào công cụ mà chưa kiểm tra:** có thể tạo rủi ro dữ liệu. Dùng nội dung giả lập/đã được phép và đọc điều khoản hiện hành; hỏi chuyên gia khi cần.
- **Tin rằng đầu ra AI tự động có quyền sử dụng phù hợp:** bỏ qua nguồn, giới hạn và quyền của người khác. Lưu provenance, kiểm tra điều khoản, xin lời khuyên đủ năng lực nếu chưa rõ; không dùng khi không thể xác minh.
- **Chỉ báo cáo phần trăm:** 5% trên 20 lượt và 5% trên 20.000 lượt không có cùng mức thông tin. Ghi tử số, mẫu số, thời gian, chi phí và chất lượng chuyển đổi.
- **Tuyên bố “phiên bản thắng” từ một lần thử nhỏ:** quá tự tin. Gọi là tín hiệu sơ bộ, lặp lại khi có thể và tránh suy rộng ra mọi người/kênh.

## Checklist trước, trong và sau thử nghiệm

- [ ] Câu hỏi hỗ trợ một quyết định thực tế; giả thuyết có thể kiểm tra.
- [ ] Đã chọn một biến chính và xác định phiên bản đối chứng.
- [ ] Đối tượng mô tả cụ thể, liên quan, có thể phục vụ và không dùng dữ liệu thừa.
- [ ] Giá, tuyên bố, ngày, CTA, đường dẫn và điều kiện đã được người phụ trách xác nhận.
- [ ] Đã xác minh thông số hiện hành đúng kênh/vị trí; ghi ngày và nguồn.
- [ ] Đã kiểm tra crop, preview, thiết bị, phụ đề, tương phản và khả năng đọc.
- [ ] Có chỉ số chính, chỉ số phụ, tử số/mẫu số và guardrails đặt trước.
- [ ] Có ngân sách, thời hạn, trần năng lực và người được quyền dừng.
- [ ] Tài sản có nguồn; dữ liệu AI đầu vào không chứa thông tin chưa được phép.
- [ ] Đã kiểm tra điều khoản chính thức hiện hành và rủi ro quyền/dữ liệu phù hợp; có tư vấn chuyên môn khi cần.
- [ ] Nhật ký ghi kết quả, bối cảnh, ngoại lệ, giới hạn và quyết định tiếp theo.
- [ ] Không đưa kết quả thử nghiệm thành lời khẳng định phổ quát hoặc dữ kiện sản phẩm chưa xác minh.

## Mẫu nhật ký creative test

| Trường | Nội dung điền |
|---|---|
| Mã thử / người phụ trách / ngày | … |
| Quyết định cần hỗ trợ | … |
| Giả thuyết và lý do | … |
| Đối tượng / khu vực phục vụ / cách chọn | … |
| Kênh, placement, thông số và ngày xác minh | … |
| Biến duy nhất / phần được giữ cố định | … |
| Phiên bản A / B / tên tệp / nguồn tư liệu | … |
| Chỉ số chính / chỉ số phụ / công thức | … |
| Guardrails / trần ngân sách / ngưỡng dừng | … |
| Ngày chạy / điều kiện / sự cố bất thường | … |
| A: số hiển thị, nhấp, chuyển đổi, chi phí | … |
| B: số hiển thị, nhấp, chuyển đổi, chi phí | … |
| Hủy, phản hồi, khiếu nại, chất lượng đơn | … |
| Kết quả quan sát / giới hạn / độ tin cậy | … |
| Quyết định: giữ, bỏ, thử lại, kiểm tra thêm | … |
| Người duyệt / ngày lưu / vị trí hồ sơ | … |

## Mẫu ghi nhận AI và nguồn tư liệu

| Trường | Nội dung điền |
|---|---|
| Công cụ / mô hình (nếu biết) / ngày | … |
| Mục đích sử dụng AI | … |
| Dữ liệu hoặc tư liệu đầu vào và nguồn | … |
| Xác nhận dữ liệu đầu vào được phép dùng | … |
| Mô tả lệnh ở mức cần thiết, không lưu bí mật | … |
| Phần do AI tạo / phần người sửa hoặc kiểm chứng | … |
| Kiểm tra thương hiệu, sản phẩm, người và sự kiện | … |
| Kiểm tra điều khoản hiện hành / người kiểm tra | … |
| Nguồn ảnh, font, nhạc, biểu tượng và ghi chú | … |
| Rủi ro còn lại / chuyên gia cần hỏi | … |
| Quyết định dùng / không dùng / ngày duyệt | … |

Đo lường sáng tạo tốt không phải tìm một mẫu “thắng mãi mãi”, mà là giảm đoán mò và tránh rủi ro khi học từ phản hồi thật. Hãy bắt đầu bằng câu hỏi nhỏ, thay một biến, ghi đủ ngữ cảnh và tôn trọng giới hạn dữ liệu. Khi kênh, công cụ AI, điều khoản hoặc mục tiêu thay đổi, kiểm tra lại nguồn chính thức hiện hành; nếu câu hỏi về quyền hay quy định vượt quá năng lực của nhóm, dừng lại và xin tư vấn đủ chuyên môn thay vì đoán.
