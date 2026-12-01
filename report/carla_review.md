# Đánh giá 30 ảnh CARLA · Kịch bản S-01

S-01 đặt người đi ngang trước xe buýt trong cảnh đêm mưa. Trong 30 ảnh được giao, người đi bộ và xe buýt xuất hiện cùng nhau ở cả 30 ảnh. Điểm còn thiếu rõ nhất là khoảnh khắc người mới ló ra từ sau xe: ngay cả người khó thấy trong bóng tối cũng gần như lộ toàn thân.

Trong mỗi cặp bên dưới, ảnh trên là RGB, ảnh dưới tô mask và vẽ box. Chỉ số `visibility` là tỷ lệ diện tích đối tượng còn nhìn thấy trong mô phỏng. Box bám phần nhìn thấy. Đối tượng có 0 pixel không được tính vào số nhãn nhìn thấy. [Kịch bản S-01](../SCENARIO.md) · [Quy ước nhãn](../labels_carla/README.md)

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Xe buýt chắn ngang hai vạch vàng. Người ở nửa phải ảnh đã bước hẳn ra trước thân xe. Bầu trời tối nhưng mặt đường khá sáng, khó thấy hạt mưa của S-01.
- Nhận xét nhãn: Mask người tách được cả hai chân khỏi nền đường. Box xe buýt rộng hơn thân chính ở bên phải vì lấy cả gương chiếu hậu. Giữ cả hai đối tượng.
- Cần cải thiện kịch bản: Giữ vị trí camera và lấy thêm thời điểm người còn ở sau đầu xe, vừa ló ra và đã vào giữa làn. So sánh ba mức che khuất trên cùng nền.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đèn đường hắt sáng lên nóc buýt và phản chiếu trên làn xe cạnh tường. Tán cây bên trái che một phần cửa kính. Người đi bộ đã ra trước bánh xe bên phải, đúng bố trí người–buýt của S-01.
- Nhận xét nhãn: Mask bus chừa những nhánh cây che cửa kính, phù hợp visibility 0,938. Người ở trước bánh xe vẫn thấy trọn từ đầu đến chân (1,000). Giữ cả hai nhãn.
- Cần cải thiện kịch bản: Dịch điểm đặt xe buýt ra khỏi dải trồng cây và giữ cây ở tiền cảnh. Có thể tạo ca che khuất tự nhiên mà tránh cảm giác cây mọc xuyên xe.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Cảnh giao lộ có đèn tín hiệu và hai dãy đèn đường. Người đi qua vạch vàng trước khoảng giữa thân buýt. Nền mặt đường sáng mờ, dấu hiệu mưa yếu.
- Nhận xét nhãn: Box person 40 × 120 px ôm từ đầu tới giày. Màu quần gần với mặt đường nhưng overlay vẫn tách được chân. Chỉ thấy hai đối tượng chính đủ rõ để gán.
- Cần cải thiện kịch bản: Lấy thêm khung khi có xe con đi qua nhánh giao phía sau buýt, vẫn để người đi bộ nổi trên vạch vàng. Cảnh sẽ có giao thông nền đúng mục tiêu S-01 hơn.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Cây bên trái che một phần đuôi buýt. Người đứng sát lề, trùng nền với bánh sau, trong khi xe con đỏ xuất hiện ở đường nhánh bên phải. Tình huống đã có ba lớp của S-01 nhưng người chưa ra giữa làn.
- Nhận xét nhãn: Mask đỏ giúp phân biệt người với bánh xe tối. Tán lá và thân cây che buýt, tương ứng visibility 0,926. Box xanh của xe đỏ 129 × 39 px khớp phần xe nhìn thấy.
- Cần cải thiện kịch bản: Cho người bắt đầu từ lề này rồi lấy thêm khung khi chân trước vừa xuống lòng đường. Giữ xe đỏ ở đường nhánh để kiểm tra nhận diện cả ba lớp.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Buýt chiếm gần hết chiều ngang ảnh, đầu xe sát vỉa hè có chậu hoa. Người đi bộ đã ra giữa đường. Dưới bánh sau thiếu bóng tiếp xúc nên xe trông như đang lơ lửng, dù thân người phía trước vẫn rõ.
- Nhận xét nhãn: Person cao 156 px, tách rõ khỏi nền. Dưới gầm có nhãn car #4 với box 77 × 5 px nhưng chỉ 55 pixel nhìn thấy (visibility 0,012). Nên loại đối tượng car này khi đánh giá box, giữ bus và person.
- Cần cải thiện kịch bản: Dịch xe con phía sau theo chiều dọc đường đến khi phần đầu xe lộ khỏi mép buýt. Lấy thêm khung trước và sau thời điểm này để so sánh với dải 5 px hiện tại.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Ở đoạn đường cong cạnh nhà mái đỏ, người đi bộ nằm giữa hai bánh xe buýt, trên nền thân xe sáng nên thấy rõ. Ánh đèn bên trái chỉ phản chiếu cục bộ, khó nhận ra cường độ mưa.
- Nhận xét nhãn: Box bus lấy cả gương vươn sang phải. Box person 44 × 138 px và mask bám theo cánh tay, hai chân. Trong khung không thấy rõ xe con nào để bổ sung.
- Cần cải thiện kịch bản: Cho người đi bộ xuất phát từ phía đầu buýt, giảm khoảng dịch chuyển giữa các lần chụp để thu được cả lúc thân người còn khuất sau xe.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Xe buýt chắn ngang gần tòa nhà đỏ. Ngoài người ở ngay giữa đường còn có xe tối màu bị cắt bởi mép trái và một phần xe khác ló dưới gầm buýt. Có vệt phản chiếu đỏ trên mặt đường.
- Nhận xét nhãn: Giữ car #12 vì thấy rõ phần lớn thân xe dù đầu box chạm biên trái. Car #7 chỉ lộ dải 82 × 18 px (visibility 0,183). Nên tách riêng ca che nặng này khi đánh giá, không kéo box xuyên thân buýt.
- Cần cải thiện kịch bản: Lùi camera vài mét để thu trọn xe bên trái trong một khung đối chứng, giữ một khung cắt biên như hiện tại để đo ảnh hưởng của việc mất đầu xe.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Xe buýt nằm ngang trong đoạn có mái, cột lớn bên trái và tường gạch sáng bên phải. Mặt đường phản sáng rõ nhưng mái che làm dấu hiệu mưa trực tiếp khó quan sát. Người đi bộ hiện rõ sát bánh sau.
- Nhận xét nhãn: Box person 49 × 138 px phủ trọn dáng người. Car #2 dưới đuôi buýt chỉ lộ 38 × 9 px, visibility 0,031. Giữ ảnh cho bus/person, lọc riêng nhãn car quá khó nhận dạng này khi đánh giá.
- Cần cải thiện kịch bản: Đặt buýt gần cửa ra của đoạn có mái và chụp cả hai phía của ranh giới sáng/tối. Vệt mưa ngoài trời sẽ giúp phân biệt mưa với ánh sáng phản trên nền trong hầm.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Thân buýt trắng nổi trên dãy nhà trắng bên phải. Người ở trước nửa đầu xe, chân đặt sát vạch làn. Mặt đường có vài vệt sáng nhưng người và xe vẫn rõ hơn một ca đêm mưa khó.
- Nhận xét nhãn: Mask bus bao cả vùng cửa kính dù có thể thấy hậu cảnh qua kính. Person 43 × 133 px bám sát cả hai chân, không thấy đối tượng car riêng biệt đủ rõ trong khung.
- Cần cải thiện kịch bản: Đổi hướng chiếu của đèn đường để người tối hơn trên nền nhà sáng, rồi lấy thêm một khung ở cùng vị trí với lượng mưa lớn hơn.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Buýt đặt ngang một khúc cua cạnh dải cỏ, bánh trước sát lề. Người đi qua ngay trước bánh sau nên trang phục nâu lẫn vào vùng tối của lốp. Không thấy xe đi theo đường cong.
- Nhận xét nhãn: Dù màu áo và bánh xe gần nhau, mask person vẫn tách hai đối tượng. Visibility người 1,000 cho thấy đây là ca tương phản thấp, người ở phía trước bánh và không bị bánh che.
- Cần cải thiện kịch bản: Xoay hướng buýt theo tiếp tuyến khúc cua rồi cho người băng từ dải cỏ. Như vậy vẫn có che tầm nhìn nhưng xe dừng hợp hình học con đường hơn.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Buýt ở đoạn đường có cột đèn, hàng cây và tường gạch. Người đi bộ ở giữa hai bánh, cả hai chân đều thấy được. Những mảng sáng trên mặt đường có biên khá vuông nên hiệu ứng đường ướt chưa tự nhiên.
- Nhận xét nhãn: Box người 38 × 115 px nhỏ hơn nhiều so với bus 544 × 239 px nhưng vẫn nhận ra rõ. Mask đỏ tách thân người trước dải màu xanh đậm của buýt, có thể giữ nhãn.
- Cần cải thiện kịch bản: Thay đổi độ ướt và lượng nước đọng ở đoạn này, giữ cùng camera để đối chiếu hình dạng phản xạ trên mặt đường.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Buýt ở gần camera, thân xe gần chạm biên trái. Người đi bộ che một phần bánh sau nhìn từ camera. Dãy cửa cuốn bên phải và đường phía trước vắng, nên ca này thể hiện cặp người–buýt rõ hơn mật độ giao thông.
- Nhận xét nhãn: Người có visibility 1,000 dù box chồng vào box buýt. Mask đỏ nằm trước bánh đúng thứ tự che khuất, box bus vẫn bao trọn từ đuôi đến gương.
- Cần cải thiện kịch bản: Lấy thêm khung từ xa hơn khi camera tiến lại gần để có cùng động tác đi bộ ở nhiều kích thước, giữ khung hiện tại làm ca cận cảnh.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Buýt chắn ngang đoạn đường hẹp giữa hàng cây và tường đá. Quầng sáng mạnh trên tường phải và phản xạ dưới gầm tạo hậu cảnh khó. Người đi bộ ở trước xe, hai ô tô phía sau chỉ hé một phần.
- Nhận xét nhãn: Car #2 dưới gầm chỉ có dải 80 × 6 px (visibility 0,028), nên lọc khỏi tập đánh giá nhận diện. Car #17 hé bên mép trái buýt, box 23 × 29 px, visibility 0,265, có thể giữ thành ca che khuất. Mask người vẫn rõ.
- Cần cải thiện kịch bản: Đổi vị trí xe phía sau theo từng bước để car #17 lộ từ một góc đến nửa thân, đồng thời giữ vị trí đèn và buýt cho các khung so sánh.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Người đi bộ ở phần trái giữa thân buýt. Một xe đỏ ở đường nhánh bên phải nằm sát rìa ảnh, tường phía sau sáng bởi hai quầng đèn. Có cả ba lớp theo S-01.
- Nhận xét nhãn: Car #14 có box 181 × 59 px kết thúc đúng ở biên phải, visibility 0,968. Giữ box đến mép ảnh. Mask person tách tốt áo tối khỏi dải màu sẫm trên buýt.
- Cần cải thiện kịch bản: Lấy một cặp khung sớm và muộn hơn khi xe đỏ đi qua biên phải để so sánh ca trọn thân với ca bị cắt, giữ người đi bộ trong hình.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Buýt đứng ngang giữa lề trái và tường đá bên phải. Người ở sát đầu buýt, chân đè lên vùng tối cạnh bánh trước. Đây là vị trí gần tình huống người vừa xuất hiện, nhưng cơ thể đã lộ gần hết.
- Nhận xét nhãn: Box person 38 × 122 px vẫn khép sát dáng người, visibility 0,999. Không nên xem đây là người bị che nặng chỉ vì box người chồng lên box bus.
- Cần cải thiện kịch bản: Dời đường đi bộ về phía sau đầu buýt và chụp ngay trước khi người vượt khỏi mép xe. Ghép với khung hiện tại để có cả hai mức che khuất.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Bên phải đường, một người đang bước trước bánh trước xe buýt, người áo xanh đứng trên vỉa hè phải. Bố trí người và xe phù hợp S-01, nhưng hai người đều đã lộ rõ. Có đốm phản sáng trên mặt đường.
- Nhận xét nhãn: Hai mask person tách đúng người trên đường (#3, visibility 0,999) và người trên hè (#7, visibility 1,000). Mép phải box bus kéo đến gương xe. Giữ cả hai người để phân biệt người băng đường với người đứng chờ.
- Cần cải thiện kịch bản: Giữ người áo xanh trên hè, cho người chính xuất phát từ phía khuất ở đầu xe và lấy thêm khung hình khi mới lộ nửa thân.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Người đi về bên trái hình, ngang bánh sau, chân đã tới vạch vàng. Thân xe chắn tầm nhìn sang đường bên kia, nhưng S-01 chưa khó ở khung hình này: người đã ra hoàn toàn trước nền xe trắng.
- Nhận xét nhãn: Box người 53 × 148 px bao từ đầu tới hai bàn chân. Mask đỏ tách người khỏi dải trang trí tối của xe, mask vàng bám thân và bánh xe. Giữ hai nhãn.
- Cần cải thiện kịch bản: Dịch điểm bắt đầu của người về phía đuôi buýt và lấy mẫu cả trước lẫn sau khi người vượt mép xe.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt gần phủ hết chiều ngang lòng đường, đuôi sát vỉa hè trái. Người ở giữa hai bánh, thấy rõ toàn thân cạnh mũi tên rẽ trên đường. Có ánh đèn phản chiếu, chưa thấy rõ vệt mưa.
- Nhận xét nhãn: Box bus rộng 726 px, gồm cả gương bên phải, mask ôm thân và bánh. Box person cao 163 px, tách được bàn chân khỏi nền sáng. Hai đối tượng đủ rõ để giữ.
- Cần cải thiện kịch bản: Lùi điểm đặt xe buýt ra xa camera và xoay nhẹ đầu xe theo hướng rẽ để thêm góc nhìn có chiều sâu.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ở giao lộ có nhiều đèn tín hiệu, người đứng nghiêng ngay trước thân xe buýt. Vệt sáng trên mặt đường và nền trời tối phù hợp cảnh buổi tối của S-01, dù chưa thấy mưa rơi rõ.
- Nhận xét nhãn: Người nghiêng nên box chỉ rộng 27 px nhưng cao 126 px và thấy trọn người (visibility 1,000). Mask tách người khỏi hông xe, box bus bao cả gương. Giữ người vì vẫn nhận được dáng đứng.
- Cần cải thiện kịch bản: Ở cùng giao lộ, cho người bước chéo qua làn và chụp lúc chân đang sải để bổ sung tư thế khác dáng nghiêng hẹp này.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Xe buýt án ngang dưới dầm cầu, đầu xe sát cột bê tông bên phải. Người lộ cả thân trước bánh trước. Ánh đèn trên cầu làm cảnh sáng, có phản sáng ở mặt đường nhưng khó đánh giá mưa dưới mái che.
- Nhận xét nhãn: Box person 41 × 128 px bao gọn người đang bước. Mask bus kết thúc ở phần xe, tách khỏi cột sát đầu xe. Hai lớp nhìn rõ trong RGB.
- Cần cải thiện kịch bản: Dời điểm gặp ra đoạn ngay ngoài gầm cầu, giữ ánh đèn cầu ở hậu cảnh để thấy được sự thay đổi trên mặt đường khi trời mưa.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Người đi bên trái bánh sau xe buýt. Một ô tô có hai đèn pha ló ra phía sau đuôi buýt bên trái, tạo tình huống phương tiện bị khuất rõ hơn người trong S-01.
- Nhận xét nhãn: Giữ car #4 ở trái hình: thấy đầu xe, box 129 × 77 px, visibility 0,580. Car #2 chỉ còn 9 pixel trong box 6 × 2 px dưới thân buýt, nên bỏ qua khi đánh giá nhận dạng. Box người tách đúng khỏi bánh sau.
- Cần cải thiện kịch bản: Giữ xe #4 ở làn cắt ngang, cho xe #2 lệch khỏi trục xe buýt và chụp thêm lúc lộ đến phần đầu xe.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm có đèn tường, cột ở mép trái che phần đuôi xe buýt. Người vẫn sáng rõ ngay trước bánh trước. Bố trí người–xe đúng S-01 nhưng ảnh trong hầm ít thể hiện mưa ngoài trời.
- Nhận xét nhãn: Mask vàng dừng ở biên cột dù box chữ nhật vẫn bao cả một góc cột, phù hợp phần xe nhìn thấy (visibility 0,862). Mask person giữ đủ đầu và hai chân, visibility 1,000.
- Cần cải thiện kịch bản: Lấy thêm vị trí camera ngay cửa hầm, giữ người đi ngang đầu xe để có cả vùng đèn hầm và đường mưa trong một khung hình.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Buýt chắn ngang vạch đôi, bánh trước nằm sát bó vỉa bên phải, đầu xe gần cửa tòa nhà. Người đi trước giữa thân xe. Mặt đường có phản sáng nhưng vị trí đỗ ngang sát cửa trông gượng.
- Nhận xét nhãn: Box bus kéo tới gương nhô ra trước đầu xe, mask vàng kết thúc ở lốp. Người hiện trọn trong box 49 × 153 px và mask đỏ không lấn sang vỉa hè.
- Cần cải thiện kịch bản: Đặt xe ở điểm đón khách dọc mép đường, xoay thân chếch với hướng camera rồi cho người bước ra phía đầu xe.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cột lớn giữa hầm chặn một phần thân buýt. Người ở phía trước cột, quần áo tối gần như hòa vào bóng đổ. Đây là ca khó vì độ tương phản thấp dù hình người không bị cột cắt.
- Nhận xét nhãn: Mask bus tách thành hai mảng hai bên cột (visibility 0,660), nên khoảng cột trong box vàng là hợp lý. Person có visibility 1,000 với box 53 × 150 px. Giữ mẫu để kiểm tra nhận dạng trong bóng tối.
- Cần cải thiện kịch bản: Giữ nguyên vị trí cột, chụp người khi đi từ vùng tối ra vùng đèn rồi so sánh ở hai mức chiếu sáng.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Có vạch sang đường ngay trước xe buýt, người đang ở đầu vạch gần bánh trước. Phần đầu một xe khác và ánh đèn xuất hiện ở mép phải của buýt. Bố trí phù hợp ca qua đường buổi tối của S-01.
- Nhận xét nhãn: Car #6 lộ một phần cạnh đầu buýt (57 × 36 px, visibility 0,457), nên giữ. Car #2 chỉ có 7 pixel trong box 3 × 3 px, nên lọc cho bài nhận dạng. Mask người bám dáng tối trên nền sơn vạch.
- Cần cải thiện kịch bản: Giữ vạch sang đường, đổi thời điểm xe #6 tiến vào nút giao để có cả lúc ló mũi và lúc lộ gần trọn xe.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới cầu có hàng trụ và dầm kéo dài sang trái, buýt chắn ngang phần lớn khung hình. Người đi ngay bên phải vạch vàng, đã lộ trọn trước thân xe. Đèn làm mặt đường dưới cầu khá sáng.
- Nhận xét nhãn: Box bus và person khớp hai đối tượng lớn. Car #4 ở cuối hành lang trái có visibility 1,000 nhưng chỉ 9 × 4 px với 27 pixel mask. Nên lọc car này khi đánh giá vì quá xa để xác định lớp bằng mắt.
- Cần cải thiện kịch bản: Đưa xe nền tiến gần máy hơn theo làn bên trái tới khi có thể phân biệt thân và đèn, rồi chụp lại cùng bố cục.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Mảng tường tối bên trái che phần đuôi buýt. Người đứng ngay cạnh biên tường trước nền bánh xe tối, khó nhận ra trong RGB. Đường có vùng phản sáng, còn mưa rơi khó thấy.
- Nhận xét nhãn: Mask bus dừng ở cạnh tường, visibility 0,797. Box người hẹp 29 × 131 px nhưng mask thể hiện cả đầu và chân, visibility 1,000. Giữ mẫu như một ca tương phản thấp.
- Cần cải thiện kịch bản: Giữ góc khuất này, dịch đường đi của người dọc mép tường để lấy thêm lúc tường thực sự che một phần người.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Một người ra sát đầu xe buýt, người thứ hai đứng xa hơn trên vỉa hè phải trước cửa tối. Hai người ở hai độ sâu nhưng đều nhìn thấy rõ, chưa có người khuất sau buýt như biến thể S-01.
- Nhận xét nhãn: Hai box person không chồng nhau: #3 cao 152 px, #29 cao 92 px. Mask của #29 vẫn đủ đầu, thân và chân dù áo sẫm gần màu nền. Giữ cả hai.
- Cần cải thiện kịch bản: Cho người ở vỉa hè tiến về phía đầu buýt sau người chính vài nhịp, lấy cả lúc họ chồng hình và lúc tách ra.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Người đi ngang phía trước bánh sau, đường viền hai chân hơi nhòe. Giao lộ có cột đèn ngay cạnh đầu buýt và một mảng đường bóng phía phải. Tình huống qua đường rõ, mức độ mưa khó xác nhận.
- Nhận xét nhãn: Box person 40 × 131 px bao cả hai chân, mask tách người khỏi lốp xe phía sau. Box bus gồm gương gần cột đèn, mask không phủ phần thân cột. Giữ nhãn ở vùng hơi nhòe.
- Cần cải thiện kịch bản: Thay tốc độ người đi bộ trong cùng điều kiện đèn và lấy khung lúc người qua nền sáng lẫn lúc qua nền bánh xe tối.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Phố hẹp giữa tường cao bên phải và hàng cây bên trái. Đầu xe buýt áp sát tường được đèn rọi sáng, người lộ trọn trước bánh trước. Cách đặt xe chặn hết bề ngang phố trông khó xảy ra.
- Nhận xét nhãn: Dưới đuôi buýt chỉ thấy một dải của car #2, box 81 × 11 px, visibility 0,094. Nên để mẫu này ngoài nhóm car dễ nhận dạng. Person và bus đều có đường mask phù hợp vật thấy được.
- Cần cải thiện kịch bản: Đưa buýt ra khỏi sát tường và đặt chếch theo làn, cho xe con lệch trái thêm để thân xe xuất hiện thay vì chỉ một dải dưới gầm.

## Tổng kết cả lô

Đối chiếu `objects.json` với mask instance và mask lớp cho thấy 76 đối tượng có pixel nhìn thấy: 30 xe buýt, 32 người và 14 ô tô. Cả 76 box đều khớp hình chữ nhật nhỏ nhất bao mask của đối tượng, số pixel và mã lớp cũng trùng. Điều này xác nhận các tệp nhãn khớp nhau. Giá trị huấn luyện của từng nhãn vẫn khác nhau: ở ảnh 26, visibility của xe con bằng 1 nhưng cả xe chỉ rộng 9 px.

**Ba vấn đề lặp lại**

1. **Người ít bị che.** Cả 32 nhãn người có visibility từ 0,999 đến 1,000. Ở ảnh 24, cột che phần lớn thân buýt còn người chỉ bị tối. Một mô hình có thể học nhận người đi ngang trên nền thân buýt mà chưa học được lúc người vừa bước ra khỏi góc khuất.
2. **Xe buýt và dòng xe nền thiếu đa dạng.** Góc nhìn ngang hông chiếc buýt trắng xanh lặp lại xuyên suốt 30 ảnh. Có khung xe gần chạm cột, nằm sát tường hoặc chặn cả mặt đường. Chỉ 10/30 ảnh có ô tô lộ ít nhất một pixel. Trong 14 ô tô nhìn thấy, 8 chiếc có ít nhất một chiều box dưới 20 px, như xe chỉ lộ dưới gầm ở ảnh 05 và xe rất xa ở ảnh 26.
3. **Đêm mưa chủ yếu thể hiện qua phản sáng.** Ở ảnh 01 và 03, đường còn sáng và vệt mưa khó phân biệt. Ở ảnh 08 và 22, mái che và đèn hầm có thể tạo phản xạ tương tự. Chỉ nhìn mặt đường bóng thì chưa đủ để kết luận cường độ mưa thực tế trong ảnh.

**Tình huống còn thiếu.** Cần người nhỏ con hoặc trẻ em vừa bước ra từ đầu hoặc đuôi xe, người xuất hiện ở xa, ô tô khác vẫn nhận dạng được dù bị che và vài trường hợp xe buýt dừng mà người còn đứng chờ trên hè. Với thời tiết, cần cả đường ướt sau mưa và mưa đang rơi rõ để phân biệt hai điều kiện.

**Đề xuất lần chạy sau.** Tại cùng một điểm dừng, đặt buýt sát lề theo hướng làn đường, thêm một vị trí chếch so với camera và một vị trí ngang đường như S-01 để đối chiếu. Cho người băng từ hai đầu buýt và lấy khung ở ba thời điểm: mới ló đầu, lộ nửa thân, lộ trọn. Chạy lại cùng bố cục ở các mức mưa 0, 42 và 75, ghi riêng độ ướt mặt đường và cho một xe nền đi qua khoảng trống thay vì ẩn hoàn toàn sau buýt. Khi chọn ảnh, kiểm tra đồng thời visibility, kích thước box và khả năng nhận ra vật trên RGB. Giữ nguyên nhãn gốc để truy vết nếu lọc các vật quá nhỏ ở bước đánh giá.
