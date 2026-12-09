DANH MỤC WAVEFORM SRAM SINGLE-CELL — 05/12/2026

Mở DANH_MUC.html để tìm theo tên, mục đích đo hoặc thông số; bấm tên để mở ảnh nguyên gốc.
danh_muc.csv: mỗi ảnh → chức năng → điều kiện đã thấy → kết quả → điều chưa xác minh.
measurements.csv: số liệu đọc trực tiếp trên marker và phép tính có ghi công thức.

NHÓM THƯ MỤC
read/load_sweep: 5 ảnh read cũ, giữ nhãn WL và tải từ tên gốc.
TG/on, TG/off: truyền qua/cách ly của transmission gate.
write/diagnostics: 5 ảnh Screenshot cũ đã đổi tên, đều có WL=0.
write/history, write/configurations: ảnh lịch sử chạy/thông tin thiết lập mới thu thập.
lsa/output_polarity, lsa/sense_delay, lsa/configurations: LSA độc lập.
integrated/debug: ghép cell/LSA và các trường hợp chưa phân giải.
integrated/read_write: chuỗi ghi/đọc, ΔVBL, Q/QB và đầu ra LSA.
integrated/rpass: thử RPASS và đọc 0/1; ưu tiên READ0_READ1_MARKERS.png.
control_unit/logic: TB_CU tổng quan, tách riêng với waveform datapath.
control_unit/wclk_delay: delay WCLK giai đoạn 04/12.
control_unit/sa_enable: đo CLK/WCLK/SA_EN giai đoạn 05/12.
control_unit/non_overlap: marker cuối READ, còn khoảng chồng lấn.
originals_2026-12-05: bản sao 13 ảnh ban đầu mang đúng tên và byte gốc.

SỐ LIỆU QUAN TRỌNG
CLK↑=30.025 ns; WCLK↑=30.21189 ns; SA_EN↑=30.46334 ns, tại 0.9 V.
Ảnh gốc ghi 30.21189 ns. Chat trước ghi 30.21119 ns, sai khác 0.70 ps.
Theo ảnh: CLK→WCLK=186.89 ps; WCLK→SA_EN=251.45 ps; CLK→SA_EN=438.34 ps.
Cuối READ: RPASS↑40.10879 ns; PRCHB↓40.16756 ns; WCLK↓40.18829 ns;
SA_EN↓40.30836 ns; READ_ACTIVE↓40.18758 ns; CLK↓40.075 ns.
PRCHB xuống trước WCLK 20.73 ps, trước SA_EN 140.80 ps.
RPASS lên trước PRCHB 58.77 ps. Chưa kết luận dòng tranh chấp từ các marker logic.
LSA độc lập: SA_EN↑2.025 ns → DLL↓2.32347 ns tại 0.9 V: 298.47 ps.

QUY ƯỚC XÁC MINH
Số có marker được chép từ chính ảnh; ước lượng từ trục dùng dấu ≈/khoảng.
Tải ghi trong tên read/TG là nhãn có sẵn của người dùng, không coi là đã kiểm tra tụ/netlist.
W/L chỉ ghi ở ảnh schematic đọc rõ. Không gán sizing cho waveform chỉ vì gần thời gian chụp.
Không gán corner, nhiệt độ, model hoặc giá trị chỉnh sửa khi ảnh không chứng minh.
Không coi năm ảnh write cũ là ghi thành công: WL trong các ảnh đó đều bằng 0.
Các số thứ tự V2/V3/01/02 phân biệt ảnh, không khẳng định nguyên nhân thay đổi.

BẢO TOÀN
File PNG chỉ sao chép/di chuyển/đổi tên, không sửa hoặc nén lại nội dung.
file_changes.csv lưu tên trước/sau và SHA-256; source_copies.csv ghi các bản Copy trùng byte.
Ảnh tại Screenshots không bị thay đổi. Không nhập lặp các bản Copy giống hệt.
Đọc SOURCE_STATUS.txt để biết giới hạn truy cập ảnh của chat gốc.
