# NgocRongOnline — Lộ trình phát triển bot và Web Admin

**Trạng thái đề xuất** · Đối chiếu ngày 30/12/2026 tại commit `7894b4ef0`.

Mục tiêu là giúp người chơi tìm được đồng đội khi server vắng và giúp quản trị viên điều chỉnh gameplay mà ít phải khởi động lại server. Khi người thật vào đông, bot cần nhường chỗ. Giữ riêng số người thật và số bot trong thống kê để đánh giá đúng hiệu quả.

## 1. Nền tảng hiện có

| Thành phần | Hiện trạng và hướng xử lý |
| --- | --- |
| Bot ngoài bản đồ | [BotManager](../src/bot/BotManager.java) đặt `ENABLED = false`. [NewBot](../src/bot/NewBot.java) dừng tạo bot khi cờ tắt. Kiểm tra cả đường khởi tạo và vòng lặp cập nhật trước khi thử bật trên staging. |
| Hành vi chiến đấu | Giữ [GenericBotAI](../src/bot/GenericBotAI.java) và [NamecImitationAI](../src/bot/NamecImitationAI.java). Tách quyết định chọn hoạt động khỏi xử lý di chuyển và chiến đấu để có thể đổi lịch mà không sửa AI chiến đấu. |
| Võ đài Whis | [ServerManager](../src/server/ServerManager.java) gọi `initLobbyBotsOnStartup()` riêng. Giữ vòng đời và xếp hạng Whis độc lập để thao tác tắt bot ngoài bản đồ không làm gián đoạn trận đấu. |
| Quản trị | [AdminService](../src/services/admin/AdminService.java) đã có quản lý người chơi, vật phẩm, bảo trì và reload. Dùng lại các nghiệp vụ này. Hiện `reloadGameData` gọi cả hai manager và dùng `category` trong log, nên cần kiểm chứng phạm vi reload trước khi cho phép chỉnh từng nhóm trên Web. |
| Client và triển khai | Giữ Unity Client, Java Server, MySQL, Docker Compose và CI hiện có. Ưu tiên thay đổi phía server để hạn chế việc buộc người chơi cập nhật client. |

Tham khảo [hệ thống bot của Nro_Project](https://github.com/phamhuuviet04-lab/Nro_Project/tree/391dc991e1e45c6bd97ad7fabe24a9d8e8c74fb6/src/nro/models/Bot) và [hướng dẫn Web Admin](https://github.com/phamhuuviet04-lab/Nro_Project/blob/391dc991e1e45c6bd97ad7fabe24a9d8e8c74fb6/HUONG_DAN_PANEL.md) ở mức thiết kế. Chưa xác minh quyền tái sử dụng mã nguồn hay tính tương thích của schema và protocol.

## 2. Thứ tự triển khai

### P0 — Kiểm soát bot và bảo vệ dữ liệu

1. **Đo hiện trạng trên staging.** Chạy cùng kịch bản đăng nhập, chuyển khu, đánh quái, săn boss và thi đấu Whis khi tắt bot ngoài bản đồ. Ghi CPU, RAM, p95 thời gian mỗi tick, tải MySQL và lỗi để có mốc so sánh.
2. **Làm Web Admin tối thiểu.** Hiển thị người thật, bot theo map và khu, trạng thái hoạt động và lỗi gần nhất. Tách quyền xem, vận hành bot và chỉnh kinh tế. Kiểm tra quyền phía server, ghi người thao tác, thời điểm và giá trị trước/sau mỗi thay đổi.
3. **Quản lý số lượng bot.** Mặc định tắt trên production. Cho phép bật theo khu, đặt mức trần và tạm dừng tạo mới. Khi người thật tăng, cho bot rời dần sau khi hoàn tất hoạt động. Giữ nút dừng riêng cho bot ngoài bản đồ.
4. **Lưu tiến trình.** Mỗi bot có ID ổn định, trạng thái, trang bị và tiến độ riêng. Dùng migration có thể kiểm thử trên bản sao database. Thử backup và khôi phục trước khi ghi dữ liệu thật.

**Nghiệm thu** — Bật/tắt nhiều lần không sinh bot trùng. Restart giữ đúng tiến độ và không nhân đôi vật phẩm. Tắt bot ngoài bản đồ không ngắt kết nối người thật hoặc trận Whis. Tài khoản chỉ xem không thay đổi được cấu hình kể cả khi gọi API trực tiếp.

### P1 — Hoạt động của bot và custom gameplay

| Hạng mục | Cách làm và tiêu chí kiểm tra |
| --- | --- |
| Chọn hoạt động | Cho bot chọn luyện cấp, làm nhiệm vụ, đổi trang bị hoặc nghỉ theo sức mạnh và lịch. Ghi lý do chọn để phát hiện vòng lặp kẹt. Kiểm tra khi map đầy hoặc mục tiêu biến mất. |
| Hỗ trợ tổ đội | Thử ở một phụ bản thiếu người. Hiển thị rõ bot, nhường vị trí cho người thật trước khi trận bắt đầu và tránh tự nhận phần thưởng dành cho người chơi. |
| Tương tác xã hội | Giới hạn tần suất chat và lời mời. Cho người chơi từ chối. Thử bang hội và giao dịch riêng trên staging vì bot có thể làm sai lệch kinh tế. |
| EXP, shop và phần thưởng | Cho xem trước thay đổi, kiểm tra giá trị, lưu phiên bản và hoàn tác. Thử hai admin sửa đồng thời và xác nhận cấu hình còn hiệu lực sau restart. |

**Điều kiện mở giao dịch** — Dùng chung quy tắc kiểm tra và khóa giao dịch của server. Kiểm thử hủy, mất kết nối và gửi yêu cầu lặp. Theo dõi lượng tiền và vật phẩm do bot tạo hoặc tiêu thụ. Giữ giao dịch tắt nếu chưa đối soát được.

### P2 — Sự kiện và vận hành dài hạn

- Quản lý lịch sự kiện, điều kiện tham gia, quà và thời điểm kết thúc. Kiểm tra restart giữa sự kiện để tránh phát thưởng hai lần.
- So sánh bot theo lịch cố định với bot tự điều chỉnh hoạt động. Chỉ mở rộng khi giảm thời gian chờ ghép đội mà không tăng đáng kể tải server hoặc tỷ lệ tranh tài nguyên với người thật.
- Tự động hóa backup và diễn tập restore trên môi trường tách biệt. Ghi thời gian phục hồi và lượng tiến trình có thể mất.

## 3. Phát hành và rollback

Thử trên staging, sau đó mở ở một khu ít người trước khi nhân rộng. So sánh với mốc P0 ở cùng lượng người thật. Chốt ngưỡng tải và độ trễ từ số đo thực tế trước khi mở production.

Nếu có lỗi nhân vật phẩm, sai thưởng hoặc gián đoạn trận đấu, dừng tính năng liên quan, giữ log và đối soát dữ liệu. Hoàn tác cấu hình trước. Chỉ khôi phục database sau khi đánh giá các giao dịch hợp lệ phát sinh từ lần backup.

**Mốc đầu tiên đề xuất** — Dashboard chỉ đọc và thử bật/tắt bot ngoài bản đồ ở một khu staging. Giữ nguyên kinh tế, protocol và bot Whis để xác định rõ tác động của thay đổi đầu tiên.
