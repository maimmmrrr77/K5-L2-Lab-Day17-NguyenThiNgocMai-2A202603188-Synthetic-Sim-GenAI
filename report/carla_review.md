# Report review lô ảnh CARLA

Kịch bản S-01 được mô tả trong [SCENARIO.md](../SCENARIO.md). Mỗi mục có ảnh RGB và ảnh phủ [nhãn mô phỏng](../labels_carla/README.md).

Đánh giá dựa trên 30/120 ảnh được chọn sẵn. Mỗi ảnh RGB 960 × 540 được đối chiếu với overlay, mask và [objects.json](../labels_carla/objects.json). Visibility là tỷ lệ pixel nhìn thấy theo nhãn mô phỏng. Độ tối và dấu hiệu mưa được nhận xét qua ảnh. Các mức thời tiết, khoảng cách xe, thông số lắp camera và mật độ toàn bản đồ cần log mô phỏng để xác nhận. Qua đối chiếu trực quan, chưa thấy người, xe con hoặc xe buýt nào đủ rõ mà thiếu nhãn. Box và số pixel nhìn thấy trong JSON đều khớp mask instance, và mask lớp khớp lớp của từng instance.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời tối và mặt đường có vệt phản sáng, nhưng khó thấy hạt mưa. Người đi bộ ở nửa phải, hiện trọn người trước xe buýt. Hướng xe buýt đúng yêu cầu, nhưng xe chắn cả hai làn ở giữa đoạn đường nên trông gượng.
- Nhận xét nhãn: Box và mask bám thân xe, bánh và dáng người. Hai nhãn đủ rõ để giữ.
- Cần cải thiện kịch bản: Đặt điểm xe buýt cắt ngang tại một giao lộ và cho người đi bộ xuất hiện từ mép xe trước khi qua nửa đường.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Vị trí đặt xe chồng lên cây trên vỉa hè. Người đi bộ ở gần đầu xe vẫn nhìn rõ.
- Nhận xét nhãn: Mask xe loại đúng vùng tán cây che, box bao phần còn thấy, mask người đã đúng.
- Cần cải thiện kịch bản: Dịch vị trí xe buýt cắt ngang ra khỏi vỉa hè. Lấy thêm một ảnh khi người đi bộ mới lộ đầu và vai cạnh đầu xe.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Mưa khó nhận ra. Xe buýt chắn ngang ở khoảng trống rộng. Người hiện toàn thân.
- Nhận xét nhãn: Box xe và người ôm sát các phần nhìn thấy.
- Cần cải thiện kịch bản: Dời điểm bắt đầu của người sang phía bên kia xe buýt. Lưu ba khung cách nhau khoảng 0,3 giây trong lúc người ló ra.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đường có vệt nước. Thân cây che phía trái xe buýt, vị trí đặt xe buýt chồng lên vỉa hè, người hiện rõ sát mép vỉa hè trái và xe con thấy riêng phía phải.
- Nhận xét nhãn: Mask xe buýt dừng ở mép thân cây, visibility 92,6%. Người và xe con đều có visibility 100%.
- Cần cải thiện kịch bản: Dịch lộ trình người thêm khoảng 1 m về phía lòng đường, chụp lúc rời vỉa hè, dịch vị trí xe buýt ra khỏi vỉa hè.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Mặt đường có ánh bóng nhẹ, khó thấy mưa. Người hiện rõ. 
- Nhận xét nhãn: Mask và box xe buýt, người bám đúng phần thấy được. "car #4" chỉ lộ một dải mỏng dưới thân xe buýt, box 77 × 5 px và visibility 1,2%. Lọc nhãn xe này khỏi tập huấn luyện chính. Sót box xe phía bên phải xe buýt.
- Cần cải thiện kịch bản: Dời điểm xe buýt cắt ngang xa camera hơn khoảng 2 m và dịch xe con sang làn kế bên để thấy rõ ít nhất nửa thân.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Trời tối và mặt đường chỉ phản sáng nhẹ, không thấy rõ mưa. Xe buýt vắt ngang đoạn cong, người hiện trọn ở nửa phải trước bánh xe. Ảnh đúng bố cục chính S-01.
- Nhận xét nhãn: Box và mask xe buýt bám thân cùng bánh xe. Box người bao cả chân phía trước, visibility 100%. Giữ hai nhãn.
- Cần cải thiện kịch bản: Đặt quỹ đạo xe buýt bám theo lối rẽ tại khúc cong.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Trời tối, mặt đường có vệt phản sáng đỏ nhạt. Người đứng rõ giữa khung trước xe buýt, một xe con ở rìa trái và một phần xe con khác lộ dưới gầm. Bố cục có đủ ba lớp nhưng người chưa bị che như tình huống khó của S-01.
- Nhận xét nhãn: Mask xe buýt và người tách nhau rõ. "car #12" chạm biên trái, box dừng đúng mép ảnh. "car #7" chỉ lộ dưới gầm với 18,3%, nên giữ làm ca khó.
- Cần cải thiện kịch bản: Dịch quỹ đạo xe ở biên trái vào trong khung khoảng nửa bề rộng làn để thu thêm một ảnh thấy trọn xe trong cùng bối cảnh.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Xe buýt chắn làn, người bên trái vẫn hiện rõ. mặt đường dưới hầm nhưng vẫn bị ướt.
- Nhận xét nhãn: Mask và box bám thân xe buýt và người. "car #2" gần bánh trái chỉ còn box 38 × 9 px với visibility 3,1%, nên lọc khỏi tập chính.
- Cần cải thiện kịch bản: Lưu thêm khung ngay ngoài cửa hầm khi xe còn nằm ngang và người đang bước ra để thấy mưa cùng sự chuyển tiếp ánh sáng.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Người đi trước nửa phải của xe buýt, đường gần như trống và vệt ướt nhẹ.
- Nhận xét nhãn: Box xe buýt bao sát thân và hai bánh, mask người tách rõ khỏi thân xe. Người hiện 100%. Giữ cả hai.
- Cần cải thiện kịch bản: Bổ sung lượt mưa 60 bên cạnh mức 42 của S-01 ở đoạn này và tăng độ ướt mặt đường để thấy phản xạ rõ hơn cạnh dãy nhà.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Trời tối, vệt sáng mặt đường nhẹ. Người hiện đủ dáng ngay trước bánh phía trái của xe buýt. Ảnh giữ được bố cục S-01 nhưng đường cong trống, chưa thấy xe con hay người thứ hai.
- Nhận xét nhãn: Dù box người và xe buýt giao nhau, mask vẫn tách đúng dáng người khỏi vùng bánh xe.
- Cần cải thiện kịch bản: Cho một xe con đi vào khúc cong ở làn đối diện và lưu ảnh khi xe con lộ rõ ở bên phải xe buýt.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đèn đường tạo mảng bóng ướt ở tiền cảnh. Xe buýt chắn ngang đoạn thẳng cạnh tường gạch, người hiện rõ ở nửa phải. Đúng bố cục chính S-01, nhưng xung quanh trống và dấu hiệu mưa chủ yếu là phản sáng.
- Nhận xét nhãn: Box và mask người bao đủ đầu, thân và chân. Xe buýt hầu như nguyên hình.
- Cần cải thiện kịch bản: Thêm một người đi bộ ở phía sau đuôi xe và lấy một khung chỉ lộ phần đầu và vai cạnh mép xe.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Ánh đèn phản trên mặt đường giữa các tòa nhà. Xe buýt choán nhiều khung, người đi qua sát vùng bánh phía trái và thấy rõ cả chân. Khớp phần người băng qua của S-01, nhưng góc chụp vẫn giống nhiều ảnh cùng lô.
- Nhận xét nhãn: Box mask người đã tách khỏi bánh xe phía sau. Xe buýt có visibility 97,8%. Giữ cả hai.
- Cần cải thiện kịch bản: Chụp thêm ở khoảng cách camera: xe buýt 12 m tại cùng vị trí để giảm tỷ lệ xe buýt chiếm khung và giữ thêm nền giao thông.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đèn hắt thành mảng trắng lớn trên tường phải, đường có phản sáng nhẹ. Người hiện rõ giữa khung, trước nửa phải của xe buýt chắn ngang. Hai xe con chỉ lộ phần nhỏ ở phía trái.
- Nhận xét nhãn: Box và mask người, xe buýt khớp phần thấy được. Giữ car #17 lộ ở đầu trái làm ca khó, lọc car #2 khỏi tập chính.
- Cần cải thiện kịch bản: Dịch điểm cắt của xe buýt cách tường phải thêm khoảng 1 m và đưa một xe con tiến thêm nửa thân xe để rõ lớp car hơn.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Cạnh dãy đèn trên tường, mặt đường có vệt bóng và xe con đỏ xuất hiện ở rìa phải. Người đi trước nửa trái thân xe buýt và hiện rõ. Xe con chạm biên và người chưa có pha bị che.
- Nhận xét nhãn: Mask xe con bám phần thấy được đến biên phải. Box và mask người, xe buýt đều rõ. Giữ cả ba.
- Cần cải thiện kịch bản: Dời xe con khoảng 1 m về phía giữa khung tại thời điểm chụp để lấy thêm một ảnh thấy rõ toàn thân xe.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Trời tối, nền đường dưới đèn có phản sáng, mưa khó thấy. Người ở rất gần đầu xe buýt bên phải nhưng hiện gần trọn. Xe buýt ngăn tầm nhìn trước tường đá.
- Nhận xét nhãn: Mask xe buýt và người không lẫn dù hai box giao nhau ở góc phải. Giữ cả hai.
- Cần cải thiện kịch bản: Lưu thêm khung trước đó khoảng 0,5 giây, với đường đi của người bắt đầu sau đầu xe để camera thấy quá trình người đi từ khuất đến lộ.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đèn chiếu rõ vệt sáng dưới xe buýt. Người chính ở gần bánh trước, còn người áo xanh đứng bên phải sát vỉa hè.
- Nhận xét nhãn: Hai box và hai mask person tách biệt. Giữ cả hai người và xe buýt.
- Cần cải thiện kịch bản: Chuyển người áo xanh ra phía sau đầu xe buýt, chụp thêm một khung khi người mới lộ khoảng nửa thân bên phải.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Mặt đường có hắt sáng ở tiền cảnh. Người đi bộ nằm bên trái vạch vàng, trước bánh trái của xe buýt và hiện trọn người. Ảnh khớp bố cục S-01 nhưng đường vắng và hạt mưa khó nhận ra.
- Nhận xét nhãn: Mask người tách rõ khỏi vùng bánh xe. Box và mask xe buýt bao đúng phần nhìn thấy.
- Cần cải thiện kịch bản: Đảo hướng băng qua của người ở một lượt chạy, cho xuất phát từ phía đối diện để thêm ca đi từ bên phải sang trái.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt chiếm nhiều khung. Người hiện rõ ở nửa phải. Khớp bố cục S-01 trong ánh sáng yếu nhưng thiếu xe con nhìn rõ.
- Nhận xét nhãn: Box và mask bám phần thân và bánh nhìn thấy. Giữ hai nhãn.
- Cần cải thiện kịch bản: Bố trí một xe con cách xe buýt khoảng 4 m ở làn rẽ để có thêm khung xe con hiện rõ cạnh xe buýt.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Bối cảnh giao lộ chập tối. Xe buýt chắn ngang và người ở gần giữa khung. S-01 đúng về bố cục nhưng các làn còn lại vắng.
- Nhận xét nhãn: Box người hẹp, phù hợp dáng nghiêng. Mask người và xe buýt khớp hình. Giữ nhãn người.
- Cần cải thiện kịch bản: Đặt một xe con dừng trước vạch đỏ ở làn cạnh bên và lưu ảnh sớm hơn khi người vừa bước khỏi mép đường.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới kết cấu cầu, người hiện rõ trước bánh bên phải. Xe buýt chắn ngang, mặt đường có vệt bóng sáng, nhưng mái che khiến dấu hiệu mưa khó thấy. Ảnh hợp bố cục S-01 ở một vị trí có mái che.
- Nhận xét nhãn: Mask vẫn phân biệt được chân người và bánh xe dù hai đối tượng sát nhau. Box bao đúng vùng thấy.
- Cần cải thiện kịch bản: Dịch vị trí lấy ảnh đến sát mép cầu để tiền cảnh còn ánh sáng dưới cầu và phía ngoài thấy được mưa.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Đèn pha xe con bên trái tạo vệt sáng trên đường ướt. Xe đó lộ một phần đầu cạnh xe buýt chắn ngang, còn người đi bộ đứng rõ trước thân xe buýt. Ảnh đủ ba lớp S-01 và có chói sáng nhưng người vẫn nhìn rõ.
- Nhận xét nhãn: Box và mask đúng theo phần đầu xe con nhìn thấy. Giữ xe này làm ca che khuất một phần. Lọc car #2 khỏi tập chính.
- Cần cải thiện kịch bản: Lưu cặp khung ở hai mức đèn pha và cho xe con tiến thêm khoảng nửa thân để đo ảnh hưởng của chói sáng khi xe lộ rõ hơn.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm, trụ bên trái che phần đuôi xe buýt. Đèn tường phải chiếu rõ mặt đường, còn người đứng trước nửa phải xe và thấy đủ dáng. Đây là ca xe buýt bị che trong bố cục S-01, dấu hiệu mưa khó nhận ra.
- Nhận xét nhãn: Mask xe dừng theo biên cột. Box và mask người khớp. Giữ cả hai.
- Cần cải thiện kịch bản: Dịch vị trí camera dọc làn thêm khoảng 1 m ở một lần chụp để thu thêm góc trụ che ít đuôi xe hơn.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Ánh sáng dưới cầu khá đều, đường bóng nhẹ. Người ở giữa làn và hiện rõ trước xe buýt lớn chắn ngang. Bố cục hợp S-01, nhưng không gian có mái che và đường vắng làm hiệu ứng đêm mưa yếu.
- Nhận xét nhãn: Box xe buýt và người ôm sát phần thấy được. Mask người tách khỏi thân xe.
- Cần cải thiện kịch bản: Thêm một lượt ngoài mái cầu với mưa 60 và cho xe buýt cắt chéo khoảng 70° để đa dạng cảnh ướt và hướng xe.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Trụ hầm che giữa xe buýt thành hai mảng. Người trước vùng tối của trụ rất khó nhận ra bằng mắt, dù vẫn thấy toàn bộ theo mask. Bố cục có xe chắn ngang như S-01, nhưng ca khó ở đây đến từ bóng tối và trụ che xe.
- Nhận xét nhãn: Mask xe chừa đúng vùng cột, box hợp lệ vì bao cả hai phần xe còn thấy. Người có visibility 100% nhưng tương phản thấp. Giữ cả hai làm ca khó.
- Cần cải thiện kịch bản: Dịch điểm băng qua khoảng 1 m từ vùng tối của cột về phía vệt đèn và lưu cả hai khung để so sánh độ dễ nhận ra người.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Vạch sang đường rõ trên nền tối và ướt. Người ở gần đầu xe buýt, lộ toàn thân, còn xe con đỏ lộ ở bên phải. Cảnh hợp S-01 về đêm và vị trí băng qua, nhưng chưa có pha người xuất hiện từ sau xe.
- Nhận xét nhãn: Mask người bám được dáng tối. Giữ car #6, lọc car #2 khỏi tập chính.
- Cần cải thiện kịch bản: Canh đúng mép vạch sang đường để người khởi hành sau đầu xe buýt và lưu khung khi vừa lộ vai, trước khi ra trọn người.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đèn vàng dưới cầu làm thân xe buýt và người giữa khung khá rõ. Đường bóng nhẹ, còn xe con ở xa bên trái chỉ là một đốm. Ánh sáng dưới mái lấn át dấu hiệu mưa.
- Nhận xét nhãn: Box và mask xe buýt, người khớp ảnh. Car #4 có box chỉ 9 × 4 px, quá nhỏ để phân biệt bằng mắt. Lọc khỏi tập chính theo kích thước.
- Cần cải thiện kịch bản: Chụp thêm khi xe con đi gần thêm một đoạn, sao cho chiều cao box đạt khoảng 20 px và vẫn nằm ngoài vùng xe buýt che.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Vách tối ở bên trái che một phần đuôi xe buýt. Người sát mép vách gần như chìm vào bóng, nền đường có vệt phản sáng rõ.
- Nhận xét nhãn: Mask xe buýt bám phần lộ bên phải vách. Giữ ảnh làm mẫu người khó thấy trong vùng tối.
- Cần cải thiện kịch bản: Cho người đi thêm khoảng 1 m về bên phải và lưu một khung khi dáng người vừa vào vệt sáng, bên cạnh khung hiện tại.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đèn chiếu sáng mặt đường giữa các khối nhà. Người chính bước gần đầu xe buýt, người thứ hai đứng xa ở mép phải.
- Nhận xét nhãn: Hai mask và hai box người tách rõ. Giữ cả hai nhãn người và nhãn xe buýt.
- Cần cải thiện kịch bản: Cho người thứ hai đi qua phía sau xe buýt và lưu một khung chỉ lộ khoảng nửa thân cạnh đầu xe, cùng lúc người chính băng qua.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Mặt đường sáng dưới đèn ở ngã giao, trời tối, người hiện rõ bên trái thân xe buýt. Đầu xe buýt nằm sát cột bên phải. Bố cục đúng phần xe chắn ngang của S-01 nhưng vị trí xe gần cột trông gượng.
- Nhận xét nhãn: Box xe buýt sát phần thấy được và mask không tô cột. Mask người tách khỏi thân xe. Giữ cả hai.
- Cần cải thiện kịch bản: Lùi điểm đầu xe buýt khỏi cột khoảng 1 m và bố trí xe cắt ngang qua nút giao để giảm cảm giác xe lao sát vỉa hè.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đèn tạo đốm sáng mạnh trên tường phải và nền ướt. Người đi bộ hiện rõ gần bánh trước xe buýt, xe con gần như bị khuất dưới phần trái thân xe. Lượng xe nhận ra được trong ảnh còn thấp.
- Nhận xét nhãn: Box và mask người, xe buýt bám hình. Car #2 chỉ có visibility 9,4%. Giữ nhãn gốc và lọc khỏi tập chính.
- Cần cải thiện kịch bản: Dịch xe con khoảng nửa làn về bên trái để lộ phần đầu xe. Lấy thêm một khung cùng thời điểm với góc chiếu bớt trực diện vào tường.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất

  1. Che khuất người đi bộ quá ít. Người chính hiện 99,9–100% trong 30/30 ảnh. Chỉ hai ảnh có thêm người thứ hai nhìn thấy, và cả hai người phụ đều hiện ít nhất 99,9%. Xe buýt chủ yếu chắn phần đường phía sau, trong khi người chính đã ở trước thân xe.
  2. Cảnh tối và mặt đường có phản sáng, nhưng mưa khó nhận ra. Đèn đường, đèn hầm và đèn pha tạo khác biệt về độ sáng. Các cảnh trong hầm hoặc dưới cầu chủ yếu cho thấy đường bóng và bóng đổ, nên dấu hiệu mưa trên ảnh RGB còn yếu.
  3. Giao thông nhìn thấy thưa và bố cục lặp. 18/30 ảnh chỉ có xe buýt và người chính nhìn thấy. Xe con có box xuất hiện trong 10/30 ảnh, với 6/14 nhãn xe con có visibility dưới 10%. Phông nền thay đổi giữa giao lộ, khúc cua, đường có tường chắn và hầm, nhưng xe buýt thường nằm ngang chiếm phần lớn khung, còn người chính có ngoại hình tương tự giữa các ảnh.

- Tình huống còn thiếu: Chuỗi người đi bộ bị xe buýt che rồi lộ dần ở đầu hoặc đuôi xe, người thứ hai bị che một phần, cảnh mưa rõ ở ngoài trời, và nhiều xe con cùng nhìn thấy trong khung. Cần thêm người với vóc dáng và trang phục khác nhau, hai hướng băng qua và các góc xe buýt cắt ngang khác nhau.

- Đề xuất kịch bản cho lần chạy sau: Chạy lại trên Town03 với camera theo S-01 và dùng seed 1729 làm mốc. Đặt điểm cắt ngang ở giao lộ hoặc gần vạch sang đường, thử khoảng cách xe buýt 10 và 12 m cùng các góc 60°, 75° và 90° so với trục đường. Cho người bắt đầu phía sau xe buýt và lấy riêng các pha khuất hoàn toàn, lộ dưới nửa thân, lộ hơn nửa thân và lộ toàn thân. Giữ mưa 42 làm mốc, thử thêm mức 60 ở ngoài trời và kiểm tra phản xạ mặt đường, độ chói của đèn pha. Bố trí xe con ở làn cạnh, kiểm tra số xe và người thực sự nằm trong khung. Giữ ảnh tối hoặc che một phần khi đối tượng vẫn nhận ra được. Với tập huấn luyện chính, thử lọc các nhãn xe con có visibility dưới 10% hoặc cao dưới 10 px, đồng thời giữ nhãn gốc để kiểm tra lại.
