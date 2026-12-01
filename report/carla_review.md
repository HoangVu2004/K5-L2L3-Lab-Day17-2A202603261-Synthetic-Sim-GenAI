# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Bối cảnh chập tối (mặt trời −8°) trên đoạn đường thẳng gần tòa nhà nhiều tầng bên trái; mặt đường ướt có phản chiếu đèn xe nhưng không thấy hạt mưa rơi và sương mù (chưa đạt mức mưa 42, sương 12 của S-01). Chỉ thấy `bus #1` (Mitsubishi Fuso Rosa) đỗ chắn ngang vạch vàng đôi và `person #3` đi bộ ở phía trước xe buýt (`vis=1.00`), không có xe con phía trước hay xe cộ/người đi bộ khác; bánh trước xe buýt hơi có cảm giác hẫng nhẹ trên mặt đường.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.99`, 579×242 px) và `person #3` (`vis=1.00`, 42×128 px) bám rất sát vật thể, không bị sót nhãn đối tượng nào trong khung hình; cả hai đều rõ và đủ lớn nên giữ lại.
- Cần cải thiện kịch bản: Tăng mật độ xe và người đi bộ (thêm `car` phía trước và xe chạy tự do thay vì chỉ có 2 đối tượng), bật hiệu ứng hạt mưa rơi (`precipitation` kết hợp hiệu ứng hạt trên camera) và đặt `person` xuất hiện từ phía sau hoặc mép xe buýt để tạo ca che khuất đúng mục tiêu S-01.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Cảnh chập tối trên đoạn đường sát tường bê tông bên phải và dải cây bên trái; mặt đường ướt bóng đèn pha nhưng thiếu hạt mưa và sương mù so với S-01. Thân cây bên trái đâm xuyên trực tiếp vào phần đuôi của `bus #1` (lỗi đặt vị trí phi thực tế khiến `bus #1` bị che còn `vis=0.94`), trong khi `person #3` đi bộ hoàn toàn lộ thiên trước đầu xe buýt; không có xe con hay người đi bộ nào khác.
- Nhận xét nhãn: Mask và box của `bus #1` (659×271 px) tự động trừ phần tán/thân cây đè lên khá chính xác, box `person #3` (`vis=1.00`, 48×145 px) sát người; nên giữ `person #3`, còn `bus #1` tuy nhãn đúng nhưng khung hình bị lỗi va chạm vật thể (clipping) với cây.
- Cần cải thiện kịch bản: Kiểm tra vùng an toàn (collision check) khi spawn xe buýt để không đè lên cây/vỉa hè, thay đổi góc hoặc vị trí đặt người đi bộ để ló ra từ sau xe buýt, và tăng mật độ giao thông nền.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư chập tối có đèn đường và đèn giao thông đỏ phía sau xe buýt; mặt đường ướt nhưng không thấy mưa rơi rõ rệt. `bus #1` nằm chắn ngang giao lộ, `person #3` đi bộ ngang trước giữa thân xe (`vis=1.00`), hoàn toàn không bị che khuất và cũng không có xe con phía trước hay phương tiện nào khác xung quanh như mô tả S-01.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.99`, 569×240 px) và `person #3` (`vis=1.00`, 40×120 px) khớp chính xác, không có đối tượng bị sót; cả hai đều đạt kích thước và độ rõ để giữ lại.
- Cần cải thiện kịch bản: Bổ sung thêm xe con dừng chờ đèn đỏ hoặc di chuyển tự do ở các làn giao cắt, đa dạng hóa ngoại hình/tư thế người đi bộ (thay vì lặp lại cùng một model nhân vật), và điều chỉnh quỹ đạo để người đi bộ băng qua từ phía sau xe buýt.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đoạn đường tối gần tường chắn đá bên phải và vỉa hè có cây bên trái; mặt đường phản chiếu ánh đèn nhưng thiếu hạt mưa. Thân cây bên trái che một phần đuôi `bus #1` (`vis=0.93`), `person #3` đứng trên mép đường/vỉa hè phía trước đuôi xe buýt (`vis=1.00`), và bên phải có thêm `car #16` đang chạy/dừng ở nhánh đường ngang (`vis=1.00`), khớp hơn với S-01 về mặt có xe khác nhưng người đi bộ vẫn không bị xe buýt che.
- Nhận xét nhãn: Cả `bus #1` (533×230 px), `person #3` (44×123 px) và `car #16` (129×39 px, `vis=1.00`) đều có mask và box ôm sát, không sót vật thể nào nhìn thấy; cả 3 nhãn đều có chất lượng tốt để giữ lại.
- Cần cải thiện kịch bản: Giữ mật độ có thêm xe nền như `car #16`, nhưng dịch vị trí `person #3` sang phía sau hoặc đầu xe buýt để tạo trạng thái bị che khuất một phần (`vis` khoảng 0.3–0.7), đồng thời tăng nhẹ sương/mưa để rõ thời tiết xấu.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Khu vực quảng trường/vỉa hè lát gạch bên phải có các chậu hoa, ánh sáng chập tối, mặt đường ướt nhưng không có hạt mưa. `bus #1` đặt rất gần camera (cách dưới 10 m nên chiếm gần hết chiều ngang), đầu xe chạm sát chậu hoa/vỉa hè; `person #3` đi ngay trước thân xe (`vis=1.00`). Phía xa bên phải gần tòa nhà có một xe đỏ nhỏ nhưng bị mờ, và gầm xe buýt che gần hết `car #4` phía sau.
- Nhận xét nhãn: `bus #1` (`vis=0.99`, 713×316 px) và `person #3` (`vis=1.00`, 46×156 px) gán chuẩn; tuy nhiên `car #4` chỉ ló phần gầm/bóng dưới gầm xe buýt (`vis=0.01`, 55 px, box 77×5 px) — quá mỏng và bị che 99% nên cần **lọc bỏ** theo ngưỡng `visibility` và kích thước tối thiểu.
- Cần cải thiện kịch bản: Đưa `bus` ra xa đúng khoảng 10–12 m theo S-01 để không chiếm quá nhiều khung hình và không lấn vỉa hè, thiết lập bộ lọc hậu kỳ (loại nhãn có `visibility < 0.1` hoặc chiều cao/rộng `< 15 px`), và đặt `car #4` lệch sang bên để thấy rõ hơn thay vì khuất hoàn toàn sau gầm xe buýt.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đoạn đường nhiều làn chập tối gần nhà dân có hàng rào bên phải; mặt đường ẩm phản chiếu đèn nhưng không thấy mưa hay sương. `bus #1` chắn ngang toàn bộ lòng đường với bánh trước đè sát mép vỉa hè phải; `person #3` đi bộ phía trước nửa phải thân xe (`vis=1.00`), hoàn toàn không có xe con hay người đi bộ nào khác.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.98`, 628×255 px) và `person #3` (`vis=1.00`, 44×138 px) khớp sát, không sót vật thể; cả hai đều đủ lớn và rõ để giữ lại.
- Cần cải thiện kịch bản: Thay đổi vị trí spawn để `bus` không chắn vuông góc cứng nhắc đè lên vỉa hè, bổ sung thêm người đi bộ (bao gồm cả người ló ra từ sau xe buýt) và tăng mật độ xe lưu thông trên làn đối diện.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đường phố chập tối gần tòa nhà gạch đỏ bên phải và ngã tư có đèn tín hiệu phía sau; mặt đường ướt nhưng thiếu hạt mưa. `bus #1` chắn ngang đường, `person #3` đi trước thân xe (`vis=1.00`). Bên trái có `car #12` (`vis=0.94`) bị cắt một phần ở mép trái ảnh và đang đi sát lề/vỉa hè trái; dưới gầm xe buýt có `car #7` bị che gần hết.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #12` (`vis=0.94`, 207×71 px) có mask/box sát; riêng `car #7` dưới gầm xe buýt chỉ còn dải hẹp 82×18 px (`vis=0.18`, 885 px), bị che quá nhiều và lẫn với bóng gầm xe nên cân nhắc **lọc bỏ** (hoặc đánh dấu occluded nếu ngưỡng lọc là `vis < 0.2`).
- Cần cải thiện kịch bản: Tránh để xe con (`car #7`) nằm kẹt ngay phía sau thân xe buýt chỉ lộ gầm, đặt xe con ở làn bên cạnh hoặc trước mũi xe buýt cho tự nhiên hơn, và thêm hiệu ứng mưa/sương rõ hơn.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Bối cảnh bên trong đường hầm với đèn trần trắng sáng mạnh phản chiếu xuống mặt đường ướt (nhưng trong hầm lại có mặt đường ướt bóng như ngoài trời mưa là chi tiết hơi thiếu tự nhiên, đồng thời không phù hợp bối cảnh "chập tối, mưa 42, sương 12" ngoài trời của S-01). `bus #1` chắn ngang toàn bộ chiều rộng hầm; `person #3` đi trước phần đuôi xe (`vis=1.00`); phía sau gầm xe buýt lộ một mẩu nhỏ của `car #2`.
- Nhận xét nhãn: `bus #1` (`vis=0.99`, 606×260 px) và `person #3` (`vis=1.00`, 49×138 px) nhãn chính xác; `car #2` (`vis=0.03`, 185 px, box 38×9 px) chỉ là một vệt nhỏ dưới gầm xe buýt, cần **lọc bỏ** vì `visibility` quá thấp.
- Cần cải thiện kịch bản: Loại bỏ các điểm spawn trong đường hầm kín khỏi kịch bản S-01 (để đảm bảo ánh sáng chập tối −8° và thời tiết mưa/sương ngoài trời), hoặc nếu giữ hầm thì đặt xe buýt chạy dọc làn thay vì chắn ngang trụ hầm.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Giao lộ chập tối trước tòa nhà trắng có nhiều cục nóng điều hòa bên phải; mặt đường ướt bóng nhẹ, không thấy hạt mưa. `bus #1` nằm ngang đường với bánh trước lấn lên mép vỉa hè phải; `person #3` đi ngang trước xe buýt (`vis=1.00`), không có xe con hay người đi bộ nào khác trong cảnh.
- Nhận xét nhãn: `bus #1` (`vis=0.99`, 614×275 px) và `person #3` (`vis=1.00`, 43×133 px) có box và mask rất chuẩn, không thiếu nhãn đối tượng nào; nên giữ cả hai.
- Cần cải thiện kịch bản: Giảm góc chắn ngang hoặc đặt `bus` đỗ gọn đúng làn đường thay vì leo lề phải, thêm xe con phía trước và các phương tiện giao thông nền để đúng mật độ tối đa 40 xe / 20 người của S-01.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong ngoại ô chập tối có thảm cỏ bên phải; mặt đường ướt lộ rõ lỗi lặp ô vuông (tiling) của shader phản chiếu ở tiền cảnh trông giả. `bus #1` chắn ngang khúc cua, bánh trước đè lên bãi cỏ/lề đường; `person #3` đi bộ phía trước đuôi xe (`vis=1.00`), hoàn toàn vắng xe cộ và người khác.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.98`, 604×255 px) và `person #3` (`vis=1.00`, 45×129 px) ôm sát vật thể, không bị sót; cả hai đều rõ nên giữ lại.
- Cần cải thiện kịch bản: Tránh spawn xe buýt chắn ngang tại khúc cua hẹp khiến đầu xe leo lên thảm cỏ, cải thiện chất liệu mặt đường ướt/vũng nước để bớt lặp ô vuông, và thêm người đi bộ thứ hai ló ra từ sau xe buýt.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường cong rộng chập tối có tường gạch bên phải và cây cối; mặt đường ướt ở tiền cảnh tiếp tục lộ vệt ô vuông lặp lại, thiếu hạt mưa rơi và sương mù. `bus #1` đỗ ngang đường (mũi xe hơi chạm mép cỏ phải), `person #3` đi bộ phía trước (`vis=1.00`), không có xe con hay người đi bộ khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`, 544×239 px) và `person #3` (`vis=1.00`, 38×115 px) được gán nhãn sát, chính xác, không sót đối tượng; cả hai đạt chuẩn để giữ.
- Cần cải thiện kịch bản: Tăng mật độ xe và người đi bộ (thêm xe con phía trước hoặc ở làn bên cạnh), thay đổi trang phục/dáng người của `person #3` (tránh dùng mãi một nhân vật), và bật hiệu ứng hạt mưa rơi rõ hơn.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đường phố chập tối sát tòa nhà chung cư/nhà để xe bên phải; mặt đường ướt lộ vân ô vuông nhẹ, không thấy mưa rơi. `bus #1` nằm rất gần camera (680×302 px), chắn gần hết khung hình; `person #3` đi ngang trước bánh sau xe buýt (`vis=1.00`), không có đối tượng nào khác.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`, 52×146 px) bám sát và chính xác, không có vật thể bị sót; nên giữ cả hai.
- Cần cải thiện kịch bản: Tăng khoảng cách từ camera ego tới xe buýt lên đúng 10–12 m để giữ bối cảnh xung quanh rộng hơn, thêm người đi bộ khuất sau xe buýt (mục tiêu của S-01) và bổ sung xe cộ xung quanh.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Bối cảnh chập tối sát tường đá bên phải và hàng rào cam bên trái (trùng lặp địa điểm với ảnh 02, 04, 14, 15, 30); mặt đường ướt nhưng không thấy hạt mưa. Đầu `bus #1` đỗ sát tường đá bên phải, `person #3` đi trước thân xe (`vis=1.00`); phía sau đuôi xe buýt lộ một góc đầu xe của `car #17` (`vis=0.27`) và một vệt nhỏ dưới gầm của `car #2` (`vis=0.03`).
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chuẩn; `car #17` (`vis=0.27`, 23×29 px) tuy nhỏ và bị che 73% nhưng vẫn nhận ra được phần đầu xe có đèn sáng nên có thể giữ làm ca che khuất; riêng `car #2` (`vis=0.03`, 80×6 px) chỉ là dải mảnh dưới gầm xe buýt nên **lọc bỏ**.
- Cần cải thiện kịch bản: Giảm tần suất spawn tại cùng đoạn đường tường đá này để tránh trùng nền cảnh, đặt xe buýt cách tường phải một khoảng hợp lý, và tăng sương mù/mưa để đúng thông số S-01.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Vẫn tại đoạn đường tường đá bên phải và hàng rào cam bên trái vào lúc chập tối, mặt đường ướt bóng nhẹ, thiếu hạt mưa. `bus #1` chắn ngang đường, `person #3` đi bộ phía trước (`vis=1.00`), và bên phải phía trước đầu xe buýt có `car #14` (`vis=0.97`) đang chạy/dừng trên làn đường bên phải — đáp ứng tốt hơn phần "có xe khác" trong S-01 nhưng vẫn thiếu ca người đi bộ bị xe buýt che.
- Nhận xét nhãn: Cả `bus #1` (`vis=0.99`, 615×263 px), `person #3` (`vis=1.00`, 48×140 px) và `car #14` (`vis=0.97`, 181×59 px) đều có mask và box ôm sát, không sót vật thể nào; cả 3 đều nên giữ.
- Cần cải thiện kịch bản: Đa dạng hóa vị trí bản đồ (không lặp lại đoạn tường đá này), cho `person` xuất hiện từ sau `bus #1` hoặc giữa `bus #1` và `car #14`, và tăng hiệu ứng mưa rơi.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tiếp tục là đoạn đường tường đá bên phải / hàng rào cam bên trái lúc chập tối, mặt đường ướt nhưng không có hạt mưa. `bus #1` chắn ngang đường, `person #3` đi phía trước đầu xe (`vis=1.00`), không có xe con hay người đi bộ nào khác trong khung hình.
- Nhận xét nhãn: `bus #1` (`vis=0.98`, 564×230 px) và `person #3` (`vis=1.00`, 38×122 px) được gán nhãn sát và sạch, không sót đối tượng; nên giữ cả hai.
- Cần cải thiện kịch bản: Phân bố lại các điểm spawn trên toàn bản đồ Town03 để không lặp một góc đường quá nhiều lần, tăng mật độ xe/người, và đặt người đi bộ băng qua từ phía sau xe buýt.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đường khu dân cư chập tối có hàng rào cây, ghế đá và thùng rác trên vỉa hè phải; mặt đường ướt nhưng thiếu mưa rơi và sương. `bus #1` chắn ngang đường, `person #3` đi ngang trước bánh trước (`vis=1.00`), và có thêm `person #7` (nữ mặc áo hai dây) đứng trên vỉa hè bên phải (`vis=1.00`) — điểm cộng về đa dạng nhân vật, nhưng cả hai người đều không bị che khuất và vẫn vắng bóng xe con.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`, 48×145 px) và `person #7` (`vis=1.00`, 53×187 px) đều bám rất sát, không bị sót; cả 3 nhãn đều đạt chất lượng tốt để giữ.
- Cần cải thiện kịch bản: Bổ sung thêm nhiều model người đi bộ khác nhau như `person #7` (và cho một số người đứng/bước ra từ sau xe buýt), thêm xe con phía trước hoặc đang chạy ở làn đối diện.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đại lộ chập tối có tường gạch bên phải và cầu thép đỏ ở nền trái; mặt đường ướt lộ rõ các ô vuông phản chiếu lặp lại ở tiền cảnh, không thấy hạt mưa. `bus #1` chắn ngang đường, `person #3` đi bộ phía trước bánh sau (`vis=1.00`), không có xe con hay người đi bộ khác.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.98`, 656×298 px) và `person #3` (`vis=1.00`, 53×148 px) khớp chính xác, không sót đối tượng; nên giữ cả hai.
- Cần cải thiện kịch bản: Tăng mật độ giao thông (`car` và `person`), khắc phục hiện tượng mặt đường ướt bị chia ô vuông giả, và thay đổi góc xoay của `bus` (hơi chéo thay vì luôn vuông góc 90°).

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường phố chập tối có hàng rào gỗ trắng và cây xanh bên phải; mặt đường ẩm bóng đèn nhưng không thấy mưa rơi. `bus #1` rất gần camera (726×292 px), chắn gần trọn khung hình với đầu xe sát lề phải; `person #3` đi bộ trước thân xe (`vis=1.00`), không có xe con hay người đi bộ nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`, 52×163 px) có mask và box chuẩn xác, không sót nhãn; cả hai đều đủ lớn và rõ để giữ lại.
- Cần cải thiện kịch bản: Giữ khoảng cách camera–xe buýt ổn định ở 10–12 m, đặt thêm người đi bộ thứ hai khuất một phần sau xe buýt, và bổ sung xe chạy tự do ở phía xa.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư rộng chập tối có đèn tín hiệu đỏ ở hai bên và các tòa nhà gạch; mặt đường ướt phản chiếu ánh sáng nhưng thiếu hạt mưa và sương. `bus #1` nằm ngang giữa ngã tư, `person #3` đi trước giữa xe (`vis=1.00`), không có xe con hay người đi bộ nào khác dù là giao lộ lớn.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.99`, 582×237 px) và `person #3` (`vis=1.00`, 27×126 px) ôm sát vật thể, không sót đối tượng; nên giữ cả hai.
- Cần cải thiện kịch bản: Ở các ngã tư rộng như cảnh này cần spawn thêm xe dừng đèn đỏ hoặc đang rẽ (tận dụng giới hạn 40 xe của S-01), thay đổi hướng đi/nhân vật của `person`, và tăng độ dày mưa/sương.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Bối cảnh chập tối dưới gầm cầu vượt bê tông; mặt đường ướt nhưng không thấy hạt mưa (và dưới gầm cầu cũng ít mưa). Mũi xe `bus #1` đâm/chồng lấn trực tiếp vào cột trụ cầu bê tông bên phải (lỗi đặt vị trí phi thực tế); `person #3` đi trước phần đầu xe buýt (`vis=1.00`), không có xe con hay người khác.
- Nhận xét nhãn: `bus #1` (`vis=0.99`, 594×258 px) và `person #3` (`vis=1.00`, 41×128 px) có mask/box khớp sát, không sót nhãn; tuy nhiên khung hình bị lỗi vật lý do xe buýt xuyên/dính vào trụ cầu.
- Cần cải thiện kịch bản: Thêm kiểm tra khoảng trống (clearance check) với trụ cầu/công trình cố định trước khi spawn `bus`, tăng mật độ xe/người, và thêm tình huống người bị che khuất một phần.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Đường phố chập tối gần cầu vượt và đèn giao thông đỏ bên phải; mặt đường ướt bóng nhẹ, thiếu hạt mưa. `bus #1` chắn ngang đường, `person #3` đi trước đuôi xe (`vis=1.00`), bên trái phía sau đuôi xe buýt có `car #4` bật đèn pha (`vis=0.58`) bị che một nửa — đây là ca che khuất xe khá tự nhiên, khớp với S-01. Tuy nhiên dưới gầm xe buýt gần chân `person #3` có một chấm nhiễu `car #2`.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `car #4` (`vis=0.58`, 129×77 px) gán rất chuẩn, nên giữ cả 3 (trong đó `car #4` là ca bị che tốt); riêng `car #2` (`vis=0.00`, chỉ 9 px, box 6×2 px) là nhiễu nhãn hoàn toàn vô nghĩa, bắt buộc phải **lọc bỏ**.
- Cần cải thiện kịch bản: Thêm bước hậu xử lý lọc bỏ mọi nhãn có `visible_pixels < 100` hoặc `visibility < 0.05` (như `car #2`), đồng thời tạo thêm ca `person` bị che khuất một phần tương tự như `car #4`.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Lại là bối cảnh trong đường hầm có đèn trần sáng và cột trụ lớn bên trái (lặp lại môi trường như ảnh 08); mặt đường trong hầm ướt phản chiếu đèn khá giả và không đúng bối cảnh mưa/chập tối ngoài trời của S-01. Cột trụ hầm che phần đuôi `bus #1` (`vis=0.86`), `person #3` đi trước đầu xe buýt (`vis=1.00`), không có xe khác.
- Nhận xét nhãn: Mask của `bus #1` (552×249 px) bám sát mép cột trụ che khuất và `person #3` (`vis=1.00`, 44×137 px) chính xác, không sót vật thể; về mặt kỹ thuật nhãn thì sạch để giữ.
- Cần cải thiện kịch bản: Hạn chế spawn kịch bản S-01 bên trong đường hầm (hoặc tách thành kịch bản riêng không đặt mưa 42), thay đổi hướng xe buýt di chuyển theo làn hầm thay vì chắn ngang toàn bộ đường hầm.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới gầm cầu vượt chập tối có ghế đá bên trái và tòa nhà gạch bên phải; mặt đường ướt bóng nhẹ, không thấy hạt mưa. `bus #1` chắn ngang đường sát vỉa hè phải, `person #3` đi bộ phía trước (`vis=1.00`), không có xe con hay người đi bộ nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.98`, 683×282 px) và `person #3` (`vis=1.00`, 49×153 px) có box và mask bám sát, không bị sót đối tượng; nên giữ cả hai.
- Cần cải thiện kịch bản: Đưa thêm xe con phía trước hoặc chạy ngang qua, đặt thêm người đi bộ bước ra từ sau xe buýt hoặc đứng chờ ở ghế đá bên trái để cảnh tự nhiên hơn.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Bên trong đường hầm cong (cùng hệ thống hầm với ảnh 08, 22), ánh sáng đèn hầm nhân tạo và mặt đường phản chiếu, không thể hiện được thời tiết mưa/chập tối S-01. Cột trụ hầm lớn đứng ngay chính giữa khung hình, chia đôi `bus #1` phía sau (`vis=0.66`), còn `person #3` đi ngay trước cột trụ (`vis=1.00`); tình huống `bus` chắn ngang qua dãy cột trụ hầm trông rất thiếu thực tế.
- Nhận xét nhãn: Mask phân mảnh hai bên cột trụ của `bus #1` (`vis=0.66`, box 628×274 px bao toàn phần nhìn thấy) và `person #3` (`vis=1.00`, 53×150 px) được gán chính xác theo quy ước, không sót nhãn; tuy nhiên cần lưu ý box `bus #1` phủ qua cả cột trụ.
- Cần cải thiện kịch bản: Loại bỏ vị trí giữa dãy cột hầm khỏi danh sách spawn của S-01, chuyển ra đường ngoài trời có mưa/sương rõ và bố trí xe buýt đỗ đúng làn.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ngã tư chập tối có vạch qua đường cho người đi bộ (zebra crosswalk) rõ ràng; mặt đường ướt bóng đèn nhưng không thấy hạt mưa. `bus #1` đỗ ngang ngay sau vạch qua đường, `person #3` đi trên vạch qua đường trước đầu xe buýt (`vis=1.00`) — bố cục rất hợp lý; bên phải phía trước đầu xe buýt có `car #6` (`vis=0.46`) đang tiến tới với đèn pha sáng. Dưới gầm đuôi xe buýt có một chấm nhiễu `car #2`.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #6` (`vis=0.46`, 57×36 px) đều chuẩn (nên giữ `car #6` làm ca che khuất vừa); riêng `car #2` (`vis=0.00`, chỉ 7 px, box 3×3 px) là chấm nhiễu siêu nhỏ cần **lọc bỏ**.
- Cần cải thiện kịch bản: Ưu tiên các vị trí có vạch qua đường như cảnh này, bổ sung thêm người đi bộ từ phía sau xe buýt, và áp dụng bộ lọc loại bỏ nhãn dưới 15–20 px hoặc `visibility < 0.05`.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đoạn đường chập tối dưới gầm cầu vượt (tương tự bối cảnh ảnh 20, 21, 23); mặt đường ướt lộ ô vuông phản chiếu nhẹ, không thấy hạt mưa. `bus #1` chắn ngang đường sát lề phải, `person #3` đi trước thân xe (`vis=1.00`), và ở rất xa bên trái dưới gầm cầu có `car #4` bé xíu (`vis=1.00`).
- Nhận xét nhãn: `bus #1` (`vis=0.99`, 654×279 px) và `person #3` (`vis=1.00`, 48×146 px) bám sát; riêng `car #4` (`vis=1.00`, chỉ 27 px, box 9×4 px) tuy không bị che nhưng quá nhỏ (< 20×20 px) nên cần **lọc bỏ** khỏi tập huấn luyện detection.
- Cần cải thiện kịch bản: Đặt ngưỡng lọc kích thước tối thiểu cho nhãn (ví dụ diện tích box hoặc cạnh tối thiểu) để loại các xe quá xa như `car #4`, tăng mật độ xe gần hơn, và cho người đi bộ ló ra từ sau xe buýt.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Lối xuống/cửa hầm chập tối có tường bê tông tối đen bên trái và tường gạch đá bên phải; ánh sáng vùng bên trái rất tối, mặt đường ướt bóng nhưng không thấy mưa rơi. Tường bên trái che khuất phần đuôi `bus #1` (`vis=0.80`), còn `person #3` đi sát mép tường tối ở phía trước đuôi xe (`vis=1.00`), không có xe cộ hay người nào khác.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.80`, 492×243 px) cắt sát theo mép tường che khuất và `person #3` (`vis=1.00`, 29×131 px) chính xác, không sót đối tượng; nên giữ cả hai.
- Cần cải thiện kịch bản: Tránh đặt `person` sát vùng tường tối đen khó phân biệt tương phản, đưa bối cảnh ra đường phố thoáng có đèn đường/mưa rõ hơn, và bổ sung xe chạy nền.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đường phố chập tối gần tòa nhà nhiều tầng bên phải (tương tự ảnh 12); mặt đường ướt nhưng không thấy hạt mưa. `bus #1` chắn ngang đường, `person #3` đi ngang trước bánh trước xe buýt (`vis=1.00`), và trên vỉa hè bên phải có thêm `person #29` mặc áo kẻ đứng (`vis=1.00`) — có sự đa dạng người đi bộ tốt hơn mức trung bình của lô, nhưng vẫn thiếu xe con và ca che khuất người.
- Nhận xét nhãn: Cả `bus #1` (`vis=0.98`, 670×274 px), `person #3` (`vis=1.00`, 53×152 px) và `person #29` (`vis=1.00`, 40×92 px) đều có mask và box ôm sát, rõ nét, không sót vật thể; nên giữ cả 3.
- Cần cải thiện kịch bản: Tiếp tục đa dạng hóa nhân vật như `person #29`, nhưng đặt thêm một người khuất một nửa sau xe buýt, đồng thời thêm xe con ở làn đối diện/phía trước để đủ kịch bản S-01.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư chập tối có đèn tín hiệu xanh bên trái và đỏ bên phải; mặt đường ướt nhưng thiếu hạt mưa rơi và sương mù. `bus #1` chắn ngang ngã tư với đầu xe chạm sát cột đèn trắng trên vỉa hè phải; `person #3` đi bộ phía trước (`vis=1.00`), hoàn toàn vắng xe cộ và người đi bộ khác.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.98`, 598×245 px) và `person #3` (`vis=1.00`, 40×131 px) chính xác, sạch, không sót nhãn; cả hai đều đủ chuẩn để giữ.
- Cần cải thiện kịch bản: Đảm bảo khoảng hở an toàn giữa đầu xe buýt và cột đèn/vỉa hè, tăng mật độ xe/người tại ngã tư, và điều chỉnh để có frame người đi bộ xuất hiện từ phía sau xe buýt.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đoạn đường chập tối sát tường đá bên phải và hàng rào cam bên trái (lặp lại lần thứ 6 cùng địa điểm với ảnh 02, 04, 13, 14, 15); mặt đường ướt lộ vân ô vuông nhẹ, không thấy hạt mưa. `bus #1` chắn ngang đường sát tường đá, `person #3` đi trước đầu xe (`vis=1.00`), và dưới gầm đuôi xe buýt lộ ra một dải mỏng của `car #2` (`vis=0.09`).
- Nhận xét nhãn: `bus #1` (`vis=0.98`, 539×226 px) và `person #3` (`vis=1.00`, 38×117 px) chuẩn; riêng `car #2` (`vis=0.09`, 428 px, box 81×11 px) bị xe buýt che tới 91% chỉ còn phần gầm xe sát đất nên cần **lọc bỏ** để tránh nhiễu mô hình.
- Cần cải thiện kịch bản: Giảm trùng lặp vị trí spawn ở đoạn tường đá này, bổ sung người đi bộ bị xe buýt che khuất một phần, tăng mật độ xe lưu thông bình thường và thêm bộ lọc nhãn hậu kỳ cho các vật thể `visibility < 0.15`.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Sai lệch kịch bản che khuất & bố trí xe buýt cứng nhắc:** Trong cả 30/30 ảnh, `bus #1` luôn đỗ/chắn ngang vuông góc lòng đường (thậm chí đâm vào cây ở ảnh 02, chạm trụ cầu ở ảnh 20, leo vỉa hè ở ảnh 06, 09, 10, hoặc chắn ngang trụ hầm ở ảnh 24), còn `person #3` luôn đi phía **trước** xe buýt với `visibility = 1.00` thay vì băng qua từ phía **sau** hay bị xe buýt che khuất như mục tiêu của S-01.
  2. **Mật độ giao thông quá thưa & lặp tài nguyên/bối cảnh:** Dù S-01 yêu cầu tối đa 40 xe, 20 người và một xe con phía trước, phần lớn ảnh (21/30 ảnh) chỉ có đúng 1 xe buýt + 1 người đi bộ (`person #3` lặp lại cùng một model nhân vật ở toàn bộ 30 ảnh); nhiều bối cảnh bị lặp lại dày đặc (đoạn tường đá/hàng rào cam xuất hiện ở 6 ảnh: 02, 04, 13, 14, 15, 30; hầm kín ở 4 ảnh: 08, 22, 24, 27).
  3. **Thời tiết chưa đạt thông số & nhiễu nhãn vật thể bị che/quá nhỏ:** Toàn lô chỉ thấy mặt đường ướt bóng (đôi chỗ lộ ô vuông tiling ở ảnh 10, 11, 12, 17, 26, 30) mà không thấy rõ hạt mưa rơi (`precipitation = 42`) hay sương mù (`fog = 12`). Về nhãn, có nhiều nhãn `car` bị che gần hết dưới gầm xe buýt (`vis < 0.10`, kích thước chỉ 3×3 đến 81×11 px ở ảnh 05, 08, 13, 21, 25, 30) hoặc xe quá xa 9×4 px (ảnh 26) cần lọc bỏ.

- Tình huống còn thiếu:
  - **Người đi bộ (đặc biệt là trẻ em) bị che khuất một phần và bất ngờ bước ra từ sau/trước đầu xe buýt** (chưa có frame nào `person` có `visibility` trong khoảng 0.2–0.7).
  - **Mưa lớn có vệt mưa/giọt bắn, sương mù dày hoặc ngược sáng đèn pha ban đêm** ảnh hưởng thật sự đến tầm nhìn camera.
  - **Mật độ giao thông đông đúc và đa dạng phương tiện/đối tượng** (nhiều xe con, xe máy/người lái xe hai bánh, nhóm người đi bộ với trang phục/vóc dáng khác nhau, đường hẹp/ngõ phố).

- Đề xuất kịch bản cho lần chạy sau:
  - **Điều chỉnh vị trí & che khuất:** Cho xe buýt chạy hoặc dừng dọc làn đường (hoặc lệch góc tự nhiên ở điểm dừng/giao lộ), đặt người đi bộ xuất phát từ phía khuất sau đuôi/đầu xe buýt và lưu nhiều frame liên tiếp khi người mới ló ra (`visibility` 0.2 → 0.5 → 0.8 → 1.0). Kiểm tra va chạm (collision/clearance check) để tránh xe buýt đè cây, trụ cầu, vỉa hè và loại bỏ các điểm spawn trong hầm kín.
  - **Tăng mật độ & đa dạng hóa:** Bật đủ traffic manager (25–40 xe, 15–20 người đi bộ đa dạng model, bao gồm cả trẻ em/người mặc đồ tối màu), rải đều điểm spawn trên nhiều tuyến phố khác nhau của Town03 hoặc đổi sang các bản đồ khác (Town01, Town05, Town10HD).
  - **Thời tiết & hậu xử lý nhãn:** Tăng `precipitation` (60–80) kèm hiệu ứng hạt mưa/sương (`fog_density` 25–40) để thấy rõ trên ảnh RGB; bổ sung script lọc nhãn tự động loại bỏ các đối tượng có `visibility < 0.15` hoặc `bbox` nhỏ hơn `15×15 px` (hay `visible_pixels < 100`) trước khi đưa vào huấn luyện.
