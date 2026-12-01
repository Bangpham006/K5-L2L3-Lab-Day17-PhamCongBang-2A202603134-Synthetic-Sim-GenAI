# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md), mỗi ảnh điền 3 mục, ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md), cuối file là tổng kết cho cả lô

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng:
  - Ảnh chụp ở ngã ba buổi tối, trời tối đen hẳn chứ không giống chập tối mặt trời -8° như S-01
  - Mặt đường bóng ướt nhưng em không thấy hạt mưa hay sương mù
  - Chỉ có `bus #1` chắn ngang và `person #3` đi phía trước, mật độ thưa hơn yêu cầu
- Nhận xét nhãn:
  - `bus #1` vis=0.99 và `person #3` vis=1.00 có box và mask ôm sát vật, không sót hay dư nhãn
- Cần cải thiện kịch bản:
  - Nâng góc mặt trời lên tầm -3° đến -5° cho đúng chập tối
  - Tăng mưa và sương mù lên khoảng 25-30
  - Thêm xe con và người khuất sau xe buýt

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng:
  - Trời tối, mặt đường hơi ướt nhưng không thấy mưa rơi
  - Lỗi đặt vật thể nặng: đuôi `bus #1` leo lên vỉa hè trái và thân cây đâm xuyên qua thân xe buýt
  - Ngoài `person #3` đi sát đầu xe thì không có xe nào khác
- Nhận xét nhãn:
  - `bus #1` vis=0.94 bị tán cây che một góc nên mask khuyết đúng chỗ thân cây, box vẫn bao hết xe
  - `person #3` vis=1.00 gán chuẩn
- Cần cải thiện kịch bản:
  - Kiểm tra va chạm trước khi chụp để xe buýt nằm đúng lòng đường, không xuyên cây hay leo lề
  - Thêm xe chạy làn bên cạnh

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng:
  - Ngã tư rộng ban đêm có đèn tín hiệu phía xa, đường bóng đèn nhưng thiếu hạt mưa
  - `bus #1` nằm ngang giữa ngã tư, `person #3` mặc đồ đỏ đi phía trước
  - Không có xe con hay người phụ nào
- Nhận xét nhãn:
  - `bus #1` vis=0.99 và `person #3` vis=1.00 gán chính xác, mask sát viền
- Cần cải thiện kịch bản:
  - Thêm vài xe dừng đèn đỏ hoặc chạy qua ngã tư
  - Thêm người đi bộ trên vỉa hè và đổi trang phục cho người đi bộ chính

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng:
  - Đường cong ban đêm có đèn đường sáng, không thấy mưa
  - Đuôi `bus #1` đè lên mép vỉa hè trái và bị cành cây che nhẹ góc trên
  - Có thêm `car #16` ở giao lộ bên phải đúng kịch bản, nhưng `person #3` lại đứng sát đuôi xe buýt
- Nhận xét nhãn:
  - `bus #1` vis=0.93, `person #3` vis=1.00 và `car #16` vis=1.00 đều gán đúng lớp, sát vật
- Cần cải thiện kịch bản:
  - Chỉnh vị trí spawn để đuôi xe buýt không đè vỉa hè
  - Cho người đi bộ bước ra từ đầu hoặc đuôi xe buýt

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng:
  - Gần khu vỉa hè lát gạch bên phải vào ban đêm, đường ướt nhưng không thấy mưa
  - Đầu `bus #1` trèo hẳn lên vỉa hè gần bồn hoa, xe đứng hơi sát camera nên choán gần hết ảnh
  - `person #3` đi ngang giữa đường
- Nhận xét nhãn:
  - `bus #1` vis=0.99 và `person #3` vis=1.00 ổn
  - Dưới gầm xe buýt có nhãn `car #4` chỉ có vis=0.01, kích thước 77x5 px, gần như không thấy bằng mắt thường nên em nghĩ phải lọc bỏ
- Cần cải thiện kịch bản:
  - Lọc bỏ các nhãn có visibility dưới 0.15 và diện tích quá nhỏ
  - Sửa vị trí spawn để xe buýt không leo lề

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng:
  - Đoạn đường hai làn dọc tường chắn bên trái, trời tối đen, không có mưa hay sương
  - `bus #1` nằm ngang sát lề phải, `person #3` đi phía trước, không có thêm xe hay người nào
- Nhận xét nhãn:
  - `bus #1` vis=0.98 và `person #3` vis=1.00 khớp sát, không có nhãn thừa
- Cần cải thiện kịch bản:
  - Thêm 1-2 xe con chạy làn đối diện hoặc sau xe buýt
  - Thêm người bị che một phần phía sau xe

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng:
  - Ngã tư ban đêm có dải phân cách bên trái, đường hơi ẩm, chưa thấy hạt mưa
  - Ảnh này sát kịch bản hơn vì có `car #12` chạy bên trái và `car #7` phía sau xe buýt cùng `person #3` đi trước `bus #1`
  - Đuôi xe buýt hơi chạm dải phân cách
- Nhận xét nhãn:
  - `bus #1` vis=0.99, `person #3` vis=1.00 và `car #12` vis=0.94 gán chuẩn
  - `car #7` dưới gầm xe buýt có vis=0.18, kích thước 82x18 px, bị che gần hết nên em thấy nên cân nhắc lọc hoặc đánh dấu occluded
- Cần cải thiện kịch bản:
  - Giữ mật độ xe như ảnh này nhưng thêm hạt mưa
  - Đổi góc quay xe buýt cho đỡ lặp góc 90°

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng:
  - Cảnh trong đường hầm sáng đèn trần, mặt đường bóng nước
  - Đặt `bus #1` chắn ngang hết lòng hầm sát cột và tường rất phi thực tế
  - Trong hầm không thể có mưa như kịch bản S-01
- Nhận xét nhãn:
  - `bus #1` vis=0.99 và `person #3` vis=1.00 chuẩn
  - Có nhãn nhiễu `car #2` vis=0.03, kích thước 38x9 px dưới gầm đuôi xe buýt, cần lọc bỏ
- Cần cải thiện kịch bản:
  - Bỏ các điểm spawn trong đường hầm khi chạy kịch bản mưa
  - Lọc nhãn có visibility dưới 0.15

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng:
  - Đường phố ban đêm trước tòa nhà trắng, không thấy mưa
  - Đầu `bus #1` trèo hẳn lên vỉa hè bên phải sát mặt nhà, `person #3` đi giữa đường
  - Không có xe hay người nào khác
- Nhận xét nhãn:
  - `bus #1` vis=0.99 và `person #3` vis=1.00 có box và mask sát, không lỗi
- Cần cải thiện kịch bản:
  - Sửa vị trí spawn để bánh trước không leo vỉa hè
  - Thêm xe đỗ ven đường hoặc đang di chuyển

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng:
  - Đoạn đường cong ban đêm có thảm cỏ hai bên, không thấy giọt mưa
  - Đầu `bus #1` lao ra bãi cỏ bên phải, `person #3` đi sát thân xe phía trái
  - Thiếu hẳn xe con và người khuất sau xe
- Nhận xét nhãn:
  - `bus #1` vis=0.98 và `person #3` vis=1.00 gán đúng, không có nhãn rác
- Cần cải thiện kịch bản:
  - Ràng buộc xe buýt nằm gọn trong làn đường
  - Thêm 1-2 xe con chạy phía sau hoặc phía trước

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng:
  - Đường thẳng ban đêm hai bên có tường gạch và cây, đường ướt bóng nhưng không thấy mưa
  - `bus #1` nằm ngang hơi chếch lên lề phải, `person #3` đi phía trước, vẫn lặp lại đúng 2 đối tượng này
- Nhận xét nhãn:
  - `bus #1` vis=0.99 và `person #3` vis=1.00 gán chuẩn, sát viền
- Cần cải thiện kịch bản:
  - Tăng mật độ xe chạy tự do trên bản đồ
  - Bật hiệu ứng hạt mưa rõ hơn

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng:
  - Đường ban đêm cạnh chung cư bên phải, xe buýt đứng quá gần camera nên che gần kín khung hình
  - `person #3` đi phía trước, nhìn thực tế rất trống và không thấy mưa dù metadata có hơn 30 vật thể bị che hoặc ngoài ảnh
- Nhận xét nhãn:
  - `bus #1` vis=0.98 và `person #3` vis=1.00 gán đúng, không sót vật thể nào nhìn thấy
- Cần cải thiện kịch bản:
  - Giữ khoảng cách camera đến xe buýt tầm 12-15 m để góc nhìn rộng hơn, thấy được giao thông xung quanh

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng:
  - Đường rộng ban đêm dọc tường bê tông bên phải, đường ướt nhưng không có mưa rơi
  - `bus #1` chắn ngang đường, `person #3` ở trước đầu xe, sau đuôi xe bên trái có một góc đầu `car #17` ló ra
- Nhận xét nhãn:
  - `bus #1` vis=0.99 và `person #3` vis=1.00 chuẩn
  - `car #17` vis=0.27 kích thước 23x29 px vẫn nhận ra đầu xe nên em nghĩ giữ lại làm mẫu che khuất được
  - `car #2` vis=0.03 kích thước 80x6 px dưới gầm xe buýt quá mảnh, cần lọc bỏ
- Cần cải thiện kịch bản:
  - Lọc bỏ nhãn có visibility dưới 0.15 hoặc cạnh nhỏ dưới 12 px
  - Tăng thêm mưa và sương mù

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng:
  - Giao lộ ban đêm, ánh đèn phản chiếu xuống đường ướt nhưng thiếu hạt mưa
  - Đuôi `bus #1` hơi đè mép vỉa hè trái, `person #3` đi trước thân xe và có `car #14` chạy tới ở làn phải
  - Đây là một trong số ít ảnh có thêm xe con rõ ràng đúng kịch bản
- Nhận xét nhãn:
  - `bus #1` vis=0.99, `person #3` vis=1.00 và `car #14` vis=0.97 đều có box và mask ôm sát, không nhiễu
- Cần cải thiện kịch bản:
  - Thêm một người đi bộ ló ra từ sau đầu hoặc đuôi xe buýt để tăng độ khó
  - Chỉnh ánh sáng về chập tối -4°

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng:
  - Đoạn đường dọc tường chắn bên phải vào ban đêm, đường bóng ướt nhưng không thấy mưa
  - Đuôi `bus #1` đè lên dải phân cách bê tông bên trái, đầu xe sát lề phải, `person #3` đi trước đầu xe
  - Không có xe khác
- Nhận xét nhãn:
  - `bus #1` vis=0.98 và `person #3` vis=1.00 gán sát và sạch
- Cần cải thiện kịch bản:
  - Tránh spawn xe buýt chắn ngang qua dải phân cách cứng giữa đường
  - Thêm xe cộ và mưa rơi

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng:
  - Khu dân cư ban đêm, đường hơi ướt nhưng không có mưa
  - Ảnh có 2 người là `person #3` đi trước xe buýt và `person #7` đứng trên vỉa hè phải
  - Đầu `bus #1` leo lên vỉa hè ngay sát `person #7` nên nhìn khá giả
- Nhận xét nhãn:
  - `bus #1` vis=0.98, `person #3` vis=1.00 và `person #7` vis=1.00 đều gán đúng lớp, mask và box chuẩn
- Cần cải thiện kịch bản:
  - Giữ đầu xe buýt cách vỉa hè an toàn
  - Cho `person #7` đứng khuất một phần sau đầu xe buýt thay vì đứng hẳn ra ngoài

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng:
  - Đường rộng ban đêm có cầu vượt thép phía xa bên trái, mặt đường ẩm nhưng không có mưa
  - `bus #1` nằm ngang giữa đường, `person #3` đi trước đuôi xe, cảnh đơn điệu và không có xe con hay người khác
- Nhận xét nhãn:
  - `bus #1` vis=0.98 và `person #3` vis=1.00 gán chuẩn, không có nhãn thừa
- Cần cải thiện kịch bản:
  - Đổi góc đặt xe buýt sang góc chéo 30°-60° hoặc đỗ sát lề
  - Thêm các xe khác đi qua

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng:
  - Đường hai làn ban đêm có hàng rào trắng bên phải, đường bóng nhẹ, không thấy mưa
  - Đuôi `bus #1` đè qua vỉa hè trái còn đầu xe sát lề cỏ phải, `person #3` đi phía trước, không thấy xe nào khác
- Nhận xét nhãn:
  - `bus #1` vis=0.99 và `person #3` vis=1.00 khớp sát vật thể, không sót nhãn
- Cần cải thiện kịch bản:
  - Đặt `bus #1` nằm đúng lòng đường không leo lề trái
  - Thêm người băng qua từ phía sau xe buýt

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng:
  - Ngã tư có đèn tín hiệu ban đêm, mặt đường phản chiếu đèn nhưng không thấy mưa
  - `bus #1` chắn ngang giữa ngã tư và `person #3` đi bộ phía trước, không có xe con hay người đi bộ khác
- Nhận xét nhãn:
  - `bus #1` vis=0.99 và `person #3` vis=1.00 gán chuẩn, không nhiễu
- Cần cải thiện kịch bản:
  - Cho thêm xe chạy qua ngã tư
  - Thay đổi góc quay và màu sắc xe buýt đỡ bị lặp

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng:
  - Đường dưới gầm cầu vượt ban đêm, trời tối và không thấy mưa
  - `bus #1` dừng ngang đường với đầu xe chạm sát trụ cầu bên phải, `person #3` đi trước đầu xe, xung quanh không có xe khác
- Nhận xét nhãn:
  - `bus #1` vis=0.99 và `person #3` vis=1.00 có box và mask sát vật, không lỗi
- Cần cải thiện kịch bản:
  - Tránh đặt xe buýt sát trụ cầu vượt
  - Thêm người đi bộ mặc đồ tối màu vào ban đêm

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng:
  - Ngã tư dưới cầu vượt ban đêm, mặt đường ướt phản chiếu đèn pha nhưng không thấy hạt mưa
  - Có `car #4` chạy tới ở bên trái sau đuôi xe buýt, `person #3` đi trước đuôi `bus #1`, bố cục sát kịch bản hơn các ảnh trống
- Nhận xét nhãn:
  - `bus #1` vis=0.98, `person #3` vis=1.00 và `car #4` vis=0.58 gán tốt
  - `car #2` có vis=0.00, chỉ 9 px kích thước 6x2 dưới gầm xe buýt gần chân `person #3`, là nhãn rác phải lọc bỏ
- Cần cải thiện kịch bản:
  - Lọc bỏ các box dưới 100 px hoặc visibility dưới 0.15 khi xuất dữ liệu
  - Tăng hạt mưa và sương mù

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng:
  - Trong đường hầm cong sáng đèn, mặt đường bóng nước
  - Đặt `bus #1` chắn ngang trong hầm và đuôi xe bị tường che khuất rất phi thực tế, lại không có mưa đúng S-01
- Nhận xét nhãn:
  - `bus #1` vis=0.86 gán phần nhìn thấy sát mép tường hầm
  - `person #3` vis=1.00 chuẩn
- Cần cải thiện kịch bản:
  - Bỏ vị trí spawn trong đường hầm đối với kịch bản đêm mưa, chỉ chụp ngoài trời

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng:
  - Đường dưới cầu vượt ban đêm, mặt đường hơi ướt nhưng không thấy mưa
  - Đầu `bus #1` leo lên vỉa hè phải trước dãy cửa hàng, `person #3` đi ngang trước thân xe, không có xe hay người nào khác
- Nhận xét nhãn:
  - `bus #1` vis=0.98 và `person #3` vis=1.00 gán sát, không có nhãn nhiễu
- Cần cải thiện kịch bản:
  - Kiểm tra ranh giới vỉa hè trước khi đặt xe buýt
  - Thêm ô tô hoặc người đi bộ khác cho đỡ trống

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng:
  - Ảnh trong đường hầm ban đêm bị lỗi hình học rất nặng: cột bê tông giữa hầm đâm xuyên cắt đôi thân `bus #1` làm hai nửa
  - `person #3` đi sát cột hầm
- Nhận xét nhãn:
  - `bus #1` vis=0.66 có mask tách làm hai mảnh hai bên cột còn box bao trùm qua cả cột
  - `person #3` vis=1.00 đúng, nhưng vì lỗi cột xuyên xe quá nặng nên em thấy nên loại bỏ hẳn ảnh này
- Cần cải thiện kịch bản:
  - Loại bỏ các điểm spawn trong đường hầm
  - Thêm kiểm tra va chạm với cột, tường, cây cho xe buýt

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng:
  - Ngã tư có vạch sang đường vào ban đêm, mặt đường ướt phản chiếu đèn nhưng không thấy hạt mưa
  - `person #3` đi trên vạch sang đường trước `bus #1`, bên phải đầu xe có `car #6` ló ra một nửa, theo em đây là ảnh có bố cục hợp lý nhất cả lô
- Nhận xét nhãn:
  - `bus #1` vis=0.99, `person #3` vis=1.00 và `car #6` vis=0.46 gán tốt
  - Vẫn bị dính nhãn rác `car #2` vis=0.00 kích thước 3x3 px sát bánh sau xe buýt, cần lọc bỏ
- Cần cải thiện kịch bản:
  - Lọc bỏ box nhỏ hơn 20x20 px hoặc visibility dưới 0.15
  - Ưu tiên sinh thêm cảnh ngã tư có vạch sang đường như ảnh này kèm mưa rõ hơn

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng:
  - Đoạn đường dưới cầu vượt ban đêm, không thấy mưa
  - Đầu `bus #1` hơi đè lên mép vỉa hè phải, `person #3` đi phía trước, cuối đường bên trái có một chiếc xe rất nhỏ
- Nhận xét nhãn:
  - `bus #1` vis=0.99 và `person #3` vis=1.00 chuẩn
  - `car #4` ở xa tít có vis=1.00 nhưng chỉ 27 px kích thước 9x4 px, quá nhỏ so với ngưỡng 20x20 px nên em nghĩ nên lọc bỏ
- Cần cải thiện kịch bản:
  - Lọc các box quá nhỏ dưới 20x20 px
  - Chỉnh lại vị trí xe buýt cho khỏi đè lề

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng:
  - Lối vào đường hầm tối om, đường bóng ướt nhưng không thấy mưa
  - Đuôi `bus #1` bị mảng tường tối bên trái che khoảng 20%, ánh sáng tương phản mạnh, `person #3` đứng sát tường đen, không có xe khác
- Nhận xét nhãn:
  - `bus #1` vis=0.80 và `person #3` vis=1.00 gán sát phần nhìn thấy, không có nhãn thừa
- Cần cải thiện kịch bản:
  - Không chụp sát miệng hầm tối đen, chuyển ra đường phố ngoài trời có đèn đường và mưa rơi

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng:
  - Đường phố ban đêm cạnh tòa nhà, đường hơi ẩm, không thấy mưa
  - `bus #1` nằm ngang chiếm gần hết đường, `person #3` đi sát đầu xe và có thêm `person #29` đứng trên vỉa hè phải, nhưng vẫn thiếu xe con xung quanh
- Nhận xét nhãn:
  - `bus #1` vis=0.98, `person #3` vis=1.00 và `person #29` vis=1.00 đều gán đúng, box và mask gọn
- Cần cải thiện kịch bản:
  - Thêm xe con ở làn lân cận
  - Tạo thêm trường hợp người đi bộ bị xe buýt che một phần với visibility tầm 0.3-0.6

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng:
  - Ngã tư ban đêm có đèn đỏ phía xa, không thấy giọt mưa
  - `bus #1` chắn ngang đường với đầu xe chạm sát cột đèn và lề phải, `person #3` đi phía trước thân xe, không có xe con hay người phụ nào
- Nhận xét nhãn:
  - `bus #1` vis=0.98 và `person #3` vis=1.00 gán sát và sạch
- Cần cải thiện kịch bản:
  - Chỉnh xe buýt cách cột đèn và lề đường hợp lý hơn
  - Thêm xe cộ tại ngã tư

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng:
  - Đường phố ban đêm dọc tường bê tông bên phải, đường ướt nhưng không thấy mưa rơi
  - `bus #1` nằm ngang đường, `person #3` đi trước đầu xe, xung quanh vắng xe cộ
- Nhận xét nhãn:
  - `bus #1` vis=0.98 và `person #3` vis=1.00 chuẩn
  - Có nhãn `car #2` vis=0.09 kích thước 81x11 px chỉ là vệt mỏng dưới gầm đuôi xe buýt, cần lọc bỏ
- Cần cải thiện kịch bản:
  - Lọc bỏ các nhãn có visibility dưới 0.15
  - Tăng mưa rơi, sương mù và thêm xe cộ xung quanh

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  - Đặt xe buýt không kiểm tra va chạm và ranh giới lòng đường nên nhiều ảnh bị lỗi xe buýt trèo lên vỉa hè hoặc bãi cỏ như `097fbf54`, `1ec8b76a`, `2b359456`, `4cdef839`, `506e3c94`, `6b3f55f3`, `72f550e0`, `8a6f0943`, `96ed17c4`, `b5167bd2`, `d5f2d73a`, `e2d4c819`, đâm xuyên cây ở `097fbf54`, hoặc spawn chắn ngang trong đường hầm thậm chí bị cột hầm đâm xuyên giữa thân ở `40394169`, `aa16401a`, `ba18d40f`
  - Cảnh bị lặp và thời tiết chưa đạt S-01: cả 30 ảnh đều chỉ có đúng một chiếc xe buýt vàng nằm ngang và một người `person #3` mặc đồ đỏ giống hệt nhau, trời tối như đêm khuya thay vì chập tối -8°, đường bóng nước nhưng không thấy giọt mưa rơi hay sương mù
  - Mật độ giao thông thưa và dính nhãn rác siêu nhỏ dưới gầm xe: đa số ảnh chỉ thấy 1 bus và 1 person, nhiều xe bị che gần hết nhưng vẫn sinh box rác vis từ 0.00 đến 0.09 dưới gầm xe như ở `2b359456`, `40394169`, `659549ba`, `a3cc7d29`, `cac46a37`, `f49a4e3a`
- Tình huống còn thiếu:
  - Người đi bộ bị xe buýt che một phần ở đầu hoặc đuôi xe, trẻ em, người mặc đồ tối màu, mặc áo mưa hoặc cầm ô
  - Xe buýt ở các góc khác nhau như đỗ sát lề hay chạy chéo góc, cùng nhiều loại xe khác
  - Đường phố đông đúc hoặc ngõ hẹp giống Việt Nam, mưa nặng hạt, sương mù dày và ngược sáng đèn pha
- Đề xuất kịch bản cho lần chạy sau:
  - Chỉnh góc mặt trời lên -3° đến -5° cho đúng chập tối, tăng mưa lên 70-85 và sương mù lên 25-35 để thấy rõ hạt mưa và nước bắn
  - Bỏ hết điểm spawn trong đường hầm, kiểm tra va chạm với cây, cột và mép vỉa hè trước khi chụp, đổi góc xe buýt từ 30° đến 90° và khoảng cách 10-18 m
  - Random thêm nhiều mẫu người đi bộ gồm trẻ em và đồ tối màu, đặt người khuất một phần sau xe buýt, tăng xe ở các làn bên cạnh và tự động lọc bỏ mọi box có visibility dưới 0.15 hoặc nhỏ hơn 20x20 px
