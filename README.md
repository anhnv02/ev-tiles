# ev-tiles

Bản đồ vector (PMTiles) cho ứng dụng tìm trạm sạc và tủ đổi pin xe điện ở Việt Nam. Repo này chỉ chứa dữ liệu,
được tạo bằng `pnpm map:basemap` và đưa lên bằng `pnpm map:publish`; lịch sử bị ghi đè mỗi lần đăng.

- `manifest.json`: file nào phủ vùng nào.
- `base.pmtiles`: toàn khu vực, zoom 0–10. `detail-N.pmtiles`: Việt Nam, zoom 11–15.
- `data/osm-snapshot.json`: dữ liệu trạm sạc, tủ đổi pin cho app (cập nhật riêng bằng `pnpm data:publish`).
- `places/`: cửa hàng, quán ăn, khách sạn… từ Overture Maps mà OSM chưa có, zoom 15 (cập nhật riêng bằng `pnpm places:publish`).

Dữ liệu © các cộng tác viên [OpenStreetMap](https://www.openstreetmap.org/copyright) (ODbL),
bản trích Việt Nam của Geofabrik đã làm sạch, dựng bằng [Planetiler](https://github.com/onthegomap/planetiler)
với profile [Protomaps basemaps](https://github.com/protomaps/basemaps); thêm Natural Earth, đa giác nước/đất
của osmdata.openstreetmap.de và lớp phủ đất Daylight.
Thư mục `places/`: [Overture Maps Foundation](https://overturemaps.org) Places, giấy phép
[CDLA-Permissive-2.0](https://cdla.dev/permissive-2-0/) (nguồn Meta, Microsoft…), một phần CC0-1.0 và Apache-2.0.
