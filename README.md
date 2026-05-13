# 🏠 Mô Phỏng Kiến Trúc 3D

Đồ án môn Đồ họa máy tính — Ứng dụng web mô phỏng kiến trúc 3D sử dụng Three.js + Vite.

## Cài đặt & Chạy

```bash
npm install
npm run dev
```

Mở trình duyệt tại `http://localhost:3000`

## Build cho release

```bash
npm run build
```

Output trong thư mục `dist/`.

## Công nghệ sử dụng

| Thành phần | Công nghệ |
|---|---|
| 3D Engine | Three.js r163 |
| Bundler | Vite 5 |
| Animation | GSAP 3 |
| GUI | lil-gui |
| Model Format | GLTF / GLB (xem loaders/gltfLoader.js) |

## Tính năng

### Yêu cầu cơ bản ✅
- Vẽ các khối hình cơ bản (hộp, cầu, nón, trụ)
- Chiếu phối cảnh (Perspective) và chiếu trực giao (Orthographic)
- Phép biến đổi Affine: Tịnh tiến / Xoay / Tỉ lệ (click chọn + Q/E/R/F/Z/X)
- Hệ thống ánh sáng: Ambient + Point + Directional
- Bóng đổ (Shadow Mapping - PCFSoft)
- Texture Mapping: sàn gỗ / gạch / thảm, tường, đồ nội thất

### Nâng cao ✅
- Điều khiển camera Orbit (chuột phải + scroll)
- Chế độ First-Person (WASD + chuột - PointerLock)
- Minimap 2D
- Day/Night cycle (ánh sáng thay đổi theo thời gian)
- Animation: quạt trần quay, cửa mở/đóng, đèn nhấp nháy
- Lưu / tải thiết kế phòng (JSON)

### 3 Phòng
- **Phòng Ngủ**: giường, tủ đầu giường, tủ quần áo, bàn trang điểm, quạt trần
- **Phòng Khách**: sofa, TV, bàn trà, kệ sách, ghế phụ
- **Phòng Bếp**: tủ bếp, bồn rửa, bếp, tủ lạnh, bàn ăn 4 ghế

## Cấu trúc thư mục

```
src/
  core/         # scene, renderer, camera, controls, animationLoop, environment
  loaders/      # textureLoader, gltfLoader, hdrLoader
  objects/
    room/       # bedroom, diningRoom, kitchen
    furniture/  # bed, sofa, table, chair, lamp
    decorations/# plant, carpet
  materials/    # woodMaterial, wallMaterial, metalMaterial
  lighting/     # ambientLight, pointLight, directionalLight, shadowConfig
  interactions/ # objectSelection, transformControls
  animations/   # doorAnimation, fanAnimation, lightAnimation, dayNightCycle
  ui/           # sidebar, minimap
  utils/        # constants, helpers, raycaster, math
  styles/       # main.css
  app.js        # orchestrator
  main.js       # entry point
```

## Điều khiển

| Phím / Chuột | Hành động |
|---|---|
| Chuột phải + kéo | Xoay camera (Orbit) |
| Scroll | Zoom in/out |
| WASD | Di chuyển (First-Person) |
| Click trái | Chọn đồ vật |
| Q / E | Transform theo trục X |
| R / F | Transform theo trục Y |
| Z / X | Transform theo trục Z |
| ESC | Bỏ chọn |
