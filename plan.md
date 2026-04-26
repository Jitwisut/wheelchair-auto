# 🦽 AI Smart Wheelchair — Project Plan

> โปรเจกต์วีลแชร์อัจฉริยะสำหรับผู้สูงอายุ/ผู้พิการ พร้อมระบบ SLAM Navigation และ Remote Monitoring ผ่านแอปมือถือ

---

## 🎯 Vision & Objective

สร้างวีลแชร์ไฟฟ้าอัจฉริยะที่สามารถ:
1. สร้างแผนที่สภาพแวดล้อมแบบ Real-time (SLAM)
2. ช่วยนำทางอัตโนมัติและหลบสิ่งกีดขวาง
3. ให้ครอบครัวติดตามและดูภาพ Live ผ่านแอปมือถือ
4. มี AI ประมวลผลการตัดสินใจแบบ Edge Computing

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Hardware Layer                        │
│  LiDAR ─── RPi 5 ─── Motor Controller ─── Wheelchair   │
│              │                                           │
│           ESP32-CAM ─── Wi-Fi ─── Cloud/Local Server   │
└─────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────────────────────────────────────┐
│                    Software Layer                        │
│  ROS2 (Nav2) ── SLAM Toolbox ── AI Obstacle Avoidance  │
│  RTSP Stream ── MQTT Broker ── REST API                 │
└─────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────────────────────────────────────┐
│                   Application Layer                      │
│         Flutter Mobile App (iOS / Android)              │
│  Live Map │ Video Stream │ Alerts │ Remote Control      │
└─────────────────────────────────────────────────────────┘
```

---

## 🔧 Hardware Components

### Core Processing
| Component | Spec | หน้าที่ |
|---|---|---|
| **Raspberry Pi 5** (8GB) | 2.4GHz Cortex-A76, PCIe 2.0 | SLAM, AI inference, ROS2 |
| **Micro SD** | 64GB A2-rated | OS + map storage |
| **HAT+ Power Supply** | RPi official | จ่ายไฟเสถียร |

### Sensing
| Component | Spec | หน้าที่ |
|---|---|---|
| **LiDAR** | RPLIDAR A1/A2 (12m, 8000 samples/s) | SLAM 2D mapping |
| **IMU** | **BNO085** (แทน 6050) | Odometry, tilt/slope detection แม่นกว่า ตอบสนองเร็วกว่า |
| **Ultrasonic** | HC-SR04 × 4 (front/rear/left/right) | Blind-spot safety |
| **ESP32-CAM** | OV2640 2MP, Wi-Fi | FPV video stream |
| **Wheel Encoder** | ทุกล้อ (ไม่ใช่แค่มอเตอร์) | ตรวจจับล้อ slip บนพื้นลื่น/ขรุขระ |

> 💡 **แนะนำเพิ่ม**: ถ้างบพอ ลอง **Intel RealSense D435i** (RGB-D + IMU ในตัว) แทน ESP32-CAM — ได้ทั้ง depth สำหรับ 3D SLAM, ตรวจจับหลุม/ขอบ และ video stream ในตัวเดียว

> ⚠️ **ข้อจำกัดที่ต้องรู้**: วีลแชร์ล้อธรรมดา **ไม่สามารถขึ้นบันไดได้** ไม่ว่าจะมี AI แค่ไหน scope ของโปรเจกต์นี้คือพื้นเรียบ, พื้นขรุขระเล็กน้อย และทางลาดเท่านั้น

### Motion & Control
| Component | หน้าที่ |
|---|---|
| **Motor Driver** (IBT-2 / Cytron 10A) | ควบคุมมอเตอร์ทั้งสองข้าง |
| **DC Motors + Encoder** | Differential drive, odometry feedback |
| **Joystick Module** | Manual override (safety) |
| **E-Stop Button** | หยุดฉุกเฉิน |

### Power
| Component | หน้าที่ |
|---|---|
| **LiPo / LiFePO4 24V** | ชุดแบตหลัก |
| **Buck Converter** 5V/5A | จ่ายให้ RPi 5 |
| **Buck Converter** 12V | จ่ายให้ Motor Driver |
| **Battery Monitor** | แสดงระดับแบตในแอป |

---

## 💻 Software Stack

### Raspberry Pi 5
```
Ubuntu 22.04 Server (64-bit)
└── ROS2 Humble
    ├── slam_toolbox          # SLAM mapping (lifelong_mode: true)
    ├── nav2                  # Autonomous navigation
    │   ├── slope_filter      # ปฏิเสธเส้นทางทางลาดชันเกิน 8°
    │   └── roughness_layer   # หลีกเลี่ยงพื้นขรุขระ
    ├── rplidar_ros           # LiDAR driver
    ├── robot_localization    # EKF sensor fusion (IMU + Odometry + Encoder)
    └── micro_ros_agent       # Bridge to microcontrollers

FastAPI                       # REST API สำหรับ mobile app
MQTT Broker (Mosquitto)       # Real-time telemetry
MediaMTX (RTSP Server)        # รับ stream จาก ESP32-CAM → forward ไปแอป
```

### ESP32-CAM
```
Arduino / ESP-IDF
└── Camera streaming (MJPEG over HTTP / RTSP)
└── Wi-Fi connection to RPi hotspot
```

### Mobile App (Flutter)
```
flutter_map                   # แสดงแผนที่ SLAM
flutter_vlc_player            # แสดง video stream
mqtt_client                   # รับ telemetry real-time
http                          # REST API calls
google_maps_flutter           # GPS overlay (optional)
```

---

## 📱 Mobile App Features

### สำหรับครอบครัว (Viewer Mode)
- **Live Video** — ดูภาพจาก ESP32-CAM แบบ real-time
- **Live Map** — แสดงแผนที่ SLAM พร้อมตำแหน่งปัจจุบัน
- **Telemetry Panel** — แบต, ความเร็ว, สถานะระบบ
- **Alert Notifications** — แจ้งเตือนเมื่อวีลแชร์อยู่นิ่งนานผิดปกติ หรือตกจากพื้นที่กำหนด
- **Geofence** — วาดพื้นที่ปลอดภัย แจ้งเตือนเมื่อออกนอกเขต

### สำหรับผู้ใช้ (Control Mode)
- **Virtual Joystick** — บังคับจากแอป (เผื่อมือไม่ถนัด)
- **Destination Mode** — แตะจุดบนแผนที่ให้วีลแชร์ไปเอง
- **Voice Command** — สั่งงานด้วยเสียง (Thai NLP)

---

## 🤖 AI / Smart Features

### 1. SLAM Navigation
- ใช้ **slam_toolbox** สร้าง 2D occupancy grid map
- บันทึกแผนที่ได้ (save/load) เช่น แผนผังบ้าน
- **Nav2** วางแผนเส้นทางและหลบสิ่งกีดขวางอัตโนมัติ
- เปิด `lifelong_mode: true` → map อัปเดตอัตโนมัติเมื่อสภาพแวดล้อมเปลี่ยน

### 2. Obstacle Avoidance + Dynamic Map Update
- LiDAR + Ultrasonic fusion
- **Dynamic Obstacle (real-time)** — คนเดินผ่าน, สัตว์เลี้ยง → Nav2 costmap update ทุก frame หลบได้ทันที
- **Lifelong Mapping (permanent)** — ย้ายเฟอร์นิเจอร์, เพิ่มประตูกั้น → slam_toolbox อัปเดต map ถาวรอัตโนมัติ
- **Emergency Stop** เมื่อมีสิ่งกีดขวางใกล้เกินกำหนด

### 3. Terrain & Slope Handling ⭐
- **IMU (BNO085)** วัดมุมเอียงแบบ real-time
- ทางลาดชันเกิน **8°** → ชะลอความเร็วอัตโนมัติ
- ทางลาดชันเกิน **15°** → หยุดและแจ้งเตือน (อันตราย)
- **Wheel Slip Detection** — encoder ทุกล้อ ถ้า slip → ลด speed, ส่ง alert
- พื้นขรุขระ → Nav2 roughness_layer เลือกเส้นทางที่ราบเรียบกว่าแทน
- ⛔ **บันได: ไม่รองรับ** — วีลแชร์ล้อธรรมดาไม่สามารถทำได้ทางฟิสิกส์

### 4. Fall/Tip Detection ⭐ (จุดเด่นสำหรับการแข่ง)
- ใช้ IMU วัดมุมเอียง
- ถ้าวีลแชร์เอียงเกิน threshold → ส่ง SOS alert ไปแอป
- แนะนำ: เพิ่ม buzzer + LED บนตัวเครื่องด้วย

### 5. Drowsiness / Inactivity Detection ⭐
- ถ้าผู้ใช้นิ่งนานเกิน X นาที + วีลแชร์ไม่เคลื่อนที่
- ส่ง alert ครอบครัวพร้อมภาพ snapshot

### 6. Voice Command (Thai) ⭐
- ใช้ **Vosk** (offline STT) หรือ Whisper.cpp บน RPi 5
- รับคำสั่งภาษาไทย: "ไปห้องน้ำ", "กลับมาที่เดิม", "ขอความช่วยเหลือ"

---

## 📅 Development Phases

### Phase 0 — Hardware Setup (สัปดาห์ 1-2)
- [ ] ประกอบโครงวีลแชร์ + มอเตอร์
- [ ] ติดตั้ง RPi 5, Ubuntu, ROS2
- [ ] ทดสอบ LiDAR driver
- [ ] ทดสอบ Motor control (manual joystick)
- [ ] เชื่อม ESP32-CAM, ทดสอบ stream

### Phase 1 — SLAM & Navigation (สัปดาห์ 3-4)
- [ ] Calibrate odometry + IMU (BNO085)
- [ ] ตั้งค่า EKF sensor fusion (IMU + Odometry + Encoder)
- [ ] สร้าง map ด้วย slam_toolbox (teleop mode)
- [ ] เปิด lifelong_mode ทดสอบ map update อัตโนมัติ
- [ ] ทดสอบ Nav2 autonomous navigation บน map
- [ ] Calibrate slope threshold (8° / 15°)
- [ ] ทดสอบ slope detection บนทางลาดจริง
- [ ] Fine-tune obstacle avoidance + roughness_layer parameters

### Phase 2 — Backend & API (สัปดาห์ 5-6)
- [ ] ตั้ง MQTT Broker
- [ ] ตั้ง MediaMTX RTSP → HLS/WebRTC
- [ ] สร้าง FastAPI endpoints (telemetry, map, snapshot)
- [ ] ทดสอบ latency video stream

### Phase 3 — Mobile App (สัปดาห์ 7-8)
- [ ] UI: Live Map + Video Player
- [ ] Telemetry dashboard
- [ ] Push notification (FCM)
- [ ] Geofence feature
- [ ] Virtual joystick / destination mode

### Phase 4 — AI Features (สัปดาห์ 9-10)
- [ ] Fall/Tip detection (IMU-based) + buzzer/LED alert
- [ ] Slope detection → speed control logic
- [ ] Wheel slip detection → alert
- [ ] Lifelong map update ทดสอบกับสภาพแวดล้อมที่เปลี่ยนแปลง
- [ ] Inactivity alert
- [ ] Voice command (Thai)
- [ ] Integration test ทุก component

### Phase 5 — Testing & Demo Prep (สัปดาห์ 11-12)
- [ ] Field test ในสภาพแวดล้อมจริง
- [ ] Safety test (E-Stop, edge cases)
- [ ] เตรียม demo scenario สำหรับการแข่ง
- [ ] จัดทำ poster / presentation
- [ ] วิดีโอ demo

---

## 🏆 Competition Differentiators

สิ่งที่ทำให้โปรเจกต์นี้โดดเด่น:

1. **Edge AI** — ประมวลผลทุกอย่างบนตัวอุปกรณ์ ไม่ต้องพึ่ง internet (ยกเว้นส่งแจ้งเตือน)
2. **SLAM + Lifelong Mapping** — แผนที่อัปเดตอัตโนมัติเมื่อสภาพแวดล้อมเปลี่ยน ไม่ต้อง remap ใหม่ทุกครั้ง
3. **Terrain-Aware Navigation** — ตรวจจับทางลาด/พื้นขรุขระ ปรับความเร็วอัตโนมัติ ปลอดภัยจริง
4. **Thai Voice Command** — รองรับภาษาไทย เข้าถึงกลุ่มเป้าหมายจริง
5. **Family Monitoring App** — UX ใช้งานง่ายสำหรับผู้สูงอายุ ทั้งฝั่งผู้ใช้และครอบครัว
6. **Proactive Safety Alerts** — Fall detection + Slope alert + Geofence + Inactivity → ไม่ใช่แค่ track แต่ป้องกัน

---

## 📦 Estimated Budget (rough)

| Item | ราคาประมาณ |
|---|---|
| Raspberry Pi 5 (8GB) | 2,500 ฿ |
| RPLIDAR A1M8 | 3,500 ฿ |
| ESP32-CAM | 200 ฿ |
| IMU (BNO085) | 400 ฿ |
| Wheel Encoder × 2 | 300 ฿ |
| Motor + Driver | 1,500 ฿ |
| LiPo Battery 24V | 1,500 ฿ |
| Frame / Wheels / Misc | 2,000 ฿ |
| **รวม** | **~11,900 ฿** |
| **(Optional) RealSense D435i** | *+8,000 ฿* |

---

## 🔗 Key References

- [ROS2 Humble Docs](https://docs.ros.org/en/humble/)
- [Nav2 Documentation](https://navigation.ros.org/)
- [slam_toolbox + Lifelong Mapping](https://github.com/SteveMacenski/slam_toolbox)
- [robot_localization EKF](https://docs.ros.org/en/humble/p/robot_localization/)
- [MediaMTX RTSP Server](https://github.com/bluenviron/mediamtx)
- [Vosk Thai STT](https://alphacephei.com/vosk/models)
- [flutter_map](https://pub.dev/packages/flutter_map)
- [BNO085 Datasheet](https://www.ceva-dsp.com/resource/bno085-datasheet/)
