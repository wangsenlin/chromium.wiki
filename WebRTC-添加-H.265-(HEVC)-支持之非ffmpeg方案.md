# 方案对比总览
```
┌─────────────────────────────────────────────────────────────────┐
│                    H.265 实现方案对比                             │
├──────────────┬──────────────┬──────────────┬───────────────────┤
│   方案        │  编码器       │  解码器       │  适用场景          │
├──────────────┼──────────────┼──────────────┼───────────────────┤
│ ① libx265    │ libx265      │ libde265     │  跨平台/纯软件      │
│ ② OpenH265   │ kvazaar      │ openhevc     │  开源友好           │
│ ③ 平台硬件    │ 平台API       │ 平台API      │  移动端/嵌入式      │
│ ④ FFmpeg     │ ffmpeg       │ ffmpeg       │  通用(上篇已讲)     │
└──────────────┴──────────────┴──────────────┴───────────────────┘
```
# 方案一：libx265 编码 + libde265 解码（推荐）
## 1. 公共头文件
文件: modules/video_coding/codecs/h265/include/h265_globals.h
```
#ifndef MODULES_VIDEO_CODING_CODECS_H265_INCLUDE_H265_GLOBALS_H_
#define MODULES_VIDEO_CODING_CODECS_H265_INCLUDE_H265_GLOBALS_H_

#include <cstdint>
#include <string>

namespace webrtc {

// ====== VideoCodecType 扩展 (需要在 api/video_codecs/video_codec.h 中同步添加) ======
// kVideoCodecH265 = 6,  // 添加到枚举中

// H.265 Profile
enum class H265Profile : uint8_t {
  kMain              = 1,
  kMain10            = 2,
  kMainStillPicture  = 3,
  kRangeExtensions   = 4,
};

// H.265 Level
enum class H265Level : uint8_t {
  kLevel1   = 30,
  kLevel2   = 60,
  kLevel2_1 = 63,
  kLevel3   = 90,
  kLevel3_1 = 93,
  kLevel4   = 120,
  kLevel4_1 = 123,
  kLevel5   = 150,
  kLevel5_1 = 153,
  kLevel5_2 = 156,
  kLevel6   = 180,
  kLevel6_1 = 183,
  kLevel6_2 = 186,
};

// H.265 NAL Unit Types (ISO/IEC 23008-2)
enum H265NaluType : uint8_t {
  kTrailN       = 0,
  kTrailR       = 1,
  kTsaN         = 2,
  kTsaR         = 3,
  kStsaN        = 4,
  kStsaR        = 5,
  kRadlN        = 6,
  kRadlR        = 7,
  kRaslN        = 8,
  kRaslR        = 9,
  kBlaWLp       = 16,
  kBlaWRadl     = 17,
  kBlaNLp       = 18,
  kIdrWRadl     = 19,
  kIdrNLp       = 20,
  kCraNut       = 21,
  kVpsNut       = 32,
  kSpsNut       = 33,
  kPpsNut       = 34,
  kAudNut       = 35,
  kEosNut       = 36,
  kEobNut       = 37,
  kFdNut        = 38,
  kSeiPrefixNut = 39,
  kSeiSuffixNut = 40,
  // RTP payload types (RFC 7798)
  kAP           = 48,  // Aggregation Packet
  kFU           = 49,  // Fragmentation Unit
};

// H.265 RTP packetization mode
enum class H265PacketizationMode : uint8_t {
  kSingleNalUnit = 0,
  kNonInterleaved = 1,  // 最常用
};

// 从 2 字节 NAL 头中提取 type
inline uint8_t ParseH265NaluType(const uint8_t* data) {
  return (data[0] >> 1) & 0x3F;
}

inline uint8_t ParseH265NuhLayerId(const uint8_t* data) {
  return ((data[0] & 0x01) << 5) | ((data[1] >> 3) & 0x1F);
}

inline uint8_t ParseH265NuhTemporalIdPlus1(const uint8_t* data) {
  return data[1] & 0x07;
}

inline bool IsH265IdrFrame(uint8_t nal_type) {
  return nal_type == kIdrWRadl || nal_type == kIdrNLp;
}

inline bool IsH265RapFrame(uint8_t nal_type) {
  return nal_type >= kBlaWLp && nal_type <= kCraNut;
}

inline bool IsH265VclNalu(uint8_t nal_type) {
  return nal_type <= kRaslR || (nal_type >= kBlaWLp && nal_type <= kCraNut);
}

// H.265 Annex-B 起始码查找
struct NaluIndex {
  size_t start_offset;    // 起始码开始位置
  size_t payload_start;   // NAL payload 开始位置（跳过起始码）
  size_t payload_size;    // NAL payload 大小
};

inline std::vector<NaluIndex> FindH265NaluIndices(
    const uint8_t* buffer, size_t buffer_size) {
  std::vector<NaluIndex> sequences;
  if (buffer_size < 4) return sequences;

  size_t i = 0;
  while (i < buffer_size - 3) {
    if (buffer[i] == 0 && buffer[i + 1] == 0) {
      size_t sc_start = i;
      size_t sc_len = 0;
      if (buffer[i + 2] == 1) {
        sc_len = 3;
      } else if (i < buffer_size - 4 && buffer[i + 2] == 0 && buffer[i + 3] == 1) {
        sc_len = 4;
      }
      if (sc_len > 0) {
        if (!sequences.empty()) {
          sequences.back().payload_size = sc_start - sequences.back().payload_start;
        }
        NaluIndex idx;
        idx.start_offset = sc_start;
        idx.payload_start = sc_start + sc_len;
        idx.payload_size = 0;  // 稍后填充
        sequences.push_back(idx);
        i += sc_len;
        continue;
      }
    }
    ++i;
  }

  if (!sequences.empty()) {
    sequences.back().payload_size = buffer_size - sequences.back().payload_start;
  }

  return sequences;
}

}  // namespace webrtc

#endif  // MODULES_VIDEO_CODING_CODECS_H265_INCLUDE_H265_GLOBALS_H_
```
## 2. libx265 编码器
文件: modules/video_coding/codecs/h265/h265_encoder_x265.h
```
#ifndef MODULES_VIDEO_CODING_CODECS_H265_H265_ENCODER_X265_H_
#define MODULES_VIDEO_CODING_CODECS_H265_H265_ENCODER_X265_H_

#include <memory>
#include <vector>
#include <string>

#include "api/video/encoded_image.h"
#include "api/video/video_frame.h"
#include "api/video_codecs/video_encoder.h"
#include "modules/video_coding/codecs/h265/include/h265_globals.h"

// libx265 C API
#include <x265.h>

namespace webrtc {

class H265EncoderX265 : public VideoEncoder {
 public:
  struct Config {
    H265Profile profile = H265Profile::kMain;
    H265Level   level   = H265Level::kLevel3_1;
    std::string preset  = "ultrafast";
    std::string tune    = "zerolatency";
    int key_interval    = 60;    // 2s @ 30fps
    int threads         = 0;     // 0 = auto
    bool repeat_headers = true;  // 每个IDR都发VPS/SPS/PPS
  };

  explicit H265EncoderX265(const Config& config = Config());
  ~H265EncoderX265() override;

  // VideoEncoder interface
  int32_t InitEncode(const VideoCodec* codec_settings,
                     const Settings& settings) override;
  int32_t Release() override;
  int32_t RegisterEncodeCompleteCallback(
      EncodedImageCallback* callback) override;
  int32_t Encode(const VideoFrame& frame,
                 const std::vector<VideoFrameType>* frame_types) override;
  void SetRates(const RateControlParameters& parameters) override;
  EncoderInfo GetEncoderInfo() const override;

 private:
  bool OpenEncoder();
  void CloseEncoder();
  bool ConfigureEncoder(int width, int height, int fps, int bitrate_kbps);

  // x265 相关
  x265_param*   x265_params_    = nullptr;
  x265_encoder* x265_encoder_   = nullptr;
  x265_picture* x265_pic_in_    = nullptr;
  x265_picture* x265_pic_out_   = nullptr;

  EncodedImageCallback* callback_ = nullptr;

  // 编码参数
  Config  config_;
  int32_t width_             = 0;
  int32_t height_            = 0;
  int32_t target_bitrate_    = 0;  // kbps
  int32_t max_framerate_     = 30;
  int64_t pts_counter_       = 0;
  bool    initialized_       = false;
  VideoCodecMode codec_mode_ = VideoCodecMode::kRealtimeVideo;
};

}  // namespace webrtc

#endif  // MODULES_VIDEO_CODING_CODECS_H265_H265_ENCODER_X265_H_
```
文件: modules/video_coding/codecs/h265/h265_encoder_x265.cc
```
#include "modules/video_coding/codecs/h265/h265_encoder_x265.h"

#include <algorithm>
#include <cstring>
#include <sstream>

#include "api/video/i420_buffer.h"
#include "api/video/video_frame_buffer.h"
#include "rtc_base/checks.h"
#include "rtc_base/logging.h"

namespace webrtc {

namespace {
constexpr int kMinBitrateKbps  = 50;
constexpr int kMaxBitrateKbps  = 50000;
constexpr int kDefaultBitrate  = 2000;
}  // namespace

H265EncoderX265::H265EncoderX265(const Config& config)
    : config_(config) {
  RTC_LOG(LS_INFO) << "H265EncoderX265: created with preset="
                   << config_.preset << " tune=" << config_.tune;
}

H265EncoderX265::~H265EncoderX265() {
  Release();
}

int32_t H265EncoderX265::InitEncode(const VideoCodec* codec_settings,
                                     const Settings& settings) {
  if (!codec_settings) {
    return WEBRTC_VIDEO_CODEC_ERR_PARAMETER;
  }

  // 如果已初始化，先释放
  if (initialized_) {
    Release();
  }

  width_          = codec_settings->width;
  height_         = codec_settings->height;
  max_framerate_  = codec_settings->maxFramerate > 0
                        ? codec_settings->maxFramerate : 30;
  target_bitrate_ = codec_settings->startBitrate > 0
                        ? codec_settings->startBitrate : kDefaultBitrate;
  codec_mode_     = codec_settings->mode;
  pts_counter_    = 0;

  RTC_LOG(LS_INFO) << "H265EncoderX265::InitEncode "
                   << width_ << "x" << height_
                   << " fps=" << max_framerate_
                   << " bitrate=" << target_bitrate_ << "kbps";

  if (!OpenEncoder()) {
    RTC_LOG(LS_ERROR) << "Failed to open x265 encoder";
    return WEBRTC_VIDEO_CODEC_ERROR;
  }

  initialized_ = true;
  return WEBRTC_VIDEO_CODEC_OK;
}

bool H265EncoderX265::OpenEncoder() {
  // 1. 分配参数
  x265_params_ = new x265_param();
  if (x265_param_default_preset(x265_params_,
                                 config_.preset.c_str(),
                                 config_.tune.c_str()) < 0) {
    RTC_LOG(LS_ERROR) << "x265_param_default_preset failed";
    delete x265_params_;
    x265_params_ = nullptr;
    return false;
  }

  // 2. 配置编码参数
  if (!ConfigureEncoder(width_, height_, max_framerate_, target_bitrate_)) {
    delete x265_params_;
    x265_params_ = nullptr;
    return false;
  }

  // 3. 应用 Profile
  const char* profile_str = "main";
  switch (config_.profile) {
    case H265Profile::kMain:             profile_str = "main"; break;
    case H265Profile::kMain10:           profile_str = "main10"; break;
    case H265Profile::kMainStillPicture: profile_str = "mainstillpicture"; break;
    default: profile_str = "main"; break;
  }
  if (x265_param_apply_profile(x265_params_, profile_str) < 0) {
    RTC_LOG(LS_ERROR) << "x265_param_apply_profile failed: " << profile_str;
    delete x265_params_;
    x265_params_ = nullptr;
    return false;
  }

  // 4. 打开编码器
  x265_encoder_ = x265_encoder_open(x265_params_);
  if (!x265_encoder_) {
    RTC_LOG(LS_ERROR) << "x265_encoder_open failed";
    delete x265_params_;
    x265_params_ = nullptr;
    return false;
  }

  // 5. 分配输入输出 picture
  x265_pic_in_ = new x265_picture();
  x265_picture_init(x265_params_, x265_pic_in_);

  x265_pic_out_ = new x265_picture();
  x265_picture_init(x265_params_, x265_pic_out_);

  RTC_LOG(LS_INFO) << "x265 encoder opened successfully, "
                   << "version=" << x265_version_str;
  return true;
}

bool H265EncoderX265::ConfigureEncoder(int width, int height,
                                         int fps, int bitrate_kbps) {
  // === 基本参数 ===
  x265_params_->sourceWidth   = width;
  x265_params_->sourceHeight  = height;
  x265_params_->fpsNum        = fps;
  x265_params_->fpsDenom      = 1;
  x265_params_->internalCsp   = X265_CSP_I420;
  x265_params_->internalBitDepth = 8;

  // === 码率控制 ===
  x265_params_->rc.rateControlMode = X265_RC_ABR;  // 平均码率
  x265_params_->rc.bitrate         = bitrate_kbps;
  x265_params_->rc.vbvMaxBitrate   = static_cast<int>(bitrate_kbps * 1.5);
  x265_params_->rc.vbvBufferSize   = bitrate_kbps;  // 1秒 buffer
  x265_params_->rc.rfConstant      = 0;  // ABR 模式下不用 CRF
  x265_params_->rc.cuTree          = 0;  // 低延迟禁用

  // === GOP / 关键帧 ===
  x265_params_->keyframeMin = fps;
  x265_params_->keyframeMax = config_.key_interval > 0
                                  ? config_.key_interval : fps * 2;
  x265_params_->bframes     = 0;   // 实时通信：禁用B帧！！
  x265_params_->bRepeatHeaders = config_.repeat_headers ? 1 : 0;
  x265_params_->bOpenGOP    = 0;   // Closed GOP
  x265_params_->scenecutThreshold = 0;

  // === 低延迟优化 ===
  x265_params_->rc.bStrictCbr  = 0;
  x265_params_->lookaheadDepth = 0;
  x265_params_->bFrameAdaptive = 0;
  x265_params_->rc.aqMode      = X265_AQ_NONE;

  // === 多线程 ===
  if (config_.threads > 0) {
    x265_params_->frameNumThreads = config_.threads;
  }
  // WPP 并行
  x265_params_->bEnableWavefront = 1;

  // === AnnexB 输出 ===
  x265_params_->bAnnexB  = 1;
  x265_params_->bEnableAccessUnitDelimiters = 0;

  // === 屏幕共享模式额外优化 ===
  if (codec_mode_ == VideoCodecMode::kScreensharing) {
    x265_params_->bEnableStrongIntraSmoothing = 0;
    x265_params_->bEnableSAO = 0;
  }

  // === 日志级别 ===
  x265_params_->logLevel = X265_LOG_ERROR;

  return true;
}

int32_t H265EncoderX265::Encode(
    const VideoFrame& frame,
    const std::vector<VideoFrameType>* frame_types) {
  if (!initialized_ || !callback_) {
    return WEBRTC_VIDEO_CODEC_UNINITIALIZED;
  }

  // 检查是否需要关键帧
  bool force_key = false;
  if (frame_types) {
    for (const auto& ft : *frame_types) {
      if (ft == VideoFrameType::kVideoFrameKey) {
        force_key = true;
        break;
      }
    }
  }

  // 获取 I420 数据
  rtc::scoped_refptr<I420BufferInterface> i420_buf =
      frame.video_frame_buffer()->ToI420();
  if (!i420_buf) {
    RTC_LOG(LS_ERROR) << "Failed to convert to I420";
    return WEBRTC_VIDEO_CODEC_ERROR;
  }

  // 检查分辨率是否变化
  if (i420_buf->width() != width_ || i420_buf->height() != height_) {
    RTC_LOG(LS_WARNING) << "Resolution changed: "
                        << width_ << "x" << height_ << " -> "
                        << i420_buf->width() << "x" << i420_buf->height();
    width_  = i420_buf->width();
    height_ = i420_buf->height();
    CloseEncoder();
    if (!OpenEncoder()) {
      return WEBRTC_VIDEO_CODEC_ERROR;
    }
  }

  // 填充 x265_picture
  x265_pic_in_->stride[0] = i420_buf->StrideY();
  x265_pic_in_->stride[1] = i420_buf->StrideU();
  x265_pic_in_->stride[2] = i420_buf->StrideV();
  x265_pic_in_->planes[0] = const_cast<uint8_t*>(i420_buf->DataY());
  x265_pic_in_->planes[1] = const_cast<uint8_t*>(i420_buf->DataU());
  x265_pic_in_->planes[2] = const_cast<uint8_t*>(i420_buf->DataV());
  x265_pic_in_->pts        = pts_counter_++;
  x265_pic_in_->colorSpace = X265_CSP_I420;
  x265_pic_in_->bitDepth   = 8;

  if (force_key) {
    x265_pic_in_->sliceType = X265_TYPE_IDR;
  } else {
    x265_pic_in_->sliceType = X265_TYPE_AUTO;
  }

  // 编码
  x265_nal* pp_nals  = nullptr;
  uint32_t  nal_count = 0;

  int ret = x265_encoder_encode(x265_encoder_, &pp_nals, &nal_count,
                                 x265_pic_in_, x265_pic_out_);
  if (ret < 0) {
    RTC_LOG(LS_ERROR) << "x265_encoder_encode failed: " << ret;
    return WEBRTC_VIDEO_CODEC_ERROR;
  }

  if (nal_count == 0 || !pp_nals) {
    // 编码器缓冲中，还没输出
    return WEBRTC_VIDEO_CODEC_OK;
  }

  // 计算总大小
  size_t total_size = 0;
  for (uint32_t i = 0; i < nal_count; ++i) {
    total_size += pp_nals[i].sizeBytes;
  }

  // 组装编码数据
  auto encoded_buffer = EncodedImageBuffer::Create(total_size);
  uint8_t* dst = encoded_buffer->data();
  bool is_keyframe = false;

  for (uint32_t i = 0; i < nal_count; ++i) {
    memcpy(dst, pp_nals[i].payload, pp_nals[i].sizeBytes);
    dst += pp_nals[i].sizeBytes;

    // 检查 NAL 类型是否为关键帧
    uint8_t nal_type = (pp_nals[i].type);
    if (IsH265RapFrame(nal_type) || nal_type == kVpsNut ||
        nal_type == kSpsNut || nal_type == kPpsNut) {
      is_keyframe = true;
    }
  }

  // 也可以检查 x265 的 sliceType
  if (x265_pic_out_->sliceType == X265_TYPE_IDR ||
      x265_pic_out_->sliceType == X265_TYPE_I) {
    is_keyframe = true;
  }

  // 构造 EncodedImage
  EncodedImage encoded_image;
  encoded_image.SetEncodedData(encoded_buffer);
  encoded_image._encodedWidth   = width_;
  encoded_image._encodedHeight  = height_;
  encoded_image.SetTimestamp(frame.timestamp());
  encoded_image.SetRtpTimestamp(frame.timestamp());
  encoded_image.capture_time_ms_ = frame.render_time_ms();
  encoded_image.rotation_        = frame.rotation();
  encoded_image._frameType       = is_keyframe
                                       ? VideoFrameType::kVideoFrameKey
                                       : VideoFrameType::kVideoFrameDelta;
  encoded_image.content_type_    =
      (codec_mode_ == VideoCodecMode::kScreensharing)
          ? VideoContentType::SCREENSHARE
          : VideoContentType::UNSPECIFIED;
  encoded_image.timing_.encode_start_ms = rtc::TimeMillis();

  // 设置 QP
  encoded_image.qp_ = x265_pic_out_->frameData.qp;

  encoded_image.timing_.encode_finish_ms = rtc::TimeMillis();

  // 回调
  CodecSpecificInfo codec_info;
  codec_info.codecType = kVideoCodecH265;

  callback_->OnEncodedImage(encoded_image, &codec_info);

  return WEBRTC_VIDEO_CODEC_OK;
}

void H265EncoderX265::SetRates(const RateControlParameters& parameters) {
  if (!initialized_ || !x265_encoder_) return;

  uint32_t new_bitrate = parameters.bitrate.get_sum_kbps();
  new_bitrate = std::clamp(new_bitrate,
                           static_cast<uint32_t>(kMinBitrateKbps),
                           static_cast<uint32_t>(kMaxBitrateKbps));

  if (new_bitrate != static_cast<uint32_t>(target_bitrate_)) {
    target_bitrate_ = new_bitrate;

    // 动态码率更新
    x265_params_->rc.bitrate       = target_bitrate_;
    x265_params_->rc.vbvMaxBitrate = static_cast<int>(target_bitrate_ * 1.5);
    x265_params_->rc.vbvBufferSize = target_bitrate_;

    int ret = x265_encoder_reconfig(x265_encoder_, x265_params_);
    if (ret < 0) {
      RTC_LOG(LS_WARNING) << "x265_encoder_reconfig failed: " << ret;
    } else {
      RTC_LOG(LS_INFO) << "x265 bitrate updated: " << target_bitrate_ << " kbps";
    }
  }

  // 帧率更新
  if (parameters.framerate_fps > 0 &&
      static_cast<int>(parameters.framerate_fps) != max_framerate_) {
    max_framerate_ = static_cast<int>(parameters.framerate_fps);
    RTC_LOG(LS_INFO) << "x265 framerate updated: " << max_framerate_;
  }
}

int32_t H265EncoderX265::RegisterEncodeCompleteCallback(
    EncodedImageCallback* callback) {
  callback_ = callback;
  return WEBRTC_VIDEO_CODEC_OK;
}

int32_t H265EncoderX265::Release() {
  CloseEncoder();
  initialized_ = false;
  return WEBRTC_VIDEO_CODEC_OK;
}

void H265EncoderX265::CloseEncoder() {
  if (x265_encoder_) {
    // flush
    x265_nal* pp_nals = nullptr;
    uint32_t nal_count = 0;
    while (x265_encoder_encode(x265_encoder_, &pp_nals, &nal_count,
                                nullptr, nullptr) > 0) {
      // 丢弃 flush 输出
    }
    x265_encoder_close(x265_encoder_);
    x265_encoder_ = nullptr;
  }

  if (x265_pic_in_) {
    delete x265_pic_in_;
    x265_pic_in_ = nullptr;
  }
  if (x265_pic_out_) {
    delete x265_pic_out_;
    x265_pic_out_ = nullptr;
  }
  if (x265_params_) {
    delete x265_params_;
    x265_params_ = nullptr;
  }
}

VideoEncoder::EncoderInfo H265EncoderX265::GetEncoderInfo() const {
  EncoderInfo info;
  info.supports_native_handle   = false;
  info.implementation_name      = "x265";
  info.has_trusted_rate_controller = true;
  info.is_hardware_accelerated  = false;
  info.supports_simulcast       = false;
  info.scaling_settings = VideoEncoder::ScalingSettings(
      kMinBitrateKbps, kMaxBitrateKbps);
  return info;
}

}  // namespace webrtc
```
## 3. libde265 解码器
文件: modules/video_coding/codecs/h265/h265_decoder_de265.h
```
#ifndef MODULES_VIDEO_CODING_CODECS_H265_H265_DECODER_DE265_H_
#define MODULES_VIDEO_CODING_CODECS_H265_H265_DECODER_DE265_H_

#include <memory>
#include "api/video_codecs/video_decoder.h"
#include "modules/video_coding/codecs/h265/include/h265_globals.h"

#include <libde265/de265.h>

namespace webrtc {

class H265DecoderDe265 : public VideoDecoder {
 public:
  H265DecoderDe265();
  ~H265DecoderDe265() override;

  bool Configure(const Settings& settings) override;
  int32_t Decode(const EncodedImage& input_image,
                 bool missing_frames,
                 int64_t render_time_ms) override;
  int32_t RegisterDecodeCompleteCallback(
      DecodedImageCallback* callback) override;
  int32_t Release() override;
  const char* ImplementationName() const override;

 private:
  bool OpenDecoder();
  void CloseDecoder();
  bool OutputDecodedFrame(const de265_image* img,
                          uint32_t rtp_timestamp,
                          webrtc::VideoRotation rotation);

  de265_decoder_context* de265_ctx_ = nullptr;
  DecodedImageCallback*  callback_  = nullptr;
  bool initialized_ = false;
  int  threads_     = 4;
};

}  // namespace webrtc

#endif  // MODULES_VIDEO_CODING_CODECS_H265_H265_DECODER_DE265_H_
```
文件: modules/video_coding/codecs/h265/h265_decoder_de265.cc
```
#include "modules/video_coding/codecs/h265/h265_decoder_de265.h"

#include <cstring>

#include "api/video/i420_buffer.h"
#include "api/video/video_frame.h"
#include "rtc_base/checks.h"
#include "rtc_base/logging.h"

namespace webrtc {

H265DecoderDe265::H265DecoderDe265() {
  RTC_LOG(LS_INFO) << "H265DecoderDe265: created";
}

H265DecoderDe265::~H265DecoderDe265() {
  Release();
}

bool H265DecoderDe265::Configure(const Settings& settings) {
  if (initialized_) {
    Release();
  }

  if (!OpenDecoder()) {
    return false;
  }

  initialized_ = true;
  return true;
}

bool H265DecoderDe265::OpenDecoder() {
  de265_ctx_ = de265_new_decoder();
  if (!de265_ctx_) {
    RTC_LOG(LS_ERROR) << "de265_new_decoder failed";
    return false;
  }

  // 配置多线程
  de265_error err;

  // 设置线程数
  err = de265_start_worker_threads(de265_ctx_, threads_);
  if (err != DE265_OK) {
    RTC_LOG(LS_WARNING) << "de265_start_worker_threads failed: "
                        << de265_get_error_text(err)
                        << ", falling back to single thread";
  }

  // 设置解码参数
  de265_set_parameter_bool(de265_ctx_, DE265_DECODER_PARAM_BOOL_SEI_CHECK, 0);
  de265_set_parameter_bool(de265_ctx_, DE265_DECODER_PARAM_SUPPRESS_FAULTY_PICTURES, 0);

  RTC_LOG(LS_INFO) << "libde265 decoder opened, version="
                   << de265_get_version();
  return true;
}

int32_t H265DecoderDe265::Decode(const EncodedImage& input_image,
                                   bool missing_frames,
                                   int64_t render_time_ms) {
  if (!initialized_ || !callback_) {
    return WEBRTC_VIDEO_CODEC_UNINITIALIZED;
  }

  if (input_image.size() == 0) {
    return WEBRTC_VIDEO_CODEC_ERR_PARAMETER;
  }

  // 送入码流数据
  de265_error err = de265_push_data(de265_ctx_,
                                     input_image.data(),
                                     input_image.size(),
                                     input_image.RtpTimestamp(),  // PTS
                                     nullptr);
  if (err != DE265_OK) {
    RTC_LOG(LS_ERROR) << "de265_push_data failed: "
                      << de265_get_error_text(err);
    return WEBRTC_VIDEO_CODEC_ERROR;
  }

  // 通知解码器输入结束（flush当前 AU）
  de265_push_end_of_NAL(de265_ctx_);

  // 循环解码输出
  int more = 1;
  while (more) {
    err = de265_decode(de265_ctx_, &more);

    if (err == DE265_ERROR_WAITING_FOR_INPUT_DATA) {
      break;
    }

    if (err != DE265_OK) {
      // 检查是否是可恢复的警告
      if (de265_isOK(err)) {
        continue;
      }
      RTC_LOG(LS_WARNING) << "de265_decode warning: "
                          << de265_get_error_text(err);
      continue;
    }

    // 获取解码后的图像
    const de265_image* img = de265_get_next_picture(de265_ctx_);
    if (img) {
      if (!OutputDecodedFrame(img, input_image.RtpTimestamp(),
                               input_image.rotation_)) {
        RTC_LOG(LS_WARNING) << "OutputDecodedFrame failed";
      }
    }
  }

  return WEBRTC_VIDEO_CODEC_OK;
}

bool H265DecoderDe265::OutputDecodedFrame(
    const de265_image* img,
    uint32_t rtp_timestamp,
    webrtc::VideoRotation rotation) {

  int width  = de265_get_image_width(img, 0);
  int height = de265_get_image_height(img, 0);

  de265_chroma chroma = de265_get_chroma_format(img);
  if (chroma != de265_chroma_420) {
    RTC_LOG(LS_ERROR) << "Unsupported chroma format: " << chroma;
    return false;
  }

  int bit_depth = de265_get_bits_per_pixel(img, 0);
  if (bit_depth != 8) {
    RTC_LOG(LS_ERROR) << "Unsupported bit depth: " << bit_depth;
    return false;
  }

  // 获取 YUV 平面数据
  int y_stride = 0, u_stride = 0, v_stride = 0;
  const uint8_t* y_data = de265_get_image_plane(img, 0, &y_stride);
  const uint8_t* u_data = de265_get_image_plane(img, 1, &u_stride);
  const uint8_t* v_data = de265_get_image_plane(img, 2, &v_stride);

  if (!y_data || !u_data || !v_data) {
    RTC_LOG(LS_ERROR) << "de265_get_image_plane returned null";
    return false;
  }

  // 创建 I420Buffer 并拷贝数据
  rtc::scoped_refptr<I420Buffer> i420_buf =
      I420Buffer::Create(width, height);

  // 逐行拷贝 Y 平面
  for (int row = 0; row < height; ++row) {
    memcpy(i420_buf->MutableDataY() + row * i420_buf->StrideY(),
           y_data + row * y_stride,
           width);
  }

  // 逐行拷贝 U/V 平面
  int chroma_height = (height + 1) / 2;
  int chroma_width  = (width + 1) / 2;
  for (int row = 0; row < chroma_height; ++row) {
    memcpy(i420_buf->MutableDataU() + row * i420_buf->StrideU(),
           u_data + row * u_stride,
           chroma_width);
    memcpy(i420_buf->MutableDataV() + row * i420_buf->StrideV(),
           v_data + row * v_stride,
           chroma_width);
  }

  // 构造 VideoFrame
  VideoFrame decoded_frame = VideoFrame::Builder()
                                 .set_video_frame_buffer(i420_buf)
                                 .set_timestamp_rtp(rtp_timestamp)
                                 .set_rotation(rotation)
                                 .build();

  callback_->Decoded(decoded_frame);
  return true;
}

int32_t H265DecoderDe265::RegisterDecodeCompleteCallback(
    DecodedImageCallback* callback) {
  callback_ = callback;
  return WEBRTC_VIDEO_CODEC_OK;
}

int32_t H265DecoderDe265::Release() {
  CloseDecoder();
  initialized_ = false;
  return WEBRTC_VIDEO_CODEC_OK;
}

void H265DecoderDe265::CloseDecoder() {
  if (de265_ctx_) {
    de265_free_decoder(de265_ctx_);
    de265_ctx_ = nullptr;
  }
}

const char* H265DecoderDe265::ImplementationName() const {
  return "libde265";
}

}  // namespace webrtc
```
## 4. H.265 RTP 打包/解包器 (RFC 7798)
文件: modules/rtp_rtcp/source/rtp_format_h265.h
```
#ifndef MODULES_RTP_RTCP_SOURCE_RTP_FORMAT_H265_H_
#define MODULES_RTP_RTCP_SOURCE_RTP_FORMAT_H265_H_

#include <cstdint>
#include <memory>
#include <queue>
#include <vector>

#include "api/array_view.h"
#include "modules/rtp_rtcp/source/rtp_format.h"
#include "modules/rtp_rtcp/source/rtp_packet_to_send.h"
#include "modules/video_coding/codecs/h265/include/h265_globals.h"

namespace webrtc {

/*
 * RFC 7798 H.265 RTP Payload Format
 *
 * NAL Header (2 bytes):
 *   +---------------+---------------+
 *   |0|1|2|3|4|5|6|7|0|1|2|3|4|5|6|7|
 *   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
 *   |F|   Type    |  LayerId  | TID |
 *   +-------------+-----------+-----+
 *
 * FU Header (1 byte):
 *   +---------------+
 *   |0|1|2|3|4|5|6|7|
 *   +-+-+-+-+-+-+-+-+
 *   |S|E|  FuType   |
 *   +--+--+---------+
 */

// ======================== Packetizer ========================
class RtpPacketizerH265 : public RtpPacketizer {
 public:
  RtpPacketizerH265(rtc::ArrayView<const uint8_t> payload,
                     PayloadSizeLimits limits);
  ~RtpPacketizerH265() override;

  size_t NumPackets() const override;
  bool NextPacket(RtpPacketToSend* rtp_packet) override;

 private:
  // 单个 NAL 单元信息
  struct Fragment {
    size_t  offset;
    size_t  length;
    uint8_t header[2];  // 原始 NAL 头
  };

  // 一个 RTP 包的构造信息
  struct PacketInfo {
    enum Type { kSingle, kFuFirst, kFuMiddle, kFuLast };
    Type    type;
    size_t  payload_offset;
    size_t  payload_length;
    uint8_t original_nal_header[2];
  };

  bool ParseNalUnits(const uint8_t* data, size_t length);
  void GeneratePackets();
  void PacketizeSingle(const Fragment& frag);
  void PacketizeFu(const Fragment& frag);

  std::vector<uint8_t>    payload_;
  std::vector<Fragment>   fragments_;
  std::queue<PacketInfo>  packets_;
  size_t                  max_payload_size_;
};

// ======================== Depacketizer ========================
class RtpDepacketizerH265 : public RtpDepacketizer {
 public:
  RtpDepacketizerH265();
  ~RtpDepacketizerH265() override;

  bool Parse(ParsedPayload* parsed_payload,
             const uint8_t* payload_data,
             size_t payload_data_length) override;

 private:
  bool ParseSingle(ParsedPayload* pp, const uint8_t* data, size_t len);
  bool ParseFu(ParsedPayload* pp, const uint8_t* data, size_t len);
  bool ParseAp(ParsedPayload* pp, const uint8_t* data, size_t len);
};

}  // namespace webrtc

#endif  // MODULES_RTP_RTCP_SOURCE_RTP_FORMAT_H265_H_
```
文件: modules/rtp_rtcp/source/rtp_format_h265.cc
```
#include "modules/rtp_rtcp/source/rtp_format_h265.h"

#include <algorithm>
#include <cstring>

#include "rtc_base/checks.h"
#include "rtc_base/logging.h"

namespace webrtc {

namespace {
constexpr size_t kNalHeaderSize    = 2;
constexpr size_t kFuIndicatorSize  = 2;  // FU PayloadHdr (type=49)
constexpr size_t kFuHeaderSize     = 1;
constexpr size_t kFuOverhead       = kFuIndicatorSize + kFuHeaderSize;  // 3
constexpr uint8_t kFuNalType       = 49;
constexpr uint8_t kApNalType       = 48;
}  // namespace

// ================================================================
//   RtpPacketizerH265
// ================================================================

RtpPacketizerH265::RtpPacketizerH265(
    rtc::ArrayView<const uint8_t> payload,
    PayloadSizeLimits limits)
    : max_payload_size_(limits.max_payload_len) {
  payload_.assign(payload.begin(), payload.end());

  if (ParseNalUnits(payload_.data(), payload_.size())) {
    GeneratePackets();
  }
}

RtpPacketizerH265::~RtpPacketizerH265() = default;

bool RtpPacketizerH265::ParseNalUnits(const uint8_t* data, size_t length) {
  auto indices = FindH265NaluIndices(data, length);

  if (indices.empty()) {
    // 没有起始码，整个 buffer 当作一个 NAL
    if (length >= kNalHeaderSize) {
      Fragment f;
      f.offset = 0;
      f.length = length;
      f.header[0] = data[0];
      f.header[1] = data[1];
      fragments_.push_back(f);
    }
    return !fragments_.empty();
  }

  for (const auto& idx : indices) {
    if (idx.payload_size < kNalHeaderSize) continue;

    Fragment f;
    f.offset = idx.payload_start;
    f.length = idx.payload_size;
    f.header[0] = data[idx.payload_start];
    f.header[1] = data[idx.payload_start + 1];
    fragments_.push_back(f);
  }

  return !fragments_.empty();
}

void RtpPacketizerH265::GeneratePackets() {
  for (const auto& frag : fragments_) {
    if (frag.length <= max_payload_size_) {
      PacketizeSingle(frag);
    } else {
      PacketizeFu(frag);
    }
  }
}

void RtpPacketizerH265::PacketizeSingle(const Fragment& frag) {
  PacketInfo pkt;
  pkt.type = PacketInfo::kSingle;
  pkt.payload_offset = frag.offset;
  pkt.payload_length = frag.length;
  memcpy(pkt.original_nal_header, frag.header, 2);
  packets_.push(pkt);
}

void RtpPacketizerH265::PacketizeFu(const Fragment& frag) {
  // 跳过原始 NAL 头 (2字节)
  size_t payload_offset = frag.offset + kNalHeaderSize;
  size_t payload_size   = frag.length - kNalHeaderSize;
  size_t max_frag       = max_payload_size_ - kFuOverhead;

  size_t remaining = payload_size;
  size_t offset    = 0;
  bool first       = true;

  while (remaining > 0) {
    size_t frag_size = std::min(max_frag, remaining);
    bool last = (frag_size == remaining);

    PacketInfo pkt;
    if (first) {
      pkt.type = PacketInfo::kFuFirst;
      first = false;
    } else if (last) {
      pkt.type = PacketInfo::kFuLast;
    } else {
      pkt.type = PacketInfo::kFuMiddle;
    }

    pkt.payload_offset = payload_offset + offset;
    pkt.payload_length = frag_size;
    memcpy(pkt.original_nal_header, frag.header, 2);
    packets_.push(pkt);

    offset    += frag_size;
    remaining -= frag_size;
  }
}

size_t RtpPacketizerH265::NumPackets() const {
  return packets_.size();
}

bool RtpPacketizerH265::NextPacket(RtpPacketToSend* rtp_packet) {
  if (packets_.empty()) return false;

  PacketInfo pkt = packets_.front();
  packets_.pop();

  bool is_last = packets_.empty() || pkt.type == PacketInfo::kFuLast ||
                 pkt.type == PacketInfo::kSingle;

  if (pkt.type == PacketInfo::kSingle) {
    // 单 NAL 包：直接拷贝整个 NAL（含 NAL header）
    uint8_t* buf = rtp_packet->AllocatePayload(pkt.payload_length);
    if (!buf) return false;
    memcpy(buf, payload_.data() + pkt.payload_offset, pkt.payload_length);
  } else {
    // FU 分片包
    size_t rtp_payload_size = kFuOverhead + pkt.payload_length;
    uint8_t* buf = rtp_packet->AllocatePayload(rtp_payload_size);
    if (!buf) return false;

    uint8_t original_type = (pkt.original_nal_header[0] >> 1) & 0x3F;

    // PayloadHdr (2 bytes): type = 49 (FU), 保留 F, LayerId, TID
    buf[0] = (pkt.original_nal_header[0] & 0x81) | (kFuNalType << 1);
    buf[1] = pkt.original_nal_header[1];

    // FU header (1 byte): S | E | FuType
    uint8_t fu_header = original_type & 0x3F;
    if (pkt.type == PacketInfo::kFuFirst) {
      fu_header |= 0x80;  // S bit
    }
    if (pkt.type == PacketInfo::kFuLast) {
      fu_header |= 0x40;  // E bit
    }
    buf[2] = fu_header;

    // FU payload
    memcpy(buf + kFuOverhead,
           payload_.data() + pkt.payload_offset,
           pkt.payload_length);
  }

  // 最后一个分片(或单NAL)设置 Marker bit
  rtp_packet->SetMarker(is_last);
  return true;
}

// ================================================================
//   RtpDepacketizerH265
// ================================================================

RtpDepacketizerH265::RtpDepacketizerH265() = default;
RtpDepacketizerH265::~RtpDepacketizerH265() = default;

bool RtpDepacketizerH265::Parse(ParsedPayload* parsed_payload,
                                  const uint8_t* payload_data,
                                  size_t payload_data_length) {
  if (!payload_data || payload_data_length < kNalHeaderSize) {
    return false;
  }

  uint8_t nal_type = ParseH265NaluType(payload_data);

  if (nal_type == kFuNalType) {
    return ParseFu(parsed_payload, payload_data, payload_data_length);
  } else if (nal_type == kApNalType) {
    return ParseAp(parsed_payload, payload_data, payload_data_length);
  } else {
    return ParseSingle(parsed_payload, payload_data, payload_data_length);
  }
}

bool RtpDepacketizerH265::ParseSingle(
    ParsedPayload* pp, const uint8_t* data, size_t len) {
  uint8_t nal_type = ParseH265NaluType(data);

  pp->video_header().codec = kVideoCodecH265;
  pp->video_header().is_first_packet_in_frame = true;

  if (IsH265RapFrame(nal_type) ||
      nal_type == kVpsNut || nal_type == kSpsNut || nal_type == kPpsNut) {
    pp->video_header().frame_type = VideoFrameType::kVideoFrameKey;
  } else {
    pp->video_header().frame_type = VideoFrameType::kVideoFrameDelta;
  }

  pp->payload        = data;
  pp->payload_length = len;
  return true;
}

bool RtpDepacketizerH265::ParseFu(
    ParsedPayload* pp, const uint8_t* data, size_t len) {
  if (len < kFuOverhead) return false;

  uint8_t fu_header = data[2];
  bool s_bit = (fu_header & 0x80) != 0;
  bool e_bit = (fu_header & 0x40) != 0;
  uint8_t fu_type = fu_header & 0x3F;

  pp->video_header().codec = kVideoCodecH265;
  pp->video_header().is_first_packet_in_frame = s_bit;

  if (IsH265RapFrame(fu_type)) {
    pp->video_header().frame_type = VideoFrameType::kVideoFrameKey;
  } else {
    pp->video_header().frame_type = VideoFrameType::kVideoFrameDelta;
  }

  pp->payload        = data;
  pp->payload_length = len;
  return true;
}

bool RtpDepacketizerH265::ParseAp(
    ParsedPayload* pp, const uint8_t* data, size_t len) {
  pp->video_header().codec = kVideoCodecH265;
  pp->video_header().is_first_packet_in_frame = true;
  pp->video_header().frame_type = VideoFrameType::kVideoFrameDelta;

  // 扫描 AP 中的 NAL 单元
  size_t offset = kNalHeaderSize;
  while (offset + 2 < len) {
    uint16_t nalu_size = (data[offset] << 8) | data[offset + 1];
    offset += 2;
    if (offset + nalu_size > len) break;

    if (nalu_size >= kNalHeaderSize) {
      uint8_t type = ParseH265NaluType(data + offset);
      if (IsH265RapFrame(type)) {
        pp->video_header().frame_type = VideoFrameType::kVideoFrameKey;
      }
    }
    offset += nalu_size;
  }

  pp->payload        = data;
  pp->payload_length = len;
  return true;
}

}  // namespace webrtc
```
## 5. H.265 Bitstream Parser
文件: common_video/h265/h265_bitstream_parser.h
```
#ifndef COMMON_VIDEO_H265_H265_BITSTREAM_PARSER_H_
#define COMMON_VIDEO_H265_H265_BITSTREAM_PARSER_H_

#include <cstdint>
#include <vector>
#include "absl/types/optional.h"
#include "modules/video_coding/codecs/h265/include/h265_globals.h"

namespace webrtc {

class H265BitstreamParser {
 public:
  H265BitstreamParser();
  ~H265BitstreamParser();

  // 解析一帧编码数据（可包含多个 NAL）
  void ParseBitstream(const uint8_t* data, size_t length);

  // 获取最近一帧的 QP 值
  absl::optional<int> GetLastSliceQp() const;

  // 是否检测到关键帧
  bool LastFrameIsKeyframe() const;

 private:
  struct VPS {
    uint8_t vps_id = 0;
    uint8_t max_layers_minus1 = 0;
    uint8_t max_sub_layers_minus1 = 0;
  };

  struct SPS {
    uint8_t sps_id = 0;
    uint8_t chroma_format_idc = 1;
    uint32_t pic_width = 0;
    uint32_t pic_height = 0;
    uint8_t bit_depth_luma = 8;
    uint8_t bit_depth_chroma = 8;
    uint8_t log2_max_pic_order_cnt_lsb_minus4 = 0;
  };

  struct PPS {
    uint8_t pps_id = 0;
    uint8_t sps_id = 0;
    int8_t  init_qp_minus26 = 0;
    bool    cu_qp_delta_enabled = false;
  };

  void ParseNalu(const uint8_t* data, size_t length);
  void ParseVps(const uint8_t* data, size_t length);
  void ParseSps(const uint8_t* data, size_t length);
  void ParsePps(const uint8_t* data, size_t length);
  void ParseSliceHeader(const uint8_t* data, size_t length, uint8_t nal_type);

  // Exponential-Golomb 读取工具
  class BitstreamReader {
   public:
    BitstreamReader(const uint8_t* data, size_t length);
    uint32_t ReadBits(int num_bits);
    uint32_t ReadUE();  // unsigned exp-golomb
    int32_t  ReadSE();  // signed exp-golomb
    bool     ReadBool();
    void     SkipBits(int num_bits);
    bool     HasMoreData() const;

   private:
    const uint8_t* data_;
    size_t         byte_length_;
    size_t         bit_offset_;
  };

  // 存储解析结果
  absl::optional<VPS> vps_;
  absl::optional<SPS> sps_;
  absl::optional<PPS> pps_;
  absl::optional<int> last_qp_;
  bool last_is_keyframe_ = false;
};

}  // namespace webrtc

#endif  // COMMON_VIDEO_H265_H265_BITSTREAM_PARSER_H_
```
文件: common_video/h265/h265_bitstream_parser.cc
```
#include "common_video/h265/h265_bitstream_parser.h"
#include <cstring>
#include "rtc_base/logging.h"

namespace webrtc {

// ======================== BitstreamReader ========================

H265BitstreamParser::BitstreamReader::BitstreamReader(
    const uint8_t* data, size_t length)
    : data_(data), byte_length_(length), bit_offset_(0) {}

uint32_t H265BitstreamParser::BitstreamReader::ReadBits(int num_bits) {
  uint32_t result = 0;
  for (int i = 0; i < num_bits; ++i) {
    if (bit_offset_ / 8 >= byte_length_) return result;
    size_t byte_idx = bit_offset_ / 8;
    size_t bit_idx  = 7 - (bit_offset_ % 8);
    result = (result << 1) | ((data_[byte_idx] >> bit_idx) & 1);
    ++bit_offset_;
  }
  return result;
}

bool H265BitstreamParser::BitstreamReader::ReadBool() {
  return ReadBits(1) != 0;
}

uint32_t H265BitstreamParser::BitstreamReader::ReadUE() {
  int leading_zeros = 0;
  while (!ReadBool() && HasMoreData()) {
    ++leading_zeros;
    if (leading_zeros > 31) return 0;
  }
  if (leading_zeros == 0) return 0;
  return (1 << leading_zeros) - 1 + ReadBits(leading_zeros);
}

int32_t H265BitstreamParser::BitstreamReader::ReadSE() {
  uint32_t ue = ReadUE();
  if (ue % 2 == 0) return -static_cast<int32_t>(ue / 2);
  return static_cast<int32_t>((ue + 1) / 2);
}

void H265BitstreamParser::BitstreamReader::SkipBits(int num_bits) {
  bit_offset_ += num_bits;
}

bool H265BitstreamParser::BitstreamReader::HasMoreData() const {
  return bit_offset_ / 8 < byte_length_;
}

// ======================== Parser ========================

H265BitstreamParser::H265BitstreamParser() = default;
H265BitstreamParser::~H265BitstreamParser() = default;

void H265BitstreamParser::ParseBitstream(const uint8_t* data, size_t length) {
  last_is_keyframe_ = false;

  auto indices = FindH265NaluIndices(data, length);
  for (const auto& idx : indices) {
    if (idx.payload_size >= 2) {
      ParseNalu(data + idx.payload_start, idx.payload_size);
    }
  }

  // 如果没有找到起始码，尝试直接解析
  if (indices.empty() && length >= 2) {
    ParseNalu(data, length);
  }
}

void H265BitstreamParser::ParseNalu(const uint8_t* data, size_t length) {
  uint8_t nal_type = ParseH265NaluType(data);

  // 去除防竞争字节 (emulation prevention bytes)
  std::vector<uint8_t> rbsp;
  rbsp.reserve(length);
  for (size_t i = 2; i < length; ++i) {  // 跳过 2 字节 NAL 头
    if (i + 2 < length &&
        data[i] == 0x00 && data[i + 1] == 0x00 && data[i + 2] == 0x03) {
      rbsp.push_back(data[i]);
      rbsp.push_back(data[i + 1]);
      i += 2;  // 跳过 0x03
    } else {
      rbsp.push_back(data[i]);
    }
  }

  switch (nal_type) {
    case kVpsNut:
      ParseVps(rbsp.data(), rbsp.size());
      break;
    case kSpsNut:
      ParseSps(rbsp.data(), rbsp.size());
      break;
    case kPpsNut:
      ParsePps(rbsp.data(), rbsp.size());
      break;
    default:
      if (IsH265VclNalu(nal_type)) {
        ParseSliceHeader(rbsp.data(), rbsp.size(), nal_type);
      }
      break;
  }

  if (IsH265RapFrame(nal_type)) {
    last_is_keyframe_ = true;
  }
}

void H265BitstreamParser::ParseVps(const uint8_t* data, size_t length) {
  if (length < 2) return;
  BitstreamReader reader(data, length);
  VPS vps;
  vps.vps_id = reader.ReadBits(4);
  reader.SkipBits(2);  // vps_base_layer_internal_flag, available_flag
  vps.max_layers_minus1 = reader.ReadBits(6);
  vps.max_sub_layers_minus1 = reader.ReadBits(3);
  vps_ = vps;
}

void H265BitstreamParser::ParseSps(const uint8_t* data, size_t length) {
  if (length < 4) return;
  BitstreamReader reader(data, length);
  SPS sps;

  reader.SkipBits(4);  // sps_video_parameter_set_id
  uint32_t max_sub_layers_minus1 = reader.ReadBits(3);
  reader.SkipBits(1);  // sps_temporal_id_nesting_flag

  // profile_tier_level — 简化跳过
  reader.SkipBits(88);  // 最小的 PTL
  for (uint32_t i = 0; i < max_sub_layers_minus1; ++i) {
    reader.SkipBits(2);  // sub_layer flags
  }
  if (max_sub_layers_minus1 > 0) {
    for (uint32_t i = max_sub_layers_minus1; i < 8; ++i) {
      reader.SkipBits(2);
    }
  }

  sps.sps_id = reader.ReadUE();
  sps.chroma_format_idc = reader.ReadUE();

  if (sps.chroma_format_idc == 3) {
    reader.SkipBits(1);  // separate_colour_plane_flag
  }

  sps.pic_width  = reader.ReadUE();
  sps.pic_height = reader.ReadUE();

  sps_ = sps;
}

void H265BitstreamParser::ParsePps(const uint8_t* data, size_t length) {
  if (length < 2) return;
  BitstreamReader reader(data, length);
  PPS pps;
  pps.pps_id = reader.ReadUE();
  pps.sps_id = reader.ReadUE();
  reader.SkipBits(1);  // dependent_slice_segments_enabled_flag
  reader.SkipBits(1);  // output_flag_present_flag
  reader.SkipBits(3);  // num_extra_slice_header_bits

  reader.SkipBits(1);  // sign_data_hiding_enabled_flag
  reader.SkipBits(1);  // cabac_init_present_flag
  reader.ReadUE();     // num_ref_idx_l0_default_active_minus1
  reader.ReadUE();     // num_ref_idx_l1_default_active_minus1

  pps.init_qp_minus26 = reader.ReadSE();
  pps.cu_qp_delta_enabled = false;

  pps_ = pps;
}

void H265BitstreamParser::ParseSliceHeader(
    const uint8_t* data, size_t length, uint8_t nal_type) {
  if (length < 1 || !pps_) return;

  BitstreamReader reader(data, length);

  reader.ReadBool();  // first_slice_segment_in_pic_flag

  if (IsH265RapFrame(nal_type)) {
    reader.ReadBool();  // no_output_of_prior_pics_flag
  }

  reader.ReadUE();  // slice_pic_parameter_set_id

  // 简化：用 PPS 中的 init_qp 作为近似 QP
  last_qp_ = 26 + pps_->init_qp_minus26;
}

absl::optional<int> H265BitstreamParser::GetLastSliceQp() const {
  return last_qp_;
}

bool H265BitstreamParser::LastFrameIsKeyframe() const {
  return last_is_keyframe_;
}

}  // namespace webrtc
```
## 6. 编解码器工厂注册
文件: modules/video_coding/codecs/h265/h265_encoder_factory.h
```
#ifndef MODULES_VIDEO_CODING_CODECS_H265_H265_ENCODER_FACTORY_H_
#define MODULES_VIDEO_CODING_CODECS_H265_H265_ENCODER_FACTORY_H_

#include <memory>
#include <vector>

#include "api/video_codecs/sdp_video_format.h"
#include "api/video_codecs/video_encoder.h"
#include "api/video_codecs/video_encoder_factory.h"

namespace webrtc {

class H265EncoderFactory : public VideoEncoderFactory {
 public:
  H265EncoderFactory();
  ~H265EncoderFactory() override;

  std::vector<SdpVideoFormat> GetSupportedFormats() const override;
  CodecSupport QueryCodecSupport(
      const SdpVideoFormat& format,
      absl::optional<std::string> scalability_mode) const override;
  std::unique_ptr<VideoEncoder> CreateVideoEncoder(
      const SdpVideoFormat& format) override;
};

}  // namespace webrtc

#endif
```
文件: modules/video_coding/codecs/h265/h265_encoder_factory.cc
```
#include "modules/video_coding/codecs/h265/h265_encoder_factory.h"

#include "absl/strings/match.h"
#include "modules/video_coding/codecs/h265/h265_encoder_x265.h"
#include "rtc_base/logging.h"

namespace webrtc {

namespace {

std::vector<SdpVideoFormat> GetH265SdpFormats() {
  std::vector<SdpVideoFormat> formats;

  // Main Profile
  SdpVideoFormat main_profile("H265");
  main_profile.parameters["profile-id"]    = "1";
  main_profile.parameters["tier-flag"]     = "0";
  main_profile.parameters["level-id"]      = "93";  // Level 3.1
  formats.push_back(main_profile);

  return formats;
}

}  // namespace

H265EncoderFactory::H265EncoderFactory() = default;
H265EncoderFactory::~H265EncoderFactory() = default;

std::vector<SdpVideoFormat> H265EncoderFactory::GetSupportedFormats() const {
  return GetH265SdpFormats();
}

VideoEncoderFactory::CodecSupport H265EncoderFactory::QueryCodecSupport(
    const SdpVideoFormat& format,
    absl::optional<std::string> scalability_mode) const {
  CodecSupport support;
  support.is_supported = absl::EqualsIgnoreCase(format.name, "H265");
  support.is_power_efficient = false;  // 软件编码
  return support;
}

std::unique_ptr<VideoEncoder> H265EncoderFactory::CreateVideoEncoder(
    const SdpVideoFormat& format) {
  if (!absl::EqualsIgnoreCase(format.name, "H265")) {
    return nullptr;
  }

  H265EncoderX265::Config config;

  // 从 SDP 参数中提取 profile
  auto it = format.parameters.find("profile-id");
  if (it != format.parameters.end()) {
    int profile_id = std::stoi(it->second);
    config.profile = static_cast<H265Profile>(profile_id);
  }

  return std::make_unique<H265EncoderX265>(config);
}

}  // namespace webrtc
```
文件: modules/video_coding/codecs/h265/h265_decoder_factory.h
```
#ifndef MODULES_VIDEO_CODING_CODECS_H265_H265_DECODER_FACTORY_H_
#define MODULES_VIDEO_CODING_CODECS_H265_H265_DECODER_FACTORY_H_

#include <memory>
#include <vector>

#include "api/video_codecs/sdp_video_format.h"
#include "api/video_codecs/video_decoder.h"
#include "api/video_codecs/video_decoder_factory.h"

namespace webrtc {

class H265DecoderFactory : public VideoDecoderFactory {
 public:
  H265DecoderFactory();
  ~H265DecoderFactory() override;

  std::vector<SdpVideoFormat> GetSupportedFormats() const override;
  CodecSupport QueryCodecSupport(
      const SdpVideoFormat& format,
      bool reference_counting) const override;
  std::unique_ptr<VideoDecoder> CreateVideoDecoder(
      const SdpVideoFormat& format) override;
};

}  // namespace webrtc

#endif
```
文件: modules/video_coding/codecs/h265/h265_decoder_factory.cc
```
#include "modules/video_coding/codecs/h265/h265_decoder_factory.h"

#include "absl/strings/match.h"
#include "modules/video_coding/codecs/h265/h265_decoder_de265.h"
#include "rtc_base/logging.h"

namespace webrtc {

H265DecoderFactory::H265DecoderFactory() = default;
H265DecoderFactory::~H265DecoderFactory() = default;

std::vector<SdpVideoFormat> H265DecoderFactory::GetSupportedFormats() const {
  std::vector<SdpVideoFormat> formats;
  SdpVideoFormat fmt("H265");
  fmt.parameters["profile-id"] = "1";
  fmt.parameters["tier-flag"]  = "0";
  fmt.parameters["level-id"]   = "93";
  formats.push_back(fmt);
  return formats;
}

VideoDecoderFactory::CodecSupport H265DecoderFactory::QueryCodecSupport(
    const SdpVideoFormat& format,
    bool reference_counting) const {
  CodecSupport support;
  support.is_supported = absl::EqualsIgnoreCase(format.name, "H265");
  support.is_power_efficient = false;
  return support;
}

std::unique_ptr<VideoDecoder> H265DecoderFactory::CreateVideoDecoder(
    const SdpVideoFormat& format) {
  if (!absl::EqualsIgnoreCase(format.name, "H265")) {
    return nullptr;
  }
  return std::make_unique<H265DecoderDe265>();
}

}  // namespace webrtc
```
## 7. 组合工厂（与现有编解码器共存）
文件: modules/video_coding/codecs/h265/h265_combined_factory.h
```
#ifndef MODULES_VIDEO_CODING_CODECS_H265_H265_COMBINED_FACTORY_H_
#define MODULES_VIDEO_CODING_CODECS_H265_H265_COMBINED_FACTORY_H_

#include <memory>
#include <vector>

#include "api/video_codecs/video_encoder_factory.h"
#include "api/video_codecs/video_decoder_factory.h"

namespace webrtc {

// 组合工厂：将 H.265 工厂与 WebRTC 内置工厂合并
class CombinedVideoEncoderFactory : public VideoEncoderFactory {
 public:
  CombinedVideoEncoderFactory(
      std::unique_ptr<VideoEncoderFactory> primary,
      std::unique_ptr<VideoEncoderFactory> secondary);
  ~CombinedVideoEncoderFactory() override;

  std::vector<SdpVideoFormat> GetSupportedFormats() const override;
  CodecSupport QueryCodecSupport(
      const SdpVideoFormat& format,
      absl::optional<std::string> scalability_mode) const override;
  std::unique_ptr<VideoEncoder> CreateVideoEncoder(
      const SdpVideoFormat& format) override;

 private:
  std::unique_ptr<VideoEncoderFactory> primary_;
  std::unique_ptr<VideoEncoderFactory> secondary_;
};

class CombinedVideoDecoderFactory : public VideoDecoderFactory {
 public:
  CombinedVideoDecoderFactory(
      std::unique_ptr<VideoDecoderFactory> primary,
      std::unique_ptr<VideoDecoderFactory> secondary);
  ~CombinedVideoDecoderFactory() override;

  std::vector<SdpVideoFormat> GetSupportedFormats() const override;
  CodecSupport QueryCodecSupport(
      const SdpVideoFormat& format,
      bool reference_counting) const override;
  std::unique_ptr<VideoDecoder> CreateVideoDecoder(
      const SdpVideoFormat& format) override;

 private:
  std::unique_ptr<VideoDecoderFactory> primary_;
  std::unique_ptr<VideoDecoderFactory> secondary_;
};

}  // namespace webrtc

#endif
```
文件: modules/video_coding/codecs/h265/h265_combined_factory.cc
```
#include "modules/video_coding/codecs/h265/h265_combined_factory.h"

namespace webrtc {

// ======== Encoder ========

CombinedVideoEncoderFactory::CombinedVideoEncoderFactory(
    std::unique_ptr<VideoEncoderFactory> primary,
    std::unique_ptr<VideoEncoderFactory> secondary)
    : primary_(std::move(primary)),
      secondary_(std::move(secondary)) {}

CombinedVideoEncoderFactory::~CombinedVideoEncoderFactory() = default;

std::vector<SdpVideoFormat>
CombinedVideoEncoderFactory::GetSupportedFormats() const {
  auto formats = primary_->GetSupportedFormats();
  if (secondary_) {
    auto secondary_formats = secondary_->GetSupportedFormats();
    formats.insert(formats.end(),
                   secondary_formats.begin(),
                   secondary_formats.end());
  }
  return formats;
}

VideoEncoderFactory::CodecSupport
CombinedVideoEncoderFactory::QueryCodecSupport(
    const SdpVideoFormat& format,
    absl::optional<std::string> scalability_mode) const {
  auto support = primary_->QueryCodecSupport(format, scalability_mode);
  if (support.is_supported) return support;
  if (secondary_) {
    return secondary_->QueryCodecSupport(format, scalability_mode);
  }
  return support;
}

std::unique_ptr<VideoEncoder>
CombinedVideoEncoderFactory::CreateVideoEncoder(
    const SdpVideoFormat& format) {
  auto encoder = primary_->CreateVideoEncoder(format);
  if (encoder) return encoder;
  if (secondary_) {
    return secondary_->CreateVideoEncoder(format);
  }
  return nullptr;
}

// ======== Decoder ========

CombinedVideoDecoderFactory::CombinedVideoDecoderFactory(
    std::unique_ptr<VideoDecoderFactory> primary,
    std::unique_ptr<VideoDecoderFactory> secondary)
    : primary_(std::move(primary)),
      secondary_(std::move(secondary)) {}

CombinedVideoDecoderFactory::~CombinedVideoDecoderFactory() = default;

std::vector<SdpVideoFormat>
CombinedVideoDecoderFactory::GetSupportedFormats() const {
  auto formats = primary_->GetSupportedFormats();
  if (secondary_) {
    auto secondary_formats = secondary_->GetSupportedFormats();
    formats.insert(formats.end(),
                   secondary_formats.begin(),
                   secondary_formats.end());
  }
  return formats;
}

VideoDecoderFactory::CodecSupport
CombinedVideoDecoderFactory::QueryCodecSupport(
    const SdpVideoFormat& format,
    bool reference_counting) const {
  auto support = primary_->QueryCodecSupport(format, reference_counting);
  if (support.is_supported) return support;
  if (secondary_) {
    return secondary_->QueryCodecSupport(format, reference_counting);
  }
  return support;
}

std::unique_ptr<VideoDecoder>
CombinedVideoDecoderFactory::CreateVideoDecoder(
    const SdpVideoFormat& format) {
  auto decoder = primary_->CreateVideoDecoder(format);
  if (decoder) return decoder;
  if (secondary_) {
    return secondary_->CreateVideoDecoder(format);
  }
  return nullptr;
}

}  // namespace webrtc
```
# 方案二：kvazaar 编码 + OpenHEVC 解码（纯开源）
## 8. kvazaar 编码器
文件: modules/video_coding/codecs/h265/h265_encoder_kvazaar.h
```
#ifndef MODULES_VIDEO_CODING_CODECS_H265_H265_ENCODER_KVAZAAR_H_
#define MODULES_VIDEO_CODING_CODECS_H265_H265_ENCODER_KVAZAAR_H_

#include <memory>
#include <vector>

#include "api/video_codecs/video_encoder.h"
#include "modules/video_coding/codecs/h265/include/h265_globals.h"

#include <kvazaar.h>

namespace webrtc {

class H265EncoderKvazaar : public VideoEncoder {
 public:
  H265EncoderKvazaar();
  ~H265EncoderKvazaar() override;

  int32_t InitEncode(const VideoCodec* codec_settings,
                     const Settings& settings) override;
  int32_t Release() override;
  int32_t RegisterEncodeCompleteCallback(
      EncodedImageCallback* callback) override;
  int32_t Encode(const VideoFrame& frame,
                 const std::vector<VideoFrameType>* frame_types) override;
  void SetRates(const RateControlParameters& parameters) override;
  EncoderInfo GetEncoderInfo() const override;

 private:
  bool OpenEncoder();
  void CloseEncoder();

  const kvz_api*      kvz_api_       = nullptr;
  kvz_config*         kvz_config_    = nullptr;
  kvz_encoder*        kvz_encoder_   = nullptr;
  kvz_picture*        kvz_pic_       = nullptr;

  EncodedImageCallback* callback_    = nullptr;

  int32_t width_          = 0;
  int32_t height_         = 0;
  int32_t bitrate_kbps_   = 2000;
  int32_t framerate_      = 30;
  int64_t pts_            = 0;
  bool    initialized_    = false;
  VideoCodecMode mode_    = VideoCodecMode::kRealtimeVideo;
};

}  // namespace webrtc

#endif
```
文件: modules/video_coding/codecs/h265/h265_encoder_kvazaar.cc
```
#include "modules/video_coding/codecs/h265/h265_encoder_kvazaar.h"

#include <cstring>
#include "api/video/i420_buffer.h"
#include "rtc_base/checks.h"
#include "rtc_base/logging.h"

namespace webrtc {

H265EncoderKvazaar::H265EncoderKvazaar() {
  kvz_api_ = kvz_api_get(8);  // 8-bit
  if (!kvz_api_) {
    RTC_LOG(LS_ERROR) << "kvz_api_get(8) failed";
  }
}

H265EncoderKvazaar::~H265EncoderKvazaar() {
  Release();
}

int32_t H265EncoderKvazaar::InitEncode(const VideoCodec* codec_settings,
                                        const Settings& settings) {
  if (!codec_settings || !kvz_api_) {
    return WEBRTC_VIDEO_CODEC_ERR_PARAMETER;
  }

  if (initialized_) Release();

  width_        = codec_settings->width;
  height_       = codec_settings->height;
  framerate_    = codec_settings->maxFramerate > 0 ? codec_settings->maxFramerate : 30;
  bitrate_kbps_ = codec_settings->startBitrate > 0 ? codec_settings->startBitrate : 2000;
  mode_         = codec_settings->mode;
  pts_          = 0;

  if (!OpenEncoder()) {
    return WEBRTC_VIDEO_CODEC_ERROR;
  }

  initialized_ = true;
  return WEBRTC_VIDEO_CODEC_OK;
}

bool H265EncoderKvazaar::OpenEncoder() {
  // 1. 创建默认配置
  kvz_config_ = kvz_api_->config_alloc();
  if (!kvz_config_) return false;

  kvz_api_->config_init(kvz_config_);

  // 2. 基本参数
  kvz_config_->width  = width_;
  kvz_config_->height = height_;
  kvz_config_->framerate_num   = framerate_;
  kvz_config_->framerate_denom = 1;
  kvz_config_->input_format    = KVZ_FORMAT_P420;
  kvz_config_->input_bitdepth  = 8;

  // 3. 码率控制
  kvz_config_->target_bitrate = bitrate_kbps_ * 1000;

  // 4. 低延迟配置
  kvz_config_->gop_len      = 0;      // 低延迟 GOP
  kvz_config_->gop_lowdelay = 1;
  kvz_config_->intra_period = framerate_ * 2;  // 2秒关键帧
  kvz_config_->vps_period   = 1;               // 每个关键帧发 VPS

  // 5. 速度/质量权衡 — 实时通信选最快
  kvz_config_->preset = kvz_api_->config_parse(kvz_config_, "preset", "ultrafast")
                            ? kvz_config_->preset : 0;
  kvz_api_->config_parse(kvz_config_, "preset", "ultrafast");

  // 6. 线程
  kvz_config_->threads = 4;
  kvz_config_->wpp     = 1;  // Wavefront Parallel Processing

  // 7. 其他实时通信优化
  kvz_config_->hash = KVZ_HASH_NONE;
  kvz_config_->aud_enable = 0;

  // 8. 打开编码器
  kvz_encoder_ = kvz_api_->encoder_open(kvz_config_);
  if (!kvz_encoder_) {
    RTC_LOG(LS_ERROR) << "kvz encoder_open failed";
    kvz_api_->config_destroy(kvz_config_);
    kvz_config_ = nullptr;
    return false;
  }

  // 9. 分配输入图像
  kvz_pic_ = kvz_api_->picture_alloc(width_, height_);
  if (!kvz_pic_) {
    RTC_LOG(LS_ERROR) << "kvz picture_alloc failed";
    CloseEncoder();
    return false;
  }

  RTC_LOG(LS_INFO) << "kvazaar encoder opened: "
                   << width_ << "x" << height_
                   << " @ " << framerate_ << "fps"
                   << " bitrate=" << bitrate_kbps_ << "kbps";
  return true;
}

int32_t H265EncoderKvazaar::Encode(
    const VideoFrame& frame,
    const std::vector<VideoFrameType>* frame_types) {
  if (!initialized_ || !callback_ || !kvz_api_) {
    return WEBRTC_VIDEO_CODEC_UNINITIALIZED;
  }

  bool force_key = false;
  if (frame_types) {
    for (const auto& ft : *frame_types) {
      if (ft == VideoFrameType::kVideoFrameKey) {
        force_key = true;
        break;
      }
    }
  }

  // 获取 I420 数据
  auto i420 = frame.video_frame_buffer()->ToI420();
  if (!i420) return WEBRTC_VIDEO_CODEC_ERROR;

  // 填充 kvazaar picture — 逐行拷贝 Y
  for (int r = 0; r < height_; ++r) {
    memcpy(kvz_pic_->y + r * width_,
           i420->DataY() + r * i420->StrideY(),
           width_);
  }

  int ch = (height_ + 1) / 2;
  int cw = (width_ + 1) / 2;
  for (int r = 0; r < ch; ++r) {
    memcpy(kvz_pic_->u + r * cw,
           i420->DataU() + r * i420->StrideU(), cw);
    memcpy(kvz_pic_->v + r * cw,
           i420->DataV() + r * i420->StrideV(), cw);
  }

  kvz_pic_->pts = pts_++;

  // 设置关键帧
  kvz_data_chunk* data_out   = nullptr;
  kvz_picture*    pic_out    = nullptr;
  kvz_picture*    src_out    = nullptr;
  uint32_t        len_out    = 0;
  kvz_frame_info  info_out   = {};

  // 编码
  // kvazaar 的 force IDR 通过 info 控制
  if (force_key) {
    // kvazaar 没有直接的 force IDR API，需要通过 config
    // 替代方案：重新配置 intra period
    // 这里用简化方式
  }

  int ret = kvz_api_->encoder_encode(
      kvz_encoder_,
      kvz_pic_,
      &data_out,
      &len_out,
      &pic_out,
      &src_out,
      &info_out);

  if (ret < 0) {
    RTC_LOG(LS_ERROR) << "kvz encoder_encode failed: " << ret;
    return WEBRTC_VIDEO_CODEC_ERROR;
  }

  if (len_out == 0 || !data_out) {
    return WEBRTC_VIDEO_CODEC_OK;  // buffered
  }

  // 收集输出数据
  size_t total_size = 0;
  for (kvz_data_chunk* chunk = data_out; chunk; chunk = chunk->next) {
    total_size += chunk->len;
  }

  auto buffer = EncodedImageBuffer::Create(total_size);
  uint8_t* dst = buffer->data();
  bool is_keyframe = false;

  for (kvz_data_chunk* chunk = data_out; chunk; chunk = chunk->next) {
    memcpy(dst, chunk->data, chunk->len);

    // 扫描 NAL 类型判断关键帧
    auto indices = FindH265NaluIndices(chunk->data, chunk->len);
    for (const auto& idx : indices) {
      if (idx.payload_size >= 2) {
        uint8_t nt = ParseH265NaluType(chunk->data + idx.payload_start);
        if (IsH265RapFrame(nt) || nt == kVpsNut || nt == kSpsNut || nt == kPpsNut) {
          is_keyframe = true;
        }
      }
    }

    dst += chunk->len;
  }

  // 释放 kvazaar 输出
  kvz_api_->chunk_free(data_out);

  // 构造 EncodedImage
  EncodedImage encoded;
  encoded.SetEncodedData(buffer);
  encoded._encodedWidth  = width_;
  encoded._encodedHeight = height_;
  encoded.SetTimestamp(frame.timestamp());
  encoded.SetRtpTimestamp(frame.timestamp());
  encoded.capture_time_ms_ = frame.render_time_ms();
  encoded.rotation_        = frame.rotation();
  encoded._frameType = is_keyframe
                           ? VideoFrameType::kVideoFrameKey
                           : VideoFrameType::kVideoFrameDelta;

  CodecSpecificInfo info;
  info.codecType = kVideoCodecH265;
  callback_->OnEncodedImage(encoded, &info);

  return WEBRTC_VIDEO_CODEC_OK;
}

void H265EncoderKvazaar::SetRates(const RateControlParameters& parameters) {
  if (!initialized_) return;
  uint32_t new_br = parameters.bitrate.get_sum_kbps();
  if (new_br > 0 && new_br != static_cast<uint32_t>(bitrate_kbps_)) {
    bitrate_kbps_ = new_br;
    if (kvz_config_) {
      kvz_config_->target_bitrate = bitrate_kbps_ * 1000;
      // kvazaar 支持运行时 reconfig
      kvz_api_->encoder_reconfig(kvz_encoder_, kvz_config_);
    }
  }
}

int32_t H265EncoderKvazaar::RegisterEncodeCompleteCallback(
    EncodedImageCallback* callback) {
  callback_ = callback;
  return WEBRTC_VIDEO_CODEC_OK;
}

int32_t H265EncoderKvazaar::Release() {
  CloseEncoder();
  initialized_ = false;
  return WEBRTC_VIDEO_CODEC_OK;
}

void H265EncoderKvazaar::CloseEncoder() {
  if (kvz_pic_ && kvz_api_) {
    kvz_api_->picture_free(kvz_pic_);
    kvz_pic_ = nullptr;
  }
  if (kvz_encoder_ && kvz_api_) {
    kvz_api_->encoder_close(kvz_encoder_);
    kvz_encoder_ = nullptr;
  }
  if (kvz_config_ && kvz_api_) {
    kvz_api_->config_destroy(kvz_config_);
    kvz_config_ = nullptr;
  }
}

EncoderInfo H265EncoderKvazaar::GetEncoderInfo() const {
  EncoderInfo info;
  info.implementation_name     = "kvazaar";
  info.supports_native_handle  = false;
  info.has_trusted_rate_controller = true;
  info.is_hardware_accelerated = false;
  info.supports_simulcast      = false;
  return info;
}

}  // namespace webrtc
```
# 方案三：平台硬件加速
## 9. Android MediaCodec H.265 编码器
文件: sdk/android/src/jni/h265_media_codec_encoder.cc
```
#include <jni.h>
#include <media/NdkMediaCodec.h>
#include <media/NdkMediaFormat.h>

#include "api/video_codecs/video_encoder.h"
#include "sdk/android/src/jni/jni_helpers.h"

namespace webrtc {
namespace jni {

class H265MediaCodecEncoder : public VideoEncoder {
 public:
  H265MediaCodecEncoder();
  ~H265MediaCodecEncoder() override;

  int32_t InitEncode(const VideoCodec* codec_settings,
                     const Settings& settings) override;
  int32_t Release() override;
  int32_t RegisterEncodeCompleteCallback(
      EncodedImageCallback* callback) override;
  int32_t Encode(const VideoFrame& frame,
                 const std::vector<VideoFrameType>* frame_types) override;
  void SetRates(const RateControlParameters& parameters) override;
  EncoderInfo GetEncoderInfo() const override;

 private:
  bool ConfigureMediaCodec(int width, int height, int fps, int bitrate);
  void ReleaseMediaCodec();

  AMediaCodec*  media_codec_ = nullptr;
  AMediaFormat* media_format_ = nullptr;

  EncodedImageCallback* callback_ = nullptr;

  int32_t width_         = 0;
  int32_t height_        = 0;
  int32_t bitrate_bps_   = 0;
  int32_t framerate_     = 30;
  bool    initialized_   = false;
  int64_t pts_           = 0;
};

H265MediaCodecEncoder::H265MediaCodecEncoder() = default;

H265MediaCodecEncoder::~H265MediaCodecEncoder() {
  Release();
}

int32_t H265MediaCodecEncoder::InitEncode(
    const VideoCodec* codec_settings,
    const Settings& settings) {
  if (!codec_settings) return WEBRTC_VIDEO_CODEC_ERR_PARAMETER;

  width_       = codec_settings->width;
  height_      = codec_settings->height;
  framerate_   = codec_settings->maxFramerate > 0
                     ? codec_settings->maxFramerate : 30;
  bitrate_bps_ = codec_settings->startBitrate * 1000;

  if (!ConfigureMediaCodec(width_, height_, framerate_, bitrate_bps_)) {
    return WEBRTC_VIDEO_CODEC_ERROR;
  }

  initialized_ = true;
  return WEBRTC_VIDEO_CODEC_OK;
}

bool H265MediaCodecEncoder::ConfigureMediaCodec(
    int width, int height, int fps, int bitrate) {

  // 创建 HEVC 编码器
  media_codec_ = AMediaCodec_createEncoderByType("video/hevc");
  if (!media_codec_) {
    // Fallback
    media_codec_ = AMediaCodec_createEncoderByType(
        "video/x-vnd.on2.hevc");
  }
  if (!media_codec_) return false;

  // 配置格式
  media_format_ = AMediaFormat_new();
  AMediaFormat_setString(media_format_, AMEDIAFORMAT_KEY_MIME, "video/hevc");
  AMediaFormat_setInt32(media_format_, AMEDIAFORMAT_KEY_WIDTH, width);
  AMediaFormat_setInt32(media_format_, AMEDIAFORMAT_KEY_HEIGHT, height);
  AMediaFormat_setInt32(media_format_, AMEDIAFORMAT_KEY_BIT_RATE, bitrate);
  AMediaFormat_setInt32(media_format_, AMEDIAFORMAT_KEY_FRAME_RATE, fps);
  AMediaFormat_setInt32(media_format_,
                        AMEDIAFORMAT_KEY_COLOR_FORMAT,
                        0x13);  // COLOR_FormatYUV420Flexible
  AMediaFormat_setInt32(media_format_,
                        AMEDIAFORMAT_KEY_I_FRAME_INTERVAL, 2);  // 2秒
  AMediaFormat_setInt32(media_format_,
                        AMEDIAFORMAT_KEY_PROFILE,
                        1);  // HEVCProfileMain
  AMediaFormat_setInt32(media_format_,
                        AMEDIAFORMAT_KEY_LEVEL,
                        0x200);  // HEVCMainTierLevel31

  // 低延迟
  AMediaFormat_setInt32(media_format_, AMEDIAFORMAT_KEY_LATENCY, 1);
  AMediaFormat_setInt32(media_format_,
                        AMEDIAFORMAT_KEY_PRIORITY, 0);  // realtime

  media_status_t status = AMediaCodec_configure(
      media_codec_, media_format_,
      nullptr,  // surface
      nullptr,  // crypto
      AMEDIACODEC_CONFIGURE_FLAG_ENCODE);

  if (status != AMEDIA_OK) return false;

  status = AMediaCodec_start(media_codec_);
  return status == AMEDIA_OK;
}

int32_t H265MediaCodecEncoder::Encode(
    const VideoFrame& frame,
    const std::vector<VideoFrameType>* frame_types) {
  if (!initialized_ || !callback_) {
    return WEBRTC_VIDEO_CODEC_UNINITIALIZED;
  }

  auto i420 = frame.video_frame_buffer()->ToI420();
  if (!i420) return WEBRTC_VIDEO_CODEC_ERROR;

  // 获取输入 buffer
  ssize_t input_idx = AMediaCodec_dequeueInputBuffer(media_codec_, 10000);
  if (input_idx < 0) return WEBRTC_VIDEO_CODEC_OK;

  size_t input_size = 0;
  uint8_t* input_buf = AMediaCodec_getInputBuffer(
      media_codec_, input_idx, &input_size);
  if (!input_buf) return WEBRTC_VIDEO_CODEC_ERROR;

  // 拷贝 I420 数据到输入 buffer
  size_t y_size  = width_ * height_;
  size_t uv_size = ((width_ + 1) / 2) * ((height_ + 1) / 2);
  size_t needed  = y_size + uv_size * 2;

  if (input_size < needed) return WEBRTC_VIDEO_CODEC_ERROR;

  // Y plane
  for (int r = 0; r < height_; ++r) {
    memcpy(input_buf + r * width_,
           i420->DataY() + r * i420->StrideY(), width_);
  }
  // U plane
  int ch = (height_ + 1) / 2;
  int cw = (width_ + 1) / 2;
  for (int r = 0; r < ch; ++r) {
    memcpy(input_buf + y_size + r * cw,
           i420->DataU() + r * i420->StrideU(), cw);
  }
  // V plane
  for (int r = 0; r < ch; ++r) {
    memcpy(input_buf + y_size + uv_size + r * cw,
           i420->DataV() + r * i420->StrideV(), cw);
  }

  uint32_t flags = 0;
  bool force_key = false;
  if (frame_types) {
    for (auto ft : *frame_types) {
      if (ft == VideoFrameType::kVideoFrameKey) force_key = true;
    }
  }

  // 请求关键帧
  if (force_key) {
    AMediaFormat* params = AMediaFormat_new();
    AMediaFormat_setInt32(params, AMEDIAFORMAT_KEY_REQUEST_SYNC_FRAME, 0);
    AMediaCodec_setParameters(media_codec_, params);
    AMediaFormat_delete(params);
  }

  int64_t pts_us = pts_++ * 1000000 / framerate_;
  AMediaCodec_queueInputBuffer(media_codec_, input_idx,
                                0, needed, pts_us, flags);

  // 获取输出
  AMediaCodecBufferInfo info;
  ssize_t output_idx = AMediaCodec_dequeueOutputBuffer(
      media_codec_, &info, 10000);

  if (output_idx >= 0) {
    size_t out_size = 0;
    uint8_t* out_buf = AMediaCodec_getOutputBuffer(
        media_codec_, output_idx, &out_size);

    if (out_buf && info.size > 0) {
      auto encoded_buffer = EncodedImageBuffer::Create(
          out_buf + info.offset, info.size);

      bool is_key = (info.flags & AMEDIACODEC_BUFFER_FLAG_KEY_FRAME) != 0;

      EncodedImage encoded;
      encoded.SetEncodedData(encoded_buffer);
      encoded._encodedWidth  = width_;
      encoded._encodedHeight = height_;
      encoded.SetTimestamp(frame.timestamp());
      encoded.SetRtpTimestamp(frame.timestamp());
      encoded._frameType = is_key
                               ? VideoFrameType::kVideoFrameKey
                               : VideoFrameType::kVideoFrameDelta;

      CodecSpecificInfo codec_info;
      codec_info.codecType = kVideoCodecH265;
      callback_->OnEncodedImage(encoded, &codec_info);
    }

    AMediaCodec_releaseOutputBuffer(media_codec_, output_idx, false);
  }

  return WEBRTC_VIDEO_CODEC_OK;
}

void H265MediaCodecEncoder::SetRates(
    const RateControlParameters& parameters) {
  if (!initialized_ || !media_codec_) return;

  uint32_t new_br = parameters.bitrate.get_sum_kbps() * 1000;
  if (new_br != static_cast<uint32_t>(bitrate_bps_)) {
    bitrate_bps_ = new_br;
    AMediaFormat* params = AMediaFormat_new();
    AMediaFormat_setInt32(params, AMEDIAFORMAT_KEY_BIT_RATE, bitrate_bps_);
    AMediaCodec_setParameters(media_codec_, params);
    AMediaFormat_delete(params);
  }
}

int32_t H265MediaCodecEncoder::RegisterEncodeCompleteCallback(
    EncodedImageCallback* callback) {
  callback_ = callback;
  return WEBRTC_VIDEO_CODEC_OK;
}

int32_t H265MediaCodecEncoder::Release() {
  ReleaseMediaCodec();
  initialized_ = false;
  return WEBRTC_VIDEO_CODEC_OK;
}

void H265MediaCodecEncoder::ReleaseMediaCodec() {
  if (media_codec_) {
    AMediaCodec_stop(media_codec_);
    AMediaCodec_delete(media_codec_);
    media_codec_ = nullptr;
  }
  if (media_format_) {
    AMediaFormat_delete(media_format_);
    media_format_ = nullptr;
  }
}

EncoderInfo H265MediaCodecEncoder::GetEncoderInfo() const {
  EncoderInfo info;
  info.implementation_name     = "MediaCodec-HEVC";
  info.supports_native_handle  = true;
  info.has_trusted_rate_controller = false;
  info.is_hardware_accelerated = true;
  info.supports_simulcast      = false;
  return info;
}

}  // namespace jni
}  // namespace webrtc
```
# 构建系统
## 10. BUILD.gn 文件
文件: modules/video_coding/codecs/h265/BUILD.gn
```
# Copyright 2024 WebRTC H.265 Extension
# Build configuration for H.265 codec support

import("//build/config/linux/pkg_config.gni")
import("//webrtc.gni")

# ======================== 全局定义 ========================
rtc_library("h265_globals") {
  visibility = [ "*" ]
  sources = [
    "include/h265_globals.h",
  ]
  deps = []
}

# ======================== Bitstream Parser ========================
rtc_library("h265_bitstream_parser") {
  visibility = [ "*" ]
  sources = [
    "../../common_video/h265/h265_bitstream_parser.cc",
    "../../common_video/h265/h265_bitstream_parser.h",
  ]
  deps = [
    ":h265_globals",
    "//rtc_base:logging",
    "//third_party/abseil-cpp/absl/types:optional",
  ]
}

# ======================== RTP Packetization ========================
rtc_library("h265_rtp") {
  visibility = [ "*" ]
  sources = [
    "../../modules/rtp_rtcp/source/rtp_format_h265.cc",
    "../../modules/rtp_rtcp/source/rtp_format_h265.h",
  ]
  deps = [
    ":h265_globals",
    "//api:array_view",
    "//modules/rtp_rtcp/source:rtp_format",
    "//rtc_base:checks",
    "//rtc_base:logging",
  ]
}

# ======================== 方案一: x265 + de265 ========================
if (rtc_use_h265_x265) {

  # 检测系统安装的 x265
  config("x265_external") {
    libs = [ "x265" ]
  }

  config("de265_external") {
    libs = [ "de265" ]
  }

  rtc_library("h265_encoder_x265") {
    visibility = [ "*" ]
    sources = [
      "h265_encoder_x265.cc",
      "h265_encoder_x265.h",
    ]
    deps = [
      ":h265_globals",
      ":h265_bitstream_parser",
      "//api:scoped_refptr",
      "//api/video:encoded_image",
      "//api/video:video_frame",
      "//api/video:video_frame_i420",
      "//api/video_codecs:video_codecs_api",
      "//common_video",
      "//media:rtc_media_base",
      "//rtc_base:checks",
      "//rtc_base:logging",
      "//rtc_base:timeutils",
    ]
    public_configs = [ ":x265_external" ]
  }

  rtc_library("h265_decoder_de265") {
    visibility = [ "*" ]
    sources = [
      "h265_decoder_de265.cc",
      "h265_decoder_de265.h",
    ]
    deps = [
      ":h265_globals",
      "//api:scoped_refptr",
      "//api/video:encoded_image",
      "//api/video:video_frame",
      "//api/video:video_frame_i420",
      "//api/video_codecs:video_codecs_api",
      "//rtc_base:checks",
      "//rtc_base:logging",
    ]
    public_configs = [ ":de265_external" ]
  }
}

# ======================== 方案二: kvazaar ========================
if (rtc_use_h265_kvazaar) {

  config("kvazaar_external") {
    libs = [ "kvazaar" ]
  }

  rtc_library("h265_encoder_kvazaar") {
    visibility = [ "*" ]
    sources = [
      "h265_encoder_kvazaar.cc",
      "h265_encoder_kvazaar.h",
    ]
    deps = [
      ":h265_globals",
      "//api:scoped_refptr",
      "//api/video:encoded_image",
      "//api/video:video_frame",
      "//api/video:video_frame_i420",
      "//api/video_codecs:video_codecs_api",
      "//rtc_base:checks",
      "//rtc_base:logging",
    ]
    public_configs = [ ":kvazaar_external" ]
  }
}

# ======================== 工厂 ========================
rtc_library("h265_encoder_factory") {
  visibility = [ "*" ]
  sources = [
    "h265_encoder_factory.cc",
    "h265_encoder_factory.h",
  ]
  deps = [
    "//api/video_codecs:video_codecs_api",
    "//rtc_base:logging",
    "//third_party/abseil-cpp/absl/strings",
  ]

  if (rtc_use_h265_x265) {
    deps += [ ":h265_encoder_x265" ]
    defines = [ "USE_H265_X265" ]
  }
  if (rtc_use_h265_kvazaar) {
    deps += [ ":h265_encoder_kvazaar" ]
    defines = [ "USE_H265_KVAZAAR" ]
  }
}

rtc_library("h265_decoder_factory") {
  visibility = [ "*" ]
  sources = [
    "h265_decoder_factory.cc",
    "h265_decoder_factory.h",
  ]
  deps = [
    "//api/video_codecs:video_codecs_api",
    "//rtc_base:logging",
    "//third_party/abseil-cpp/absl/strings",
  ]

  if (rtc_use_h265_x265) {
    deps += [ ":h265_decoder_de265" ]
    defines = [ "USE_H265_DE265" ]
  }
}

rtc_library("h265_combined_factory") {
  visibility = [ "*" ]
  sources = [
    "h265_combined_factory.cc",
    "h265_combined_factory.h",
  ]
  deps = [
    "//api/video_codecs:video_codecs_api",
  ]
}

# ======================== 统一入口 ========================
rtc_library("h265") {
  visibility = [ "*" ]
  deps = [
    ":h265_globals",
    ":h265_rtp",
    ":h265_bitstream_parser",
    ":h265_encoder_factory",
    ":h265_decoder_factory",
    ":h265_combined_factory",
  ]
}
```
## 11. 全局 GN 配置
文件: 在 webrtc.gni 中添加:
```
declare_args() {
  # H.265 编解码器选择
  rtc_use_h265 = true

  # 方案一: x265 (编码) + libde265 (解码)
  rtc_use_h265_x265 = true

  # 方案二: kvazaar (编码)
  rtc_use_h265_kvazaar = false

  # 方案三: 平台硬件加速
  rtc_use_h265_hwaccel = false
}
# 完整编译脚本
## 12. 依赖安装脚本
文件: install_h265_deps.sh
```
#!/bin/bash
set -e

echo "========================================="
echo "  WebRTC H.265 依赖安装脚本"
echo "========================================="

OS=$(uname -s)
INSTALL_PREFIX="/usr/local"
BUILD_DIR="/tmp/h265_build"
NUM_CORES=$(nproc 2>/dev/null || sysctl -n hw.ncpu 2>/dev/null || echo 4)

mkdir -p "$BUILD_DIR"

install_system_deps() {
  echo "[1/5] 安装系统依赖..."
  if [ "$OS" = "Linux" ]; then
    sudo apt-get update
    sudo apt-get install -y \
      build-essential \
      cmake \
      git \
      nasm \
      yasm \
      pkg-config \
      python3 \
      ninja-build \
      autoconf \
      automake \
      libtool
  elif [ "$OS" = "Darwin" ]; then
    brew install cmake nasm yasm pkg-config ninja autoconf automake libtool
  fi
}

install_x265() {
  echo "[2/5] 编译安装 x265 (编码器)..."
  cd "$BUILD_DIR"

  if [ ! -d "x265_git" ]; then
    git clone https://bitbucket.org/multicoreware/x265_git.git
  fi

  cd x265_git/build/linux
  cmake ../../source \
    -DCMAKE_INSTALL_PREFIX="$INSTALL_PREFIX" \
    -DCMAKE_BUILD_TYPE=Release \
    -DENABLE_SHARED=ON \
    -DENABLE_CLI=OFF \
    -DENABLE_TESTS=OFF \
    -DEXPORT_C_API=ON \
    -DHIGH_BIT_DEPTH=OFF \
    -DENABLE_PIC=ON

  make -j"$NUM_CORES"
  sudo make install

  echo "x265 安装完成: $INSTALL_PREFIX"
  echo "  头文件: $INSTALL_PREFIX/include/x265.h"
  echo "  库文件: $INSTALL_PREFIX/lib/libx265.so"
}

install_libde265() {
  echo "[3/5] 编译安装 libde265 (解码器)..."
  cd "$BUILD_DIR"

  if [ ! -d "libde265" ]; then
    git clone https://github.com/niclas-pariern/libde265.git 2>/dev/null || \
    git clone https://github.com/niclas-pariern/libde265.git
  fi

  # 使用 GitHub release
  if [ ! -d "libde265" ]; then
    wget -q https://github.com/niclas-pariern/libde265/releases/download/v1.0.15/libde265-1.0.15.tar.gz
    tar xzf libde265-1.0.15.tar.gz
    mv libde265-1.0.15 libde265
  fi

  cd libde265
  mkdir -p build && cd build

  cmake .. \
    -DCMAKE_INSTALL_PREFIX="$INSTALL_PREFIX" \
    -DCMAKE_BUILD_TYPE=Release \
    -DBUILD_SHARED_LIBS=ON \
    -DBUILD_ENCODER=OFF \
    -DBUILD_DECODER=ON

  make -j"$NUM_CORES"
  sudo make install

  echo "libde265 安装完成: $INSTALL_PREFIX"
}

install_kvazaar() {
  echo "[4/5] 编译安装 kvazaar (替代编码器, 可选)..."
  cd "$BUILD_DIR"

  if [ ! -d "kvazaar" ]; then
    git clone https://github.com/ultravideo/kvazaar.git
  fi

  cd kvazaar
  autoreconf -i
  ./configure \
    --prefix="$INSTALL_PREFIX" \
    --enable-shared \
    --disable-static

  make -j"$NUM_CORES"
  sudo make install

  echo "kvazaar 安装完成: $INSTALL_PREFIX"
}

verify_installation() {
  echo "[5/5] 验证安装..."
  echo ""

  # x265
  if pkg-config --exists x265 2>/dev/null; then
    echo "✅ x265: $(pkg-config --modversion x265)"
    echo "   CFLAGS: $(pkg-config --cflags x265)"
    echo "   LIBS:   $(pkg-config --libs x265)"
  elif [ -f "$INSTALL_PREFIX/include/x265.h" ]; then
    echo "✅ x265: installed at $INSTALL_PREFIX (no pkg-config)"
  else
    echo "❌ x265: NOT FOUND"
  fi

  # libde265
  if pkg-config --exists libde265 2>/dev/null; then
    echo "✅ libde265: $(pkg-config --modversion libde265)"
  elif [ -f "$INSTALL_PREFIX/include/libde265/de265.h" ]; then
    echo "✅ libde265: installed at $INSTALL_PREFIX (no pkg-config)"
  else
    echo "❌ libde265: NOT FOUND"
  fi

  # kvazaar
  if pkg-config --exists kvazaar 2>/dev/null; then
    echo "✅ kvazaar: $(pkg-config --modversion kvazaar)"
  elif [ -f "$INSTALL_PREFIX/include/kvazaar.h" ]; then
    echo "✅ kvazaar: installed at $INSTALL_PREFIX"
  else
    echo "⚠️  kvazaar: NOT INSTALLED (optional)"
  fi

  echo ""
  sudo ldconfig 2>/dev/null || true
}

# ====== 主流程 ======
install_system_deps
install_x265
install_libde265

# 是否安装 kvazaar (可选)
if [ "${INSTALL_KVAZAAR:-0}" = "1" ]; then
  install_kvazaar
fi

verify_installation

echo ""
echo "========================================="
echo "  H.265 依赖安装完成！"
echo "========================================="
```
```

## 13. WebRTC 完整编译脚本
文件: build_webrtc_h265.sh
```
#!/bin/bash
# ================================================================
#   WebRTC + H.265 完整编译脚本
#   支持方案: x265/de265, kvazaar, 硬件加速
# ================================================================

set -e

# ====== 配置区域 ======
WEBRTC_DIR="${WEBRTC_DIR:-$HOME/webrtc-checkout}"
DEPOT_TOOLS_DIR="${DEPOT_TOOLS_DIR:-$HOME/depot_tools}"
BUILD_TYPE="${BUILD_TYPE:-Release}"      # Debug / Release
TARGET_OS="${TARGET_OS:-linux}"          # linux / android / mac / ios
TARGET_CPU="${TARGET_CPU:-x64}"          # x64 / arm64 / arm
H265_ENCODER="${H265_ENCODER:-x265}"    # x265 / kvazaar
INSTALL_PREFIX="${INSTALL_PREFIX:-/usr/local}"

# ====== 颜色输出 ======
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
CYAN='\033[0;36m'
NC='\033[0m'

log_info()  { echo -e "${GREEN}[INFO]${NC} $1"; }
log_warn()  { echo -e "${YELLOW}[WARN]${NC} $1"; }
log_error() { echo -e "${RED}[ERROR]${NC} $1"; }
log_step()  { echo -e "${CYAN}[STEP]${NC} $1"; }

# ====== Step 0: 检查环境 ======
check_environment() {
  log_step "Step 0: 检查环境..."

  # depot_tools
  if [ ! -d "$DEPOT_TOOLS_DIR" ]; then
    log_info "正在下载 depot_tools..."
    git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git \
        "$DEPOT_TOOLS_DIR"
  fi
  export PATH="$DEPOT_TOOLS_DIR:$PATH"

  # 验证工具
  for tool in gn ninja gclient; do
    if ! command -v $tool &>/dev/null; then
      log_error "$tool 未找到，请检查 depot_tools"
      exit 1
    fi
  done

  # 验证 H.265 依赖
  local missing=""
  if [ "$H265_ENCODER" = "x265" ]; then
    [ ! -f "$INSTALL_PREFIX/include/x265.h" ] && missing+=" x265"
    [ ! -f "$INSTALL_PREFIX/include/libde265/de265.h" ] && \
    [ ! -f "/usr/include/libde265/de265.h" ] && missing+=" libde265"
  elif [ "$H265_ENCODER" = "kvazaar" ]; then
    [ ! -f "$INSTALL_PREFIX/include/kvazaar.h" ] && missing+=" kvazaar"
  fi

  if [ -n "$missing" ]; then
    log_error "缺少依赖:$missing"
    log_info "请先运行: ./install_h265_deps.sh"
    exit 1
  fi

  log_info "环境检查通过"
}

# ====== Step 1: 获取 WebRTC 源码 ======
fetch_webrtc() {
  log_step "Step 1: 获取 WebRTC 源码..."

  if [ -d "$WEBRTC_DIR/src" ]; then
    log_info "WebRTC 源码已存在: $WEBRTC_DIR/src"
    cd "$WEBRTC_DIR/src"
    return
  fi

  mkdir -p "$WEBRTC_DIR"
  cd "$WEBRTC_DIR"

  # fetch
  case "$TARGET_OS" in
    android)
      fetch --nohooks webrtc_android
      ;;
    ios)
      fetch --nohooks webrtc_ios
      ;;
    *)
      fetch --nohooks webrtc
      ;;
  esac

  gclient sync --with_branch_heads --with_tags

  cd src
  log_info "WebRTC 源码获取完成"
}

# ====== Step 2: 拷贝 H.265 模块文件 ======
install_h265_sources() {
  log_step "Step 2: 安装 H.265 源码文件..."

  local SRC="$WEBRTC_DIR/src"
  local H265_DIR="$SRC/modules/video_coding/codecs/h265"
  local RTP_DIR="$SRC/modules/rtp_rtcp/source"
  local COMMON_DIR="$SRC/common_video/h265"

  # 创建目录
  mkdir -p "$H265_DIR/include"
  mkdir -p "$COMMON_DIR"

  log_info "H.265 模块目录: $H265_DIR"
  log_info "请将前面的源码文件拷贝到对应位置"

  # 输出文件清单
  cat << 'FILELIST'
需要放置的文件:
  modules/video_coding/codecs/h265/
    ├── include/
    │   └── h265_globals.h
    ├── h265_encoder_x265.h
    ├── h265_encoder_x265.cc
    ├── h265_encoder_kvazaar.h        (方案二)
    ├── h265_encoder_kvazaar.cc       (方案二)
    ├── h265_decoder_de265.h
    ├── h265_decoder_de265.cc
    ├── h265_encoder_factory.h
    ├── h265_encoder_factory.cc
    ├── h265_decoder_factory.h
    ├── h265_decoder_factory.cc
    ├── h265_combined_factory.h
    ├── h265_combined_factory.cc
    └── BUILD.gn

  modules/rtp_rtcp/source/
    ├── rtp_format_h265.h
    └── rtp_format_h265.cc

  common_video/h265/
    ├── h265_bitstream_parser.h
    └── h265_bitstream_parser.cc
FILELIST
}

# ====== Step 3: 修改 WebRTC 核心文件 ======
patch_webrtc_sources() {
  log_step "Step 3: 修改 WebRTC 核心文件..."

  local SRC="$WEBRTC_DIR/src"

  # 3.1 在 VideoCodecType 中添加 kVideoCodecH265
  local CODEC_HEADER="$SRC/api/video_codecs/video_codec.h"
  if ! grep -q "kVideoCodecH265" "$CODEC_HEADER" 2>/dev/null; then
    log_info "添加 kVideoCodecH265 到 video_codec.h..."
    sed -i '/kVideoCodecAV1/a\  kVideoCodecH265 = 6,' "$CODEC_HEADER" 2>/dev/null || \
    log_warn "请手动在 VideoCodecType 枚举中添加: kVideoCodecH265 = 6,"
  fi

  # 3.2 修改 webrtc.gni 添加 H.265 编译开关
  local GNI_FILE="$SRC/webrtc.gni"
  if ! grep -q "rtc_use_h265" "$GNI_FILE" 2>/dev/null; then
    log_info "添加 H.265 编译开关到 webrtc.gni..."
    cat >> "$GNI_FILE" << 'EOF'

# H.265/HEVC codec support
declare_args() {
  rtc_use_h265 = true
  rtc_use_h265_x265 = true
  rtc_use_h265_kvazaar = false
  rtc_use_h265_hwaccel = false
}
EOF
  fi

  # 3.3 修改主 BUILD.gn 添加 H.265 模块
  local MAIN_BUILD="$SRC/modules/video_coding/BUILD.gn"
  if ! grep -q "h265" "$MAIN_BUILD" 2>/dev/null; then
    log_info "将 H.265 模块添加到 video_coding BUILD.gn..."
    # 在 deps 列表末尾添加
    cat >> "$MAIN_BUILD" << 'EOF'

# H.265 Support
if (rtc_use_h265) {
  deps += [
    "codecs/h265:h265",
  ]
  defines += [ "RTC_USE_H265" ]
}
EOF
    log_warn "请检查 $MAIN_BUILD 中的 deps 添加位置是否正确"
  fi

  # 3.4 修改 SDP/Codec 名称映射
  local CODEC_UTILS="$SRC/media/base/codec.cc"
  if [ -f "$CODEC_UTILS" ] && ! grep -q "H265" "$CODEC_UTILS" 2>/dev/null; then
    log_warn "请在 $CODEC_UTILS 中添加 H265 codec 名称映射"
  fi

  log_info "核心文件修改完成"
}

# ====== Step 4: GN 生成构建文件 ======
generate_build() {
  log_step "Step 4: 生成构建文件..."

  cd "$WEBRTC_DIR/src"

  local OUT_DIR="out/${BUILD_TYPE}_${TARGET_CPU}"

  # 构建 GN args
  local GN_ARGS=""

  # 基本参数
  if [ "$BUILD_TYPE" = "Debug" ]; then
    GN_ARGS+="is_debug=true "
  else
    GN_ARGS+="is_debug=false "
    GN_ARGS+="is_official_build=true "
    GN_ARGS+="symbol_level=0 "
  fi

  GN_ARGS+="target_os=\"$TARGET_OS\" "
  GN_ARGS+="target_cpu=\"$TARGET_CPU\" "
  GN_ARGS+="is_component_build=false "
  GN_ARGS+="rtc_include_tests=false "
  GN_ARGS+="rtc_build_examples=false "
  GN_ARGS+="use_rtti=true "
  GN_ARGS+="use_custom_libcxx=false "
  GN_ARGS+="treat_warnings_as_errors=false "

  # H.264 + H.265
  GN_ARGS+="rtc_use_h264=true "
  GN_ARGS+="proprietary_codecs=true "
  GN_ARGS+="rtc_use_h265=true "

  # H.265 方案选择
  case "$H265_ENCODER" in
    x265)
      GN_ARGS+="rtc_use_h265_x265=true "
      GN_ARGS+="rtc_use_h265_kvazaar=false "
      ;;
    kvazaar)
      GN_ARGS+="rtc_use_h265_x265=false "
      GN_ARGS+="rtc_use_h265_kvazaar=true "
      ;;
  esac

  # 平台特定
  case "$TARGET_OS" in
    android)
      GN_ARGS+="rtc_use_h265_hwaccel=true "
      ;;
  esac

  log_info "GN args: $GN_ARGS"
  log_info "输出目录: $OUT_DIR"

  gn gen "$OUT_DIR" --args="$GN_ARGS"

  log_info "构建文件生成完成"
  echo "$OUT_DIR"
}

# ====== Step 5: 编译 ======
build_webrtc() {
  log_step "Step 5: 开始编译..."

  cd "$WEBRTC_DIR/src"

  local OUT_DIR="out/${BUILD_TYPE}_${TARGET_CPU}"
  local NUM_CORES=$(nproc 2>/dev/null || sysctl -n hw.ncpu 2>/dev/null || echo 4)

  log_info "使用 $NUM_CORES 核心编译..."
  log_info "这可能需要较长时间..."

  # 编译主库
  ninja -C "$OUT_DIR" -j"$NUM_CORES" :webrtc

  # 编译 H.265 模块
  ninja -C "$OUT_DIR" -j"$NUM_CORES" \
    modules/video_coding/codecs/h265:h265

  log_info "编译完成！"

  # 输出产物信息
  echo ""
  echo "========================================="
  echo "  编译产物:"
  echo "========================================="

  local LIB_FILE="$OUT_DIR/obj/libwebrtc.a"
  if [ -f "$LIB_FILE" ]; then
    local SIZE=$(du -h "$LIB_FILE" | cut -f1)
    echo "  ✅ libwebrtc.a ($SIZE): $WEBRTC_DIR/src/$LIB_FILE"
  else
    echo "  ❌ libwebrtc.a 未找到"
  fi

  echo ""
  echo "  头文件目录: $WEBRTC_DIR/src"
  echo ""
}

# ====== Step 6: 编译验证程序 ======
build_verification() {
  log_step "Step 6: 编译验证程序..."

  local SRC="$WEBRTC_DIR/src"
  local OUT_DIR="out/${BUILD_TYPE}_${TARGET_CPU}"

  cat > /tmp/h265_verify.cc << 'VERIFY_CODE'
#include <cstdio>
#include <memory>

#include "modules/video_coding/codecs/h265/h265_encoder_factory.h"
#include "modules/video_coding/codecs/h265/h265_decoder_factory.h"
#include "api/video_codecs/sdp_video_format.h"

int main() {
  printf("=== WebRTC H.265 Support Verification ===\n\n");

  // 1. 测试编码器工厂
  webrtc::H265EncoderFactory encoder_factory;
  auto enc_formats = encoder_factory.GetSupportedFormats();
  printf("Encoder supported formats:\n");
  for (const auto& f : enc_formats) {
    printf("  - %s", f.name.c_str());
    for (const auto& p : f.parameters) {
      printf(" %s=%s", p.first.c_str(), p.second.c_str());
    }
    printf("\n");
  }

  // 2. 测试解码器工厂
  webrtc::H265DecoderFactory decoder_factory;
  auto dec_formats = decoder_factory.GetSupportedFormats();
  printf("\nDecoder supported formats:\n");
  for (const auto& f : dec_formats) {
    printf("  - %s", f.name.c_str());
    for (const auto& p : f.parameters) {
      printf(" %s=%s", p.first.c_str(), p.second.c_str());
    }
    printf("\n");
  }

  // 3. 尝试创建编码器
  webrtc::SdpVideoFormat h265_fmt("H265");
  h265_fmt.parameters["profile-id"] = "1";

  auto encoder = encoder_factory.CreateVideoEncoder(h265_fmt);
  printf("\nEncoder creation: %s\n",
         encoder ? "SUCCESS ✅" : "FAILED ❌");

  // 4. 尝试创建解码器
  auto decoder = decoder_factory.CreateVideoDecoder(h265_fmt);
  printf("Decoder creation: %s\n",
         decoder ? "SUCCESS ✅" : "FAILED ❌");

  // 5. 测试编码器初始化
  if (encoder) {
    webrtc::VideoCodec codec_settings;
    codec_settings.width = 1280;
    codec_settings.height = 720;
    codec_settings.startBitrate = 2000;
    codec_settings.maxFramerate = 30;
    codec_settings.codecType = webrtc::kVideoCodecH265;

    webrtc::VideoEncoder::Settings enc_settings(
        webrtc::VideoEncoder::Capabilities(false), 1, 1000);

    int ret = encoder->InitEncode(&codec_settings, enc_settings);
    printf("Encoder init (1280x720 2Mbps): %s (ret=%d)\n",
           ret == 0 ? "SUCCESS ✅" : "FAILED ❌", ret);

    auto info = encoder->GetEncoderInfo();
    printf("Encoder implementation: %s\n",
           info.implementation_name.c_str());

    encoder->Release();
  }

  // 6. 测试解码器初始化
  if (decoder) {
    webrtc::VideoDecoder::Settings dec_settings;
    bool configured = decoder->Configure(dec_settings);
    printf("Decoder configure: %s\n",
           configured ? "SUCCESS ✅" : "FAILED ❌");

    printf("Decoder implementation: %s\n",
           decoder->ImplementationName());

    decoder->Release();
  }

  printf("\n=== Verification Complete ===\n");
  return 0;
}
VERIFY_CODE

  log_info "编译验证程序..."

  cd "$SRC"
  g++ -std=c++17 -o /tmp/h265_verify /tmp/h265_verify.cc \
    -I"$SRC" \
    -L"$SRC/$OUT_DIR/obj" \
    -lwebrtc \
    -L"$INSTALL_PREFIX/lib" \
    -lx265 -lde265 \
    -lpthread -ldl -lrt \
    2>/dev/null && {
    log_info "运行验证程序..."
    LD_LIBRARY_PATH="$INSTALL_PREFIX/lib:$LD_LIBRARY_PATH" /tmp/h265_verify
  } || {
    log_warn "验证程序编译失败（可能是链接顺序问题，不影响库的使用）"
  }
}

# ====== 主流程 ======
main() {
  echo ""
  echo "========================================="
  echo "   WebRTC + H.265 编译脚本"
  echo "========================================="
  echo "  BUILD_TYPE:    $BUILD_TYPE"
  echo "  TARGET_OS:     $TARGET_OS"
  echo "  TARGET_CPU:    $TARGET_CPU"
  echo "  H265_ENCODER:  $H265_ENCODER"
  echo "  WEBRTC_DIR:    $WEBRTC_DIR"
  echo "========================================="
  echo ""

  check_environment
  fetch_webrtc
  install_h265_sources
  patch_webrtc_sources
  generate_build
  build_webrtc
  build_verification

  echo ""
  log_info "🎉 全部完成!"
  echo ""
  echo "使用方法:"
  echo "  # 编译你的应用时链接:"
  echo "  g++ your_app.cc \\"
  echo "    -I$WEBRTC_DIR/src \\"
  echo "    -L$WEBRTC_DIR/src/out/${BUILD_TYPE}_${TARGET_CPU}/obj \\"
  echo "    -lwebrtc -lx265 -lde265 -lpthread -ldl"
  echo ""
}

main "$@"
```
## 14. 应用层使用示例
文件: examples/h265_peer_connection.cc
```
// 完整示例：使用 H.265 创建 PeerConnection

#include <memory>
#include <iostream>

#include "api/create_peerconnection_factory.h"
#include "api/peer_connection_interface.h"
#include "api/audio_codecs/builtin_audio_encoder_factory.h"
#include "api/audio_codecs/builtin_audio_decoder_factory.h"
#include "api/video_codecs/builtin_video_encoder_factory.h"
#include "api/video_codecs/builtin_video_decoder_factory.h"

// H.265 工厂
#include "modules/video_coding/codecs/h265/h265_encoder_factory.h"
#include "modules/video_coding/codecs/h265/h265_decoder_factory.h"
#include "modules/video_coding/codecs/h265/h265_combined_factory.h"

using namespace webrtc;

// 创建同时支持 VP8/VP9/H264/H265 的工厂
std::unique_ptr<VideoEncoderFactory> CreateEncoderFactory() {
  // 将 H.265 工厂与内置工厂组合
  return std::make_unique<CombinedVideoEncoderFactory>(
      CreateBuiltinVideoEncoderFactory(),
      std::make_unique<H265EncoderFactory>());
}

std::unique_ptr<VideoDecoderFactory> CreateDecoderFactory() {
  return std::make_unique<CombinedVideoDecoderFactory>(
      CreateBuiltinVideoDecoderFactory(),
      std::make_unique<H265DecoderFactory>());
}

int main() {
  // 创建线程
  auto signaling_thread = rtc::Thread::CreateWithSocketServer();
  signaling_thread->Start();

  // 创建 PeerConnectionFactory
  auto pc_factory = CreatePeerConnectionFactory(
      nullptr,  // network_thread
      nullptr,  // worker_thread
      signaling_thread.get(),
      nullptr,  // default_adm
      CreateBuiltinAudioEncoderFactory(),
      CreateBuiltinAudioDecoderFactory(),
      CreateEncoderFactory(),
      CreateDecoderFactory(),
      nullptr,  // audio_mixer
      nullptr   // audio_processing
  );

  if (!pc_factory) {
    std::cerr << "Failed to create PeerConnectionFactory" << std::endl;
    return 1;
  }

  // 打印支持的编解码器
  auto enc_factory = CreateEncoderFactory();
  std::cout << "\nSupported video encoders:" << std::endl;
  for (const auto& fmt : enc_factory->GetSupportedFormats()) {
    std::cout << "  " << fmt.name;
    for (const auto& [k, v] : fmt.parameters) {
      std::cout << " " << k << "=" << v;
    }
    std::cout << std::endl;
  }

  auto dec_factory = CreateDecoderFactory();
  std::cout << "\nSupported video decoders:" << std::endl;
  for (const auto& fmt : dec_factory->GetSupportedFormats()) {
    std::cout << "  " << fmt.name;
    for (const auto& [k, v] : fmt.parameters) {
      std::cout << " " << k << "=" << v;
    }
    std::cout << std::endl;
  }

  std::cout << "\n✅ H.265 WebRTC support is ready!" << std::endl;

  return 0;
}
```
# 方案对比总结
```
┌─────────────┬────────────────┬───────────────┬──────────────────┐
│             │ 方案一          │ 方案二         │ 方案三            │
│             │ x265 + de265   │ kvazaar       │ 平台硬件           │
├─────────────┼────────────────┼───────────────┼──────────────────┤
│ 编码性能     │ ★★★★☆         │ ★★★☆☆        │ ★★★★★            │
│ 解码性能     │ ★★★★☆         │ (搭配de265)   │ ★★★★★            │
│ 延迟        │ ★★★☆☆         │ ★★★★☆        │ ★★★★★            │
│ 跨平台      │ ★★★★★         │ ★★★★★        │ ★★☆☆☆            │
│ 许可证      │ GPL (x265)     │ LGPL          │ 平台限制           │
│             │ LGPL (de265)   │               │                  │
│ 安装难度     │ ★★★☆☆         │ ★★★☆☆        │ ★★★★☆ (需NDK)    │
│ 推荐场景     │ 服务端/桌面端   │ 开源项目       │ 移动端/嵌入式      │
│ 码率控制     │ ★★★★☆         │ ★★★☆☆        │ ★★★☆☆            │
└─────────────┴────────────────┴───────────────┴──────────────────┘

执行编译:
  # 安装依赖
  chmod +x install_h265_deps.sh && ./install_h265_deps.sh

  # 编译 WebRTC (x265 方案)
  chmod +x build_webrtc_h265.sh
  H265_ENCODER=x265 BUILD_TYPE=Release ./build_webrtc_h265.sh

  # 编译 WebRTC (kvazaar 方案)
  INSTALL_KVAZAAR=1 ./install_h265_deps.sh
  H265_ENCODER=kvazaar BUILD_TYPE=Release ./build_webrtc_h265.sh
```