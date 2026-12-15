[English Version](README_en.md)

# GStreamer-SEI

基于 GStreamer 的视频推流工具，在 H.264/H.265 码流中注入自定义 SEI NAL 单元，可用于传递 CARLA 仿真时间戳。

因为没找到合适的教程，就从头写了……

## 环境

推荐直接使用 pip 版本的 GStreamer bundle：

```bash
pip install gstreamer-bundle opencv-python numpy pyyaml
```

如果需要运行 `demo.py --carla` 或 `carla_camera.py`，还需要安装对应版本的 CARLA Python 包。

或使用官方安装程序 (Windows)：

- [GStreamer MSVC x86_64](https://gstreamer.freedesktop.org/download/) 安装runtime + devel
- 安装时自动设置环境变量 `GSTREAMER_1_0_ROOT_MSVC_X86_64`
- `pip install pygobject pycairo`

## 快速开始

```python
from gst_streaming import GStreamerConfig, GStreamerObject

cfg = GStreamerConfig()
cfg.vcodec = "auto"  # 自动检测 nvh265enc，否则回退 x265enc
cfg.output_mode = "rtsp_server"  # 或 "rtsp" 推到 MediaMTX
cfg.output_host = "0.0.0.0"
cfg.output_port = 8554
cfg.rtsp_mount = "/stream/cam_front_left"
cfg.output_url = "rtsp://127.0.0.1:8554/stream/cam_front_left"

gst = GStreamerObject(cfg)
gst.initialize_pipe()

# 推流 BGRA 帧
gst.send_frame_in_bytes(bgra_bytes)

gst.destroy_pipe()
```

完整示例见 `demo.py`。

## 运行 demo

`demo.py` 支持两种模式：

```bash
python demo.py --video
python demo.py --carla
```

`--video` 默认读取脚本或 EXE 同目录下的视频：

```text
test.mp4
```

默认会启动内置 RTSP Server，监听：

```text
rtsp://0.0.0.0:8554/stream/cam_front_left
```

拉流测试命令：

```bash
ffplay -fflags nobuffer -flags low_delay -framedrop rtsp://127.0.0.1:8554/stream/cam_front_left
```

或：

```bash
gst-launch-1.0 rtspsrc location=rtsp://127.0.0.1:8554/stream/cam_front_left latency=0 drop-on-latency=true buffer-mode=3 ! rtph265depay ! h265parse ! nvh265dec ! d3d11videosink sync=false
```

如果想改回推流到 [MediaMTX](https://github.com/bluenviron/mediamtx)，将 `demo.py` / `GStreamerConfig` 中的输出模式改为：

```python
cfg.output_mode = "rtsp"
cfg.output_url = "rtsp://127.0.0.1:8554/stream/cam_front_left"
```

并先启动 MediaMTX。

## 现有 CARLA 车辆挂载相机

`carla_camera.py` 用于连接已有 CARLA world，查找已存在车辆，并把一个或多个相机 attach 到该车辆上推 RTSP。它不会创建车辆，也不会设置 `fixed_delta_seconds` 或调用 `world.tick()`，适合由其他主控程序负责车辆控制和仿真推进的场景。

默认读取当前目录下的 `config.yaml`：

```bash
python carla_camera.py
```

也可以显式指定配置：

```bash
python carla_camera.py --config config.yaml
```

车辆查找配置示例：

```yaml
vehicle:
  label: Car_001
  model: vehicle.lincoln.mkz_2020
  role_name: car
```

其中 `role_name` 是推荐的匹配字段；如果同一个 world 里有多辆车都匹配，请在配置里填写 `actor_id` 精确指定。`label` 主要用于配置可读性，CARLA actor 默认不一定带这个属性。

相机配置示例：

```yaml
cameras:
  - enable: true
    sensor_type: sensor.camera.rgb
    role_name: car_001_camera_rgb_front_left
    location: { x: 3.0, y: -2.1, z: 1.9 }
    rotation: { pitch: -38.0, yaw: -90.0, roll: 0.0 }
    image_size_x: 1920
    image_size_y: 1080
    sensor_tick: 0.1
    stream:
      mount: /stream/cam_front_left
      label: gst-front-left
```

`sensor_tick` 是相机采样间隔，不是 world tick。多相机时，在 `cameras` 数组里继续追加条目即可；RTSP server 会复用同一个端口，通过不同 mount 输出多路流。

## PyInstaller 打包

仓库提供了 `demo.spec`，用于将 `demo.py` 打包为单文件 exe：

```bash
pyinstaller --noconfirm demo.spec
```

`carla_camera.py` 对应 `carla_camera.spec`：

```bash
pyinstaller --noconfirm carla_camera.spec
```

`carla_camera.spec` 不会把 `config.yaml` 打进 exe；运行时请把 `carla_camera.exe` 和 `config.yaml` 放在同一目录，或从包含 `config.yaml` 的目录启动 exe。该 spec 将 exe 输出到当前目录，而不是默认的 `dist` 目录。

`gst_streaming.py` 会在 `import gi` 前执行：

```python
import gstreamer_libs
gstreamer_libs.setup_python_environment()
```

这用于恢复 `pip install gstreamer-bundle` 在冻结程序中的运行时环境。`demo.spec` 同时会收集以下 GStreamer wheel 包：

- `gstreamer_libs`
- `gstreamer_plugins`
- `gstreamer_plugins_libs`
- `gstreamer_plugins_restricted`
- `gstreamer_plugins_gpl`
- `gstreamer_plugins_gpl_restricted`
- `gstreamer_python`
- `gstreamer_ext_runtime`

在没有 NVIDIA GPU 的机器上，GStreamer 插件扫描或硬件编码器探测可能产生 D3D11 / MediaFoundation 相关 warning。若需要无 GPU 机器稳定运行，建议在 spec 中进一步裁剪不需要的硬件相关插件，或将 `vcodec` 固定为软件编码器 `x265enc`。

## 推流模式

| 模式 | 说明 | 测试状态 |
|---|---|---|
| `udp` | RTP over UDP，无连接低延迟 | AI写的，我没试 |
| `tcp` | RTP over TCP，可靠传输 | 同上 |
| `srt` | SRT 协议，低延迟可靠，适合公网 | 同上 |
| `rtsp` | 使用 `rtspclientsink` 推流到 MediaMTX 等 RTSP 服务器 | 已测试 |
| `rtsp_server` | 本进程启动 `gst-rtsp-server`，客户端直接拉流 | 已测试 |

## SEI 格式

```
起始码:    00 00 00 01
NAL 头:    4E 01     (H.265 PREFIX_SEI, type=39)
          / 06         (H.264 SEI, type=6)
payloadType: C8        (200, 自定义)
payloadSize: 09
payload:    3B + 8 字节 big-endian uint64 纳秒时间戳
```

发送端会在 parser 的 src pad 后注入 SEI。若使用 `vcodec="auto"`，代码会保存实际选择的编码器，避免 H.265 流误注入 H.264 SEI header。

`send_frame_in_bytes()` 始终使用发送时的本地 Unix 时间。CARLA 图像的时间源由 YAML 中的 `stream.sei_use_local_time` 或 Demo 中的 `SEI_USE_LOCAL_TIME` 决定。

- `true`（默认）使用调用发送函数时的本地 Unix 时间。
- `false` 使用 `image.timestamp` 提供的 CARLA 仿真时间。

两种时间戳单位均为纳秒，payload 中不包含时间源标识。

## Windows 日志说明

使用 `gstreamer-bundle` 的 `gst-launch-1.0` 拉流时，可能看到类似：

```text
giolibproxy.dll: 找不到指定的模块
Failed to load module ... giolibproxy.dll
```

这通常是 GIO proxy 模块的依赖警告，对本机 RTSP 拉流一般无影响。

## 解码端 (C++)

从 parser sink pad probe 中解析 SEI 并提取时间戳的参考实现：

```cpp
void parseSei(GstBuffer* buffer)
{
    if (mCodec != "h264" && mCodec != "h265")
        return;

    GstMapInfo map;
    if (!gst_buffer_map(buffer, &map, GST_MAP_READ))
        return;

    const uint8_t* data = map.data;
    size_t size = map.size;
    const size_t headSize = 4 + (mCodec == "h264" ? 1 : 2);

    for (size_t i = 0; i + headSize + 1 + 1 + 9 <= size; ++i) {
        // 搜索 start code: 00 00 00 01
        if (data[i] != 0x00 || data[i + 1] != 0x00 ||
            data[i + 2] != 0x00 || data[i + 3] != 0x01)
            continue;

        // NAL type: H.264 type=6, H.265 type=39/40
        int nalType;
        if (mCodec == "h265") {
            nalType = (data[i + 4] >> 1) & 0x3F;
            if (nalType != 39 && nalType != 40) continue;
        } else {
            nalType = data[i + 4] & 0x1F;
            if (nalType != 6) continue;
        }

        // payloadType 200 (0xC8)
        if (data[i + headSize] != 0xC8) break;
        uint8_t payloadSize = data[i + headSize + 1];
        if (payloadSize != 9) break;

        // EBSP → RBSP: 跳过 emulation prevention 字节 (00 00 03)
        const uint8_t* src = &data[i + headSize + 2];
        uint8_t cleanPayload[64];
        size_t maxSrcLen = size - (i + headSize + 2);
        size_t si = 0, di = 0;
        while (si < maxSrcLen && di < payloadSize) {
            if (si + 3 < maxSrcLen &&
                src[si] == 0x00 && src[si + 1] == 0x00 &&
                src[si + 2] == 0x03 && src[si + 3] <= 0x03) {
                cleanPayload[di++] = src[si++];
                cleanPayload[di++] = src[si++];
                si++;  // skip 0x03
            } else {
                cleanPayload[di++] = src[si++];
            }
        }

        if (di < 9 || cleanPayload[0] != ';') break;

        // 8 字节 big-endian uint64 ns
        uint64_t utcNs = 0;
        for (int j = 0; j < 8; ++j)
            utcNs = (utcNs << 8) | cleanPayload[1 + j];

        // 按 PTS 存储
        uint64_t pts = GST_BUFFER_PTS(buffer);
        {
            std::lock_guard<std::mutex> lock(mSeiMutex);
            mPtsToSeiData[pts] = { utcNs };
        }
        break;  // 每帧仅取第一个 SEI
    }

    gst_buffer_unmap(buffer, &map);
}
```
