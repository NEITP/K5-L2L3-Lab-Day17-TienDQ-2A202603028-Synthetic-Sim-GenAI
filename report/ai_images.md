# Ảnh AI bổ sung cho kịch bản S-01

Bộ ảnh gồm **20 khung hình, chia đều cho 5 nhóm**, do OpenAI ImageGen trong Codex sinh theo phong cách CARLA. Các ảnh được cắt theo tỉ lệ 16:9 và lưu ở 960 × 540 px để có thể so sánh với ảnh mô phỏng gốc. Độ cao camera 1,6 m và góc nhìn ngang 90° là yêu cầu trong prompt. Ảnh AI không có thông số hiệu chuẩn để kiểm chứng hai giá trị này.

## Chọn ảnh

Có **22 ảnh đầu ra**, giữ 20, loại 2. Một ảnh thử theo phong cách ảnh chụp được loại khi chuyển sang phong cách mô phỏng. Ở lần đầu sinh cảnh `g2_04`, mặt đường có phản chiếu nhưng trời vẫn sáng xám. Lần sinh lại nhấn mạnh bầu trời đen, đèn đường và vùng sáng của đèn pha. Ảnh được giữ có hai người sang đường, nhìn được cả người ở gần và người ở xa hơn.

| Nhóm | Số ảnh giữ | Chi tiết dùng khi rà ảnh |
|---|---:|---|
| G1 · Trẻ em sau xe buýt | 4 | Trong [g1_01](../ai_images/g1_01.png), thân xe bên phải che một phần em bé. Ở [g1_04](../ai_images/g1_04.png), xe nằm xa camera hơn nên người trong ảnh nhỏ hơn. |
| G2 · Đêm mưa | 4 | [g2_02](../ai_images/g2_02.png) có vạch sang đường ướt. Ở [g2_03](../ai_images/g2_03.png), người cầm ô đi qua trước vùng đèn pha phản chiếu. |
| G3 · Ngõ hẹp ban ngày | 4 | [g3_02](../ai_images/g3_02.png) có đường dốc và xe đỗ. [g3_03](../ai_images/g3_03.png) có người đi sát hai bên tường, với xe đỗ ở mép phải. |
| G4 · Sương mù hoặc ngược sáng | 4 | [g4_03](../ai_images/g4_03.png) có xe xa gần hòa vào sương. Trong [g4_04](../ai_images/g4_04.png), bóng người kéo dài trên mặt đường. |
| G5 · Giờ tan tầm | 4 | [g5_03](../ai_images/g5_03.png) có nhiều người lái xe hai bánh chen giữa xe buýt và ô tô. [g5_04](../ai_images/g5_04.png) có dòng xe cắt ngang giao lộ. |

## Prompt đã dùng

Với lượt sinh chính, nối nguyên đoạn mô tả chung dưới đây với câu tương ứng trong bảng. Địa danh trong prompt mô tả bối cảnh mong muốn, không phải tọa độ chụp.

> One landscape 16:9 RGB frame from a CARLA-style autonomous driving simulator. Very clearly a computer rendered Unreal Engine driving benchmark, matching CARLA Town03: simple matte 3D pedestrian meshes, modest textures, slightly angular vehicles, soft rasterized shadows, muted colors, uncluttered simulation streets with Vietnamese urban architecture. Forward-facing ego vehicle camera at 1.6 m, 90 degree horizontal FOV, slight downward pitch. Road visible below horizon. No dashboard, HUD, text overlays, boxes, masks, collage or cinematic effects.

| Ảnh | Câu mô tả cảnh |
|---|---|
| `g1_01` | Schoolchild partly emerging from behind a cream parked bus on the right, Hai Phong residential street, morning. |
| `g1_02` | Child appearing at the front edge of a parked green bus on the left, Hue school frontage, late afternoon. |
| `g1_03` | Child carrying a red backpack steps out from behind the rear corner of a blue bus parked by a Da Nang street, cloudy day. |
| `g1_04` | Child steps out from behind a parked white minibus on a curved Can Tho street, shade under trees. |
| `g2_01` | Rainy Hanoi night, wet road, pedestrian in red crosses the lane in front of the ego vehicle, stationary bus beyond. |
| `g2_02` | Rain at night near a Da Nang intersection, pedestrian in a blue jacket crossing on wet zebra stripes, distant sedan. |
| `g2_03` | Rainy Hue street at night, side-on view of a crossing pedestrian under an umbrella, headlight reflections off asphalt. |
| `g2_04 (lần đầu)` | Dark wet Saigon boulevard in rain, two pedestrians crossing the lane at separate distances near a bus stop. |
| `g3_01` | Narrow Hanoi residential alley in daylight, a compact parked car and a van, two adults walking along the wall. |
| `g3_02` | Narrow Da Lat hillside alley by day, two parked cars oriented uphill, three residents on foot. |
| `g3_03` | Bright narrow Saigon alley, yellow townhouses with a parked white sedan and a hatchback, two adults passing in opposite directions. |
| `g3_04` | Tight lane in Hue in midday shade, parked delivery van and sedan beside a storefront, three walkers. |
| `g4_01` | Dense low morning fog on a Sa Pa street, one bus and a pedestrian by a roadside barrier. |
| `g4_02` | Strong but believable low sunrise backlighting an adult crossing in front of a compact car on a coastal Vietnamese road. |
| `g4_03` | Thick pale fog on a pine-lined Da Lat street, a delivery van and a walker fade into the middle distance. |
| `g4_04` | Warm afternoon backlight behind a city bus and a pedestrian on a suburban Hanoi road, long shadows. |
| `g5_01` | Hanoi rush hour intersection with one city bus, queued sedans, helmeted scooter riders and pedestrians on the curb. |
| `g5_02` | Saigon morning rush hour traffic viewed from behind, scooters bunched beside a taxi and minibus with walkers at a bus stop. |
| `g5_03` | Busy Da Nang street by a market, a bus picking up passengers, congested cars and helmeted riders moving slowly. |
| `g5_04` | Crowded Hai Phong junction at dusk, cross traffic of compact cars, helmeted riders and a red bus, adults waiting to cross. |

Ở lượt thay `g2_04`, yêu cầu cụ thể về ánh sáng và chuyển động là:

> Midnight, BLACK NIGHT SKY, street lights ON. A dark Saigon boulevard in a heavy night downpour. Two adult pedestrians crossing short distances apart are visible in headlight beams. Distinct yellow pools of lamplight on black rain-soaked asphalt. Night exposure set for the illuminated walkers. Closed dark shops. Pitch black background beyond the streetlights.

## Nhận xét sau khi đối chiếu ảnh

Lỗi dễ gặp nhất là mô hình thể hiện đúng vật thể nhưng sai điều kiện ánh sáng, như bản đầu của `g2_04`. Mưa và sương cũng làm khó việc xác định mép vật. Trong `g2_04`, vệt vàng dưới chân người là ánh đèn phản chiếu. Trong `g4_03`, cạnh xe ở xa mờ hơn thân cây bên đường. Hai ảnh này cần đặt box theo phần thân còn phân biệt được. Ở nhóm G5, khi người lái và xe máy chồng lên nhau, chỉ lấy phần người. Các vật thể nền quá nhỏ để nhận dạng ổn định được bỏ qua theo hướng dẫn của đề.

So với lô CARLA, ảnh AI bổ sung được ngõ hẹp, dốc, xe hai bánh và nhiều kiểu ánh sáng trong cùng một bộ. CARLA có lợi thế khi đánh giá che khuất: có mask theo từng vật và tỉ lệ nhìn thấy do mô phỏng cung cấp. Với ảnh AI, người gán chỉ có khung RGB để ước lượng biên và đánh dấu `occluded`. Ví dụ, ảnh xe buýt che học sinh cho thấy được tình huống che khuất, nhưng không thể suy ra chính xác bao nhiêu phần trăm cơ thể nằm sau xe.

## Kết quả gán nhãn

[Nhãn CVAT XML](../ai_images/boxes.xml) chứa **145 box** cho 20 ảnh, gồm 94 `person`, 40 `car` và 11 `bus`. Có 52 box đánh dấu `occluded`. Các box bao phần vật thể nhìn thấy. Để áp dụng cùng một quy ước cho cả 5 nhóm, các box có diện tích dưới 400 px² được bỏ qua. Cách tính theo diện tích vẫn giữ được người có dáng hẹp nhưng đủ cao để nhận ra.

Codex hỗ trợ gán và rà box trên ảnh RGB. Riêng G4 và G5 dùng YOLO11n để gợi ý vị trí, sau đó đối chiếu với ảnh, sửa biên, bỏ box nhầm và bổ sung vật còn thiếu. Tệp XML cuối đã được mở lại bằng chế độ `--resume` của công cụ trong repo.
