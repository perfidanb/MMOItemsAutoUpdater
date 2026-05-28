# MMOItemsAutoUpdater

Plugin Bukkit/Paper giúp tự động cập nhật các item MMOItems đang tồn tại trên server theo template MMOItems mới nhất, đồng thời cố gắng giữ lại dữ liệu quan trọng của item cũ như số lượng, độ bền, enchant, custom data, lore tùy chỉnh và model/visual từ Nexo.

## Tính năng chính

- Tự động cập nhật MMOItems khi người chơi vào server.
- Tự động cập nhật item MMOItems khi người chơi cầm/chuyển sang item đó.
- Tự động cập nhật toàn bộ MMOItems trong túi đồ khi người chơi đóng inventory.
- Hỗ trợ cập nhật MMOItems trong trade của Shopkeepers nếu server có cài Shopkeepers.
- Có lệnh cập nhật thủ công cho bản thân, một người chơi, toàn bộ người chơi online hoặc toàn bộ Shopkeepers.
- Giữ lại durability, enchant, stored enchant, custom persistent data của plugin khác.
- Hỗ trợ giữ visual component của Nexo như custom model data, item model, equippable model và tooltip style.
- Tự gom stack các MMOItems giống nhau sau khi cập nhật, bỏ qua item không thể stack hoặc item có custom data riêng.

## Yêu cầu

- Java 17 trở lên.
- Paper/Spigot tương thích API `1.21`.
- MMOItems: bắt buộc.
- Shopkeepers: tùy chọn, dùng cho cập nhật item trong trade.
- Nexo: tùy chọn, dùng để giữ visual/model của item Nexo.

Nếu MMOItems không được bật, plugin sẽ tự tắt khi server khởi động.

## Cài đặt

1. Tắt server.
2. Chép file `MMOItemsAutoUpdater-1.1.jar` vào thư mục `plugins/`.
3. Đảm bảo server đã cài MMOItems. Nếu cần cập nhật trade, cài thêm Shopkeepers. Nếu dùng item/model từ Nexo, cài thêm Nexo.
4. Khởi động server để plugin tự tạo file cấu hình:

```text
plugins/MMOItemsAutoUpdater/config.yml
```

5. Chỉnh `config.yml` theo nhu cầu, sau đó dùng `/mmi reload` hoặc restart server.

## Lệnh

| Lệnh | Mô tả |
| --- | --- |
| `/mmi` | Cập nhật MMOItem đang cầm trên tay. Chỉ dùng trong game. |
| `/mmi update` | Cập nhật MMOItem đang cầm trên tay. Chỉ dùng trong game. |
| `/mmi update <player>` | Cập nhật toàn bộ inventory của người chơi online được chỉ định. |
| `/mmi update all` | Cập nhật toàn bộ inventory của tất cả người chơi online. |
| `/mmi updateshops` | Đưa toàn bộ Shopkeepers vào hàng chờ cập nhật trade. Cần Shopkeepers. |
| `/mmi reload` | Tải lại cấu hình và đưa inventory của người chơi online vào hàng chờ cập nhật. |

Hiện tại plugin chưa khai báo permission riêng trong `plugin.yml`, vì vậy quyền dùng lệnh phụ thuộc vào cách server/plugin quản lý lệnh của bạn.

## Cấu hình

File mặc định:

```yaml
auto-update:
  on-join: true
  on-hold: true
  on-inventory-close: true
  shopkeeper-items: true

item-update:
  lore-mode: MERGE

performance:
  max-items-per-tick: 10
  max-shopkeepers-per-tick: 5

debug: false
```

### `auto-update.on-join`

Khi bật, plugin sẽ kiểm tra và cập nhật MMOItems trong inventory của người chơi lúc họ vào server.

### `auto-update.on-hold`

Khi bật, plugin sẽ cập nhật MMOItem ở slot mới khi người chơi chuyển item đang cầm.

### `auto-update.on-inventory-close`

Khi bật, plugin sẽ cập nhật MMOItems trong inventory sau khi người chơi đóng inventory.

### `auto-update.shopkeeper-items`

Khi bật và Shopkeepers khả dụng, plugin sẽ cập nhật MMOItems trong trade của Shopkeepers.

Shopkeeper có thể được cập nhật trong các trường hợp:

- Khi dùng `/mmi updateshops`.
- Khi Shopkeepers startup.
- Khi MMOItems được bật lại.
- Khi người chơi mở UI Shopkeeper.
- Khi Shopkeeper được chỉnh sửa.
- Theo chu kỳ khoảng 5 phút.

### `item-update.lore-mode`

Chọn cách xử lý lore khi item được cập nhật:

- `MERGE`: dùng lore mới từ MMOItems và giữ lại các dòng lore tùy chỉnh không giống lore/stat của MMOItems. Đây là chế độ mặc định.
- `REPLACE`: dùng lore mới từ MMOItems, bỏ qua lore cũ. Chế độ này chỉ áp dụng khi cập nhật bắt buộc như lệnh thủ công.

### `performance.max-items-per-tick`

Số slot inventory tối đa được xử lý mỗi tick cho mỗi người chơi. Tăng giá trị này sẽ cập nhật nhanh hơn nhưng có thể nặng hơn nếu nhiều người chơi online.

### `performance.max-shopkeepers-per-tick`

Số Shopkeepers tối đa được xử lý mỗi tick khi cập nhật shop. Tăng giá trị này sẽ cập nhật shop nhanh hơn nhưng có thể tạo tải cao hơn.

### `debug`

Khi bật, plugin sẽ in log debug chi tiết hơn vào console. Chỉ nên bật khi cần kiểm tra lỗi.

## Cách hoạt động

Plugin nhận diện MMOItem bằng API của MMOItems, lấy `type` và `id` của item cũ, sau đó rebuild item từ template MMOItems mới nhất. Sau khi rebuild, plugin merge dữ liệu cần giữ từ item cũ sang item mới.

Với cập nhật tự động, plugin sẽ bỏ qua item nếu revision của MMOItems chưa thay đổi. Với lệnh thủ công, plugin sẽ ép cập nhật item.

## Lưu ý vận hành

- Sau khi chỉnh template MMOItems, dùng `/mmi update all` để cập nhật người chơi đang online.
- Nếu có Shopkeepers, dùng thêm `/mmi updateshops` để cập nhật trade.
- Nếu muốn giảm lag trên server đông người, giảm `performance.max-items-per-tick` và `performance.max-shopkeepers-per-tick`.
- Nếu thấy lore cũ bị giữ lại không đúng ý, thử đổi `item-update.lore-mode` sang `REPLACE`, chạy `/mmi reload`, rồi cập nhật lại bằng lệnh thủ công.
- Nếu Nexo chưa được bật hoặc bridge Nexo không khởi tạo được, item vẫn cập nhật MMOItems nhưng visual/model Nexo có thể không được giữ đầy đủ.
