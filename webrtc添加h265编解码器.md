## WebRTC 添加 H.265 (HEVC) 支持 — 完整实现指南
### 整体架构
┌─────────────────────────────────────────────┐
│              Application Layer               │
├─────────────────────────────────────────────┤
│              WebRTC PeerConnection           │
├──────────────┬──────────────┬───────────────┤
│   H.264      │   H.265 ✨   │   VP8/VP9     │
│   Encoder    │   Encoder    │   Encoder     │
│   Decoder    │   Decoder    │   Decoder     │
├──────────────┴──────────────┴───────────────┤
│     FFmpeg / Hardware Acceleration Layer      │
├─────────────────────────────────────────────┤
│         RTP Packetizer / Depacketizer        │
├─────────────────────────────────────────────┤
│              Network Transport               │
└─────────────────────────────────────────────┘

### 一、前置准备
#### 1.1 获取WebRTC源码
```
# 安装 depot_tools
git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
export PATH=$PWD/depot_tools:$PATH

# 获取 WebRTC 源码
mkdir webrtc-checkout && cd webrtc-checkout
fetch --nohooks webrtc
gclient sync

cd src
git checkout -b h265-support branch-heads/6045  # 选择一个稳定分支
```
#### 1.2 安装 FFmpeg（含 HEVC 支持）
```
# Ubuntu/Debian
sudo apt-get install -y \
    libavcodec-dev \
    libavformat-dev \
    libavutil-dev \
    libswscale-dev \
    libx265-dev \
    nasm yasm

# 或从源码编译 FFmpeg（推荐，确保 HEVC 支持）
git clone https://git.ffmpeg.org/ffmpeg.git
cd ffmpeg
./configure \
    --enable-shared \
    --enable-libx265 \
    --enable-gpl \
    --enable-decoder=hevc \
    --enable-encoder=libx265 \
    --enable-parser=hevc \
    --prefix=/usr/local
make -j$(nproc)
sudo make install
sudo ldconfig
```
### 二、核心代码实现
#### 2.1 定义 H.265 编解码器常量
文件: modules/video_coding/codecs/h265/include/h265_globals.h
```
#ifndef MODULES_VIDEO_CODING_CODECS_H265_INCLUDE_H265_GLOBALS_H_
#define MODULES_VIDEO_CODING_CODECS_H265_INCLUDE_H265_GLOBALS_H_

#include <string>
#include "api/video_codecs/video_codec.h"

namespace webrtc {

// H.265 Profile 定义
enum class H265Profile : uint8_t {
  kProfileMain = 1,
  kProfileMain10 = 2,
  kProfileMainStillPicture = 3,
  kProfileRangeExtensions = 4,
};

// H.265 Level 定义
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

// NAL Unit Types for H.265
enum H265NalUnitType {
  kH265NalTrailN       = 0,
  kH265NalTrailR       = 1,
  kH265NalTsaN         = 2,
  kH265NalTsaR         = 3,
  kH265NalStsaN        = 4,
  kH265NalStsaR        = 5,
  kH265NalRadlN        = 6,
  kH265NalRadlR        = 7,
  kH265NalRaslN        = 8,
  kH265NalRaslR        = 9,
  kH265NalBlaWLp       = 16,
  kH265NalBlaWRadl     = 17,
  kH265NalBlaNLp       = 18,
  kH265NalIdrWRadl     = 19,
  kH265NalIdrNLp       = 20,
  kH265NalCra          = 21,
  kH265NalVps          = 32,
  kH265NalSps          = 33,
  kH265NalPps          = 34,
  kH265NalAud          = 35,
  kH265NalEosNut       = 36,
  kH265NalEobNut       = 37,
  kH265NalFdNut        = 38,
  kH265NalSeiPrefix    = 39,
  kH265NalSeiSuffix    = 40,
};

struct H265CodecSettings {
  H265Profile profile = H265Profile::kProfileMain;
  H265Level   level   = H265Level::kLevel3_1;
  std::string profile_space;
  uint8_t     tier = 0;  // 0 = Main tier, 1 = High tier
};

// 判断是否为关键帧 NAL 类型
inline bool IsH265KeyframeNalUnitType(uint8_t nal_type) {
  return nal_type == kH265NalBlaWLp   ||
         nal_type == kH265NalBlaWRadl  ||
         nal_type == kH265NalBlaNLp    ||
         nal_type == kH265NalIdrWRadl  ||
         nal_type == kH265NalIdrNLp    ||
         nal_type == kH265NalCra;
}

}  // namespace webrtc

#endif  // MODULES_VIDEO_CODING_CODECS_H265_INCLUDE_H265_GLOBALS_H_
```
### 2.2 H.265 编码器（基于 FFmpeg/libx265）
文件: modules/video_coding/codecs/h265/h265_encoder_impl.h
```
#ifndef MODULES_VIDEO_CODING_CODECS_H265_H265_ENCODER_IMPL_H_
#define MODULES_VIDEO_CODING_CODECS_H265_H265_ENCODER_IMPL_H_

#include <memory>
#include <vector>

#include "api/video/encoded_image.h"
#include "api/video_codecs/video_encoder.h"
#include "common_video/h265/h265_bitstream_parser.h"
#include "modules/video_coding/codecs/h265/include/h265_globals.h"

extern "C" {
#include <libavcodec/avcodec.h>
#include <libavutil/imgutils.h>
#include <libavutil/opt.h>
#include <libswscale/swscale.h>
}

namespace webrtc {

class H265EncoderImpl : public VideoEncoder {
 public:
  explicit H265EncoderImpl(const cricket::VideoCodec& codec);
  ~H265EncoderImpl() override;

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
  bool InitFFmpegEncoder(int width, int height, int fps, int bitrate_kbps);
  void ReleaseFFmpegEncoder();
  bool EncodeFrame(const VideoFrame& input_frame, bool force_keyframe);

  // FFmpeg 相关
  const AVCodec*       codec_           = nullptr;
  AVCodecContext*      codec_ctx_       = nullptr;
  AVFrame*             av_frame_        = nullptr;
  AVPacket*            av_packet_       = nullptr;
  SwsContext*          sws_ctx_         = nullptr;

  // WebRTC 回调
  EncodedImageCallback* encoded_callback_ = nullptr;

  // 编码参数
  int32_t              width_           = 0;
  int32_t              height_          = 0;
  int32_t              target_bitrate_kbps_ = 0;
  int32_t              max_frame_rate_  = 30;
  uint32_t             frame_count_     = 0;
  VideoCodecMode       mode_            = VideoCodecMode::kRealtimeVideo;

  // 编码器配置
  H265CodecSettings    h265_settings_;

  // 帧时间戳管理
  int64_t              pts_             = 0;

  bool                 is_initialized_  = false;
};

}  // namespace webrtc

#endif  // MODULES_VIDEO_CODING_CODECS_H265_H265_ENCODER_IMPL_H_
```
文件: modules/video_coding/codecs/h265/h265_encoder_impl.cc
```
#include "modules/video_coding/codecs/h265/h265_encoder_impl.h"

#include "api/video/i420_buffer.h"
#include "api/video/video_frame_buffer.h"
#include "common_video/libyuv/include/webrtc_libyuv.h"
#include "modules/video_coding/utility/simulcast_rate_allocator.h"
#include "rtc_base/checks.h"
#include "rtc_base/logging.h"
#include "rtc_base/time_utils.h"

namespace webrtc {

namespace {
// H.265 码率控制参数
constexpr int kMinBitrateKbps = 100;
constexpr int kMaxBitrateKbps = 40000;
constexpr int kDefaultBitrateKbps = 2000;
}  // namespace

H265EncoderImpl::H265EncoderImpl(const cricket::VideoCodec& codec) {
  RTC_LOG(LS_INFO) << "H265EncoderImpl created";
}

H265EncoderImpl::~H265EncoderImpl() {
  Release();
}

int32_t H265EncoderImpl::InitEncode(const VideoCodec* codec_settings,
                                     const Settings& settings) {
  if (!codec_settings) {
    RTC_LOG(LS_ERROR) << "H265 InitEncode: codec_settings is null";
    return WEBRTC_VIDEO_CODEC_ERR_PARAMETER;
  }

  width_  = codec_settings->width;
  height_ = codec_settings->height;
  target_bitrate_kbps_ = codec_settings->startBitrate > 0
                             ? codec_settings->startBitrate
                             : kDefaultBitrateKbps;
  max_frame_rate_ = codec_settings->maxFramerate > 0
                        ? codec_settings->maxFramerate
                        : 30;
  mode_ = codec_settings->mode;

  RTC_LOG(LS_INFO) << "H265 InitEncode: " << width_ << "x" << height_
                   << " @ " << max_frame_rate_ << "fps, "
                   << target_bitrate_kbps_ << " kbps";

  if (!InitFFmpegEncoder(width_, height_, max_frame_rate_,
                          target_bitrate_kbps_)) {
    return WEBRTC_VIDEO_CODEC_ERROR;
  }

  is_initialized_ = true;
  return WEBRTC_VIDEO_CODEC_OK;
}

bool H265EncoderImpl::InitFFmpegEncoder(int width, int height,
                                          int fps, int bitrate_kbps) {
  // 查找 H.265 编码器
  codec_ = avcodec_find_encoder(AV_CODEC_ID_HEVC);
  if (!codec_) {
    // 尝试使用 libx265
    codec_ = avcodec_find_encoder_by_name("libx265");
  }
  if (!codec_) {
    RTC_LOG(LS_ERROR) << "H.265 encoder not found in FFmpeg";
    return false;
  }

  codec_ctx_ = avcodec_alloc_context3(codec_);
  if (!codec_ctx_) {
    RTC_LOG(LS_ERROR) << "Failed to allocate H.265 codec context";
    return false;
  }

  // 基本编码参数
  codec_ctx_->width     = width;
  codec_ctx_->height    = height;
  codec_ctx_->pix_fmt   = AV_PIX_FMT_YUV420P;
  codec_ctx_->time_base = {1, fps};
  codec_ctx_->framerate = {fps, 1};

  // 码率控制
  codec_ctx_->bit_rate     = static_cast<int64_t>(bitrate_kbps) * 1000;
  codec_ctx_->rc_max_rate  = static_cast<int64_t>(bitrate_kbps) * 1200;  // 1.2x
  codec_ctx_->rc_buffer_size = static_cast<int>(codec_ctx_->bit_rate);

  // GOP 设置
  codec_ctx_->gop_size     = fps * 2;  // 2秒一个关键帧
  codec_ctx_->max_b_frames = 0;        // 实时通信禁用 B 帧
  codec_ctx_->has_b_frames = 0;

  // 多线程设置
  codec_ctx_->thread_count = 4;
  codec_ctx_->thread_type  = FF_THREAD_SLICE;

  // 低延迟模式
  codec_ctx_->flags  |= AV_CODEC_FLAG_LOW_DELAY;
  codec_ctx_->flags2 |= AV_CODEC_FLAG2_FAST;

  // x265 特定参数 — 针对实时通信优化
  if (strcmp(codec_->name, "libx265") == 0) {
    av_opt_set(codec_ctx_->priv_data, "preset", "ultrafast", 0);
    av_opt_set(codec_ctx_->priv_data, "tune", "zerolatency", 0);
    av_opt_set(codec_ctx_->priv_data, "profile", "main", 0);

    // 关键 x265 参数
    std::string x265_params =
        "keyint=" + std::to_string(fps * 2) +
        ":min-keyint=" + std::to_string(fps) +
        ":bframes=0"
        ":rc-lookahead=0"
        ":scenecut=0"
        ":b-adapt=0"
        ":repeat-headers=1"       // 每个关键帧都带 VPS/SPS/PPS
        ":aud=0"
        ":annexb=1"
        ":open-gop=0"
        ":info=0"
        ":log-level=error"
        ":vbv-maxrate=" + std::to_string(bitrate_kbps) +
        ":vbv-bufsize=" + std::to_string(bitrate_kbps);

    av_opt_set(codec_ctx_->priv_data, "x265-params",
               x265_params.c_str(), 0);
  }

  int ret = avcodec_open2(codec_ctx_, codec_, nullptr);
  if (ret < 0) {
    char err_buf[AV_ERROR_MAX_STRING_SIZE];
    av_strerror(ret, err_buf, sizeof(err_buf));
    RTC_LOG(LS_ERROR) << "Failed to open H.265 encoder: " << err_buf;
    avcodec_free_context(&codec_ctx_);
    return false;
  }

  // 分配帧和包
  av_frame_ = av_frame_alloc();
  av_frame_->format = AV_PIX_FMT_YUV420P;
  av_frame_->width  = width;
  av_frame_->height = height;
  av_frame_alloc(av_frame_);
  av_image_alloc(av_frame_->data, av_frame_->linesize,
                 width, height, AV_PIX_FMT_YUV420P, 32);

  av_packet_ = av_packet_alloc();

  RTC_LOG(LS_INFO) << "H.265 encoder initialized: " << codec_->name
                   << ", " << width << "x" << height;
  return true;
}

int32_t H265EncoderImpl::Encode(
    const VideoFrame& frame,
    const std::vector<VideoFrameType>* frame_types) {

  if (!is_initialized_ || !encoded_callback_) {
    return WEBRTC_VIDEO_CODEC_UNINITIALIZED;
  }

  bool force_keyframe = false;
  if (frame_types) {
    for (const auto& ft : *frame_types) {
      if (ft == VideoFrameType::kVideoFrameKey) {
        force_keyframe = true;
        break;
      }
    }
  }

  if (!EncodeFrame(frame, force_keyframe)) {
    return WEBRTC_VIDEO_CODEC_ERROR;
  }

  return WEBRTC_VIDEO_CODEC_OK;
}

bool H265EncoderImpl::EncodeFrame(const VideoFrame& input_frame,
                                    bool force_keyframe) {
  // 获取 I420 帧数据
  rtc::scoped_refptr<I420BufferInterface> frame_buffer =
      input_frame.video_frame_buffer()->ToI420();

  if (!frame_buffer) {
    RTC_LOG(LS_ERROR) << "Failed to get I420 buffer";
    return false;
  }

  // 拷贝 YUV 数据到 AVFrame
  const int y_stride  = frame_buffer->StrideY();
  const int u_stride  = frame_buffer->StrideU();
  const int v_stride  = frame_buffer->StrideV();
  const uint8_t* y_data = frame_buffer->DataY();
  const uint8_t* u_data = frame_buffer->DataU();
  const uint8_t* v_data = frame_buffer->DataV();

  // 如果分辨率或 stride 不同，需要逐行拷贝
  for (int i = 0; i < height_; ++i) {
    memcpy(av_frame_->data[0] + i * av_frame_->linesize[0],
           y_data + i * y_stride,
           width_);
  }
  for (int i = 0; i < (height_ + 1) / 2; ++i) {
    memcpy(av_frame_->data[1] + i * av_frame_->linesize[1],
           u_data + i * u_stride,
           (width_ + 1) / 2);
    memcpy(av_frame_->data[2] + i * av_frame_->linesize[2],
           v_data + i * v_stride,
           (width_ + 1) / 2);
  }

  av_frame_->pts = pts_++;

  if (force_keyframe) {
    av_frame_->pict_type = AV_PICTURE_TYPE_I;
    av_frame_->key_frame = 1;
  } else {
    av_frame_->pict_type = AV_PICTURE_TYPE_NONE;
    av_frame_->key_frame = 0;
  }

  // 发送帧到编码器
  int ret = avcodec_send_frame(codec_ctx_, av_frame_);
  if (ret < 0) {
    RTC_LOG(LS_ERROR) << "Error sending frame to H.265 encoder: " << ret;
    return false;
  }

  // 接收编码后的数据
  while (ret >= 0) {
    ret = avcodec_receive_packet(codec_ctx_, av_packet_);
    if (ret == AVERROR(EAGAIN) || ret == AVERROR_EOF) {
      break;
    }
    if (ret < 0) {
      RTC_LOG(LS_ERROR) << "Error receiving packet from H.265 encoder: " << ret;
      return false;
    }

    // 构造 EncodedImage
    EncodedImage encoded_image;
    encoded_image.SetEncodedData(
        EncodedImageBuffer::Create(av_packet_->data, av_packet_->size));
    encoded_image._encodedWidth  = width_;
    encoded_image._encodedHeight = height_;
    encoded_image.SetTimestamp(input_frame.timestamp());
    encoded_image.capture_time_ms_ = input_frame.render_time_ms();
    encoded_image.SetRtpTimestamp(input_frame.timestamp());
    encoded_image.rotation_ = input_frame.rotation();
    encoded_image.content_type_ =
        (mode_ == VideoCodecMode::kScreensharing)
            ? VideoContentType::SCREENSHARE
            : VideoContentType::UNSPECIFIED;

    // 判断是否关键帧
    bool is_keyframe = (av_packet_->flags & AV_PKT_FLAG_KEY) != 0;
    encoded_image._frameType = is_keyframe
                                   ? VideoFrameType::kVideoFrameKey
                                   : VideoFrameType::kVideoFrameDelta;

    // 回调
    CodecSpecificInfo codec_specific;
    codec_specific.codecType = kVideoCodecH265;

    encoded_callback_->OnEncodedImage(encoded_image, &codec_specific);

    av_packet_unref(av_packet_);
    frame_count_++;
  }

  return true;
}

void H265EncoderImpl::SetRates(const RateControlParameters& parameters) {
  if (!is_initialized_) return;

  uint32_t new_bitrate_kbps = parameters.bitrate.get_sum_kbps();
  new_bitrate_kbps = std::max(static_cast<uint32_t>(kMinBitrateKbps),
                              std::min(static_cast<uint32_t>(kMaxBitrateKbps),
                                       new_bitrate_kbps));

  if (codec_ctx_ && new_bitrate_kbps != target_bitrate_kbps_) {
    target_bitrate_kbps_ = new_bitrate_kbps;
    codec_ctx_->bit_rate = static_cast<int64_t>(new_bitrate_kbps) * 1000;
    RTC_LOG(LS_INFO) << "H.265 bitrate updated to " << new_bitrate_kbps << " kbps";
  }
}

int32_t H265EncoderImpl::RegisterEncodeCompleteCallback(
    EncodedImageCallback* callback) {
  encoded_callback_ = callback;
  return WEBRTC_VIDEO_CODEC_OK;
}

int32_t H265EncoderImpl::Release() {
  ReleaseFFmpegEncoder();
  is_initialized_ = false;
  return WEBRTC_VIDEO_CODEC_OK;
}

void H265EncoderImpl::ReleaseFFmpegEncoder() {
  if (av_packet_) {
    av_packet_free(&av_packet_);
    av_packet_ = nullptr;
  }
  if (av_frame_) {
    av_freep(&av_frame_->data[0]);
    av_frame_free(&av_frame_);
    av_frame_ = nullptr;
  }
  if (sws_ctx_) {
    sws_freeContext(sws_ctx_);
    sws_ctx_ = nullptr;
  }
  if (codec_ctx_) {
    avcodec_free_context(&codec_ctx_);
    codec_ctx_ = nullptr;
  }
}

VideoEncoder::EncoderInfo H265EncoderImpl::GetEncoderInfo() const {
  EncoderInfo info;
  info.supports_native_handle = false;
  info.implementation_name = "FFmpeg-H265";
  info.has_trusted_rate_controller = true;
  info.is_hardware_accelerated = false;
  info.scaling_settings = ScalingSettings(kMinBitrateKbps, kMaxBitrateKbps);
  info.supports_simulcast = false;
  return info;
}

}  // namespace webrtc
```
#### 2.3 H.265 解码器（基于 FFmpeg）
文件: modules/video_coding/codecs/h265/h265_decoder_impl.h
```
#ifndef MODULES_VIDEO_CODING_CODECS_H265_H265_DECODER_IMPL_H_
#define MODULES_VIDEO_CODING_CODECS_H265_H265_DECODER_IMPL_H_

#include <memory>
#include "api/video_codecs/video_decoder.h"

extern "C" {
#include <libavcodec/avcodec.h>
#include <libavutil/imgutils.h>
#include <libswscale/swscale.h>
}

namespace webrtc {

class H265DecoderImpl : public VideoDecoder {
 public:
  H265DecoderImpl();
  ~H265DecoderImpl() override;

  bool Configure(const Settings& settings) override;
  int32_t Decode(const EncodedImage& input_image,
                 bool missing_frames,
                 int64_t render_time_ms) override;
  int32_t RegisterDecodeCompleteCallback(
      DecodedImageCallback* callback) override;
  int32_t Release() override;
  const char* ImplementationName() const override;

 private:
  bool InitFFmpegDecoder();
  void ReleaseFFmpegDecoder();

  const AVCodec*       codec_       = nullptr;
  AVCodecContext*      codec_ctx_   = nullptr;
  AVFrame*             av_frame_    = nullptr;
  AVPacket*            av_packet_   = nullptr;
  SwsContext*          sws_ctx_     = nullptr;

  DecodedImageCallback* decoded_callback_ = nullptr;
  bool                  is_initialized_   = false;
  int32_t               width_            = 0;
  int32_t               height_           = 0;
};

}  // namespace webrtc

#endif  // MODULES_VIDEO_CODING_CODECS_H265_H265_DECODER_IMPL_H_
```
文件: modules/video_coding/codecs/h265/h265_decoder_impl.cc
```
#include "modules/video_coding/codecs/h265/h265_decoder_impl.h"

#include "api/video/i420_buffer.h"
#include "api/video/video_frame.h"
#include "api/video/video_frame_buffer.h"
#include "rtc_base/checks.h"
#include "rtc_base/logging.h"

namespace webrtc {

H265DecoderImpl::H265DecoderImpl() {
  RTC_LOG(LS_INFO) << "H265DecoderImpl created";
}

H265DecoderImpl::~H265DecoderImpl() {
  Release();
}

bool H265DecoderImpl::Configure(const Settings& settings) {
  if (is_initialized_) {
    Release();
  }

  if (!InitFFmpegDecoder()) {
    return false;
  }

  is_initialized_ = true;
  return true;
}

bool H265DecoderImpl::InitFFmpegDecoder() {
  codec_ = avcodec_find_decoder(AV_CODEC_ID_HEVC);
  if (!codec_) {
    RTC_LOG(LS_ERROR) << "H.265 decoder not found in FFmpeg";
    return false;
  }

  codec_ctx_ = avcodec_alloc_context3(codec_);
  if (!codec_ctx_) {
    RTC_LOG(LS_ERROR) << "Failed to allocate H.265 decoder context";
    return false;
  }

  // 解码器优化设置
  codec_ctx_->thread_count = 4;
  codec_ctx_->thread_type  = FF_THREAD_FRAME | FF_THREAD_SLICE;
  codec_ctx_->flags        |= AV_CODEC_FLAG_LOW_DELAY;
  codec_ctx_->flags2       |= AV_CODEC_FLAG2_FAST;

  int ret = avcodec_open2(codec_ctx_, codec_, nullptr);
  if (ret < 0) {
    char err_buf[AV_ERROR_MAX_STRING_SIZE];
    av_strerror(ret, err_buf, sizeof(err_buf));
    RTC_LOG(LS_ERROR) << "Failed to open H.265 decoder: " << err_buf;
    avcodec_free_context(&codec_ctx_);
    return false;
  }

  av_frame_  = av_frame_alloc();
  av_packet_ = av_packet_alloc();

  RTC_LOG(LS_INFO) << "H.265 decoder initialized successfully";
  return true;
}

int32_t H265DecoderImpl::Decode(const EncodedImage& input_image,
                                  bool missing_frames,
                                  int64_t render_time_ms) {
  if (!is_initialized_ || !decoded_callback_) {
    return WEBRTC_VIDEO_CODEC_UNINITIALIZED;
  }

  if (input_image.size() == 0) {
    return WEBRTC_VIDEO_CODEC_ERR_PARAMETER;
  }

  // 将编码数据送入解码器
  av_packet_->data = const_cast<uint8_t*>(input_image.data());
  av_packet_->size = static_cast<int>(input_image.size());

  int ret = avcodec_send_packet(codec_ctx_, av_packet_);
  if (ret < 0) {
    RTC_LOG(LS_WARNING) << "Error sending packet to H.265 decoder: " << ret;
    return WEBRTC_VIDEO_CODEC_ERROR;
  }

  while (ret >= 0) {
    ret = avcodec_receive_frame(codec_ctx_, av_frame_);
    if (ret == AVERROR(EAGAIN) || ret == AVERROR_EOF) {
      break;
    }
    if (ret < 0) {
      RTC_LOG(LS_ERROR) << "Error receiving frame from H.265 decoder";
      return WEBRTC_VIDEO_CODEC_ERROR;
    }

    int decoded_width  = av_frame_->width;
    int decoded_height = av_frame_->height;

    // 创建 I420 Buffer
    rtc::scoped_refptr<I420Buffer> i420_buffer =
        I420Buffer::Create(decoded_width, decoded_height);

    // 如果解码输出是 YUV420P，直接拷贝
    if (av_frame_->format == AV_PIX_FMT_YUV420P) {
      // 逐行拷贝 Y 平面
      for (int i = 0; i < decoded_height; ++i) {
        memcpy(i420_buffer->MutableDataY() + i * i420_buffer->StrideY(),
               av_frame_->data[0] + i * av_frame_->linesize[0],
               decoded_width);
      }
      // 逐行拷贝 U/V 平面
      int chroma_height = (decoded_height + 1) / 2;
      int chroma_width  = (decoded_width + 1) / 2;
      for (int i = 0; i < chroma_height; ++i) {
        memcpy(i420_buffer->MutableDataU() + i * i420_buffer->StrideU(),
               av_frame_->data[1] + i * av_frame_->linesize[1],
               chroma_width);
        memcpy(i420_buffer->MutableDataV() + i * i420_buffer->StrideV(),
               av_frame_->data[2] + i * av_frame_->linesize[2],
               chroma_width);
      }
    } else {
      // 需要颜色空间转换
      if (!sws_ctx_ || width_ != decoded_width || height_ != decoded_height) {
        if (sws_ctx_) sws_freeContext(sws_ctx_);
        sws_ctx_ = sws_getContext(
            decoded_width, decoded_height,
            static_cast<AVPixelFormat>(av_frame_->format),
            decoded_width, decoded_height, AV_PIX_FMT_YUV420P,
            SWS_BILINEAR, nullptr, nullptr, nullptr);
        width_  = decoded_width;
        height_ = decoded_height;
      }

      uint8_t* dst_data[3] = {
          i420_buffer->MutableDataY(),
          i420_buffer->MutableDataU(),
          i420_buffer->MutableDataV()};
      int dst_linesize[3] = {
          i420_buffer->StrideY(),
          i420_buffer->StrideU(),
          i420_buffer->StrideV()};

      sws_scale(sws_ctx_,
                av_frame_->data, av_frame_->linesize,
                0, decoded_height,
                dst_data, dst_linesize);
    }

    // 构造 VideoFrame 并回调
    VideoFrame decoded_frame = VideoFrame::Builder()
                                   .set_video_frame_buffer(i420_buffer)
                                   .set_timestamp_rtp(input_image.RtpTimestamp())
                                   .set_rotation(input_image.rotation_)
                                   .build();

    decoded_callback_->Decoded(decoded_frame);
  }

  return WEBRTC_VIDEO_CODEC_OK;
}

int32_t H265DecoderImpl::RegisterDecodeCompleteCallback(
    DecodedImageCallback* callback) {
  decoded_callback_ = callback;
  return WEBRTC_VIDEO_CODEC_OK;
}

int32_t H265DecoderImpl::Release() {
  ReleaseFFmpegDecoder();
  is_initialized_ = false;
  return WEBRTC_VIDEO_CODEC_OK;
}

void H265DecoderImpl::ReleaseFFmpegDecoder() {
  if (av_packet_) {
    av_packet_free(&av_packet_);
    av_packet_ = nullptr;
  }
  if (av_frame_) {
    av_frame_free(&av_frame_);
    av_frame_ = nullptr;
  }
  if (sws_ctx_) {
    sws_freeContext(sws_ctx_);
    sws_ctx_ = nullptr;
  }
  if (codec_ctx_) {
    avcodec_free_context(&codec_ctx_);
    codec_ctx_ = nullptr;
  }
}

const char* H265DecoderImpl::ImplementationName() const {
  return "FFmpeg-H265";
}

}  // namespace webrtc
```
#### 2.4 RTP 打包/解包器（RFC 7798 — H.265 RTP Packetization）
文件: modules/rtp_rtcp/source/rtp_format_h265.h
```
#ifndef MODULES_RTP_RTCP_SOURCE_RTP_FORMAT_H265_H_
#define MODULES_RTP_RTCP_SOURCE_RTP_FORMAT_H265_H_

#include <memory>
#include <queue>
#include <vector>

#include "modules/rtp_rtcp/source/rtp_format.h"
#include "modules/rtp_rtcp/source/rtp_packet_to_send.h"
#include "modules/video_coding/codecs/h265/include/h265_globals.h"

namespace webrtc {

// RFC 7798 - H.265 RTP Payload Format
// 支持三种打包模式:
// 1. 单 NAL 单元包 (Single NAL Unit Packet)
// 2. 聚合包 (Aggregation Packet, AP)
// 3. 分片单元包 (Fragmentation Unit, FU)

class RtpPacketizerH265 : public RtpPacketizer {
 public:
  // packetization_mode: 0=single, 1=non-interleaved (常用)
  RtpPacketizerH265(rtc::ArrayView<const uint8_t> payload,
                     PayloadSizeLimits limits,
                     H265PacketizationMode packetization_mode);
  ~RtpPacketizerH265() override;

  size_t NumPackets() const override;
  bool NextPacket(RtpPacketToSend* rtp_packet) override;

 private:
  struct NalUnit {
    size_t offset;
    size_t size;
    uint8_t nal_type;
    uint8_t nuh_layer_id;
    uint8_t nuh_temporal_id_plus1;
  };

  struct PacketUnit {
    size_t  source_offset;
    size_t  source_length;
    bool    first_fragment;
    bool    last_fragment;
    bool    aggregated;
    uint8_t nal_header[2];  // H.265 NAL 头是2字节
  };

  // 解析 Annex-B 格式，拆分出各 NAL 单元
  bool ParseNalUnits(rtc::ArrayView<const uint8_t> payload);

  // 根据 NAL 大小决定打包策略
  bool GeneratePackets();
  bool PacketizeFu(size_t nal_index);
  bool PacketizeSingleNalu(size_t nal_index);
  bool PacketizeAp(size_t nal_index);

  size_t max_payload_len_;
  H265PacketizationMode packetization_mode_;

  std::vector<uint8_t>  payload_data_;
  std::vector<NalUnit>  nal_units_;
  std::queue<PacketUnit> packets_;
  size_t num_packets_left_ = 0;
};

// H.265 RTP 解包器
class RtpDepacketizerH265 : public RtpDepacketizer {
 public:
  RtpDepacketizerH265();
  ~RtpDepacketizerH265() override;

  bool Parse(ParsedPayload* parsed_payload,
             const uint8_t* payload_data,
             size_t payload_data_length) override;

 private:
  bool ParseSingleNalu(ParsedPayload* parsed_payload,
                        const uint8_t* payload_data,
                        size_t payload_length);
  bool ParseFuNalu(ParsedPayload* parsed_payload,
                    const uint8_t* payload_data,
                    size_t payload_length);
  bool ParseApNalu(ParsedPayload* parsed_payload,
                    const uint8_t* payload_data,
                    size_t payload_length);
};

}  // namespace webrtc

#endif  // MODULES_RTP_RTCP_SOURCE_RTP_FORMAT_H265_H_
```
文件: modules/rtp_rtcp/source/rtp_format_h265.cc
```
#include "modules/rtp_rtcp/source/rtp_format_h265.h"

#include <cstring>
#include "rtc_base/checks.h"
#include "rtc_base/logging.h"

namespace webrtc {

namespace {

// H.265 NAL 头是2字节
// Byte 0: F(1) | Type(6) | LayerId_high(1)
// Byte 1: LayerId_low(5) | TID(3)
constexpr size_t kH265NalHeaderSize = 2;

// FU header (RFC 7798 Section 4.4.3)
// PayloadHdr (2 bytes, type=49) + FU header (1 byte)
constexpr size_t kH265FuHeaderSize = 3;  // 2 (PayloadHdr) + 1 (FU header)

// NAL unit type for FU
constexpr uint8_t kH265NalTypeFu = 49;

// NAL unit type for AP (Aggregation Packet)
constexpr uint8_t kH265NalTypeAp = 48;

// 从 2 字节 NAL 头中提取 NAL type
inline uint8_t GetH265NalType(const uint8_t* data) {
  return (data[0] >> 1) & 0x3F;
}

inline uint8_t GetH265NuhLayerId(const uint8_t* data) {
  return ((data[0] & 0x01) << 5) | ((data[1] >> 3) & 0x1F);
}

inline uint8_t GetH265NuhTemporalIdPlus1(const uint8_t* data) {
  return data[1] & 0x07;
}

// 查找起始码 (0x000001 或 0x00000001)
const uint8_t* FindStartCode(const uint8_t* data, size_t length) {
  for (size_t i = 0; i + 2 < length; ++i) {
    if (data[i] == 0x00 && data[i + 1] == 0x00) {
      if (data[i + 2] == 0x01) {
        return data + i;
      }
      if (i + 3 < length && data[i + 2] == 0x00 && data[i + 3] == 0x01) {
        return data + i;
      }
    }
  }
  return nullptr;
}

}  // namespace

// ==================== Packetizer ====================

RtpPacketizerH265::RtpPacketizerH265(
    rtc::ArrayView<const uint8_t> payload,
    PayloadSizeLimits limits,
    H265PacketizationMode packetization_mode)
    : max_payload_len_(limits.max_payload_len),
      packetization_mode_(packetization_mode) {
  payload_data_.assign(payload.begin(), payload.end());

  if (!ParseNalUnits(payload)) {
    RTC_LOG(LS_ERROR) << "Failed to parse H.265 NAL units";
    return;
  }

  GeneratePackets();
  num_packets_left_ = packets_.size();
}

RtpPacketizerH265::~RtpPacketizerH265() = default;

bool RtpPacketizerH265::ParseNalUnits(
    rtc::ArrayView<const uint8_t> payload) {
  const uint8_t* data = payload.data();
  size_t length = payload.size();

  // 查找所有 NAL 单元
  std::vector<size_t> nal_starts;
  std::vector<size_t> nal_ends;

  size_t offset = 0;
  while (offset < length) {
    // 跳过起始码
    size_t start_code_len = 0;
    if (offset + 3 <= length &&
        data[offset] == 0 && data[offset + 1] == 0 && data[offset + 2] == 1) {
      start_code_len = 3;
    } else if (offset + 4 <= length &&
               data[offset] == 0 && data[offset + 1] == 0 &&
               data[offset + 2] == 0 && data[offset + 3] == 1) {
      start_code_len = 4;
    }

    if (start_code_len > 0) {
      if (!nal_starts.empty()) {
        nal_ends.push_back(offset);
      }
      nal_starts.push_back(offset + start_code_len);
      offset += start_code_len;
    } else {
      offset++;
    }
  }

  if (!nal_starts.empty()) {
    nal_ends.push_back(length);
  }

  // 如果没找到起始码，整个 payload 当作一个 NAL
  if (nal_starts.empty()) {
    NalUnit nalu;
    nalu.offset = 0;
    nalu.size   = length;
    if (length >= kH265NalHeaderSize) {
      nalu.nal_type              = GetH265NalType(data);
      nalu.nuh_layer_id          = GetH265NuhLayerId(data);
      nalu.nuh_temporal_id_plus1 = GetH265NuhTemporalIdPlus1(data);
    }
    nal_units_.push_back(nalu);
    return true;
  }

  for (size_t i = 0; i < nal_starts.size(); ++i) {
    NalUnit nalu;
    nalu.offset = nal_starts[i];
    nalu.size   = nal_ends[i] - nal_starts[i];

    if (nalu.size >= kH265NalHeaderSize) {
      const uint8_t* nal_data = data + nalu.offset;
      nalu.nal_type              = GetH265NalType(nal_data);
      nalu.nuh_layer_id          = GetH265NuhLayerId(nal_data);
      nalu.nuh_temporal_id_plus1 = GetH265NuhTemporalIdPlus1(nal_data);
    }

    nal_units_.push_back(nalu);
  }

  return !nal_units_.empty();
}

bool RtpPacketizerH265::GeneratePackets() {
  for (size_t i = 0; i < nal_units_.size(); ++i) {
    const auto& nalu = nal_units_[i];

    if (nalu.size <= max_payload_len_) {
      // 单个 NAL 适合一个 RTP 包
      PacketizeSingleNalu(i);
    } else {
      // NAL 太大，需要 FU 分片
      PacketizeFu(i);
    }
  }
  return true;
}

bool RtpPacketizerH265::PacketizeSingleNalu(size_t nal_index) {
  const auto& nalu = nal_units_[nal_index];
  PacketUnit unit;
  unit.source_offset  = nalu.offset;
  unit.source_length  = nalu.size;
  unit.first_fragment = true;
  unit.last_fragment  = true;
  unit.aggregated     = false;
  memcpy(unit.nal_header, payload_data_.data() + nalu.offset,
         kH265NalHeaderSize);
  packets_.push(unit);
  return true;
}

bool RtpPacketizerH265::PacketizeFu(size_t nal_index) {
  const auto& nalu = nal_units_[nal_index];
  const uint8_t* nal_data = payload_data_.data() + nalu.offset;

  // 保存原始 NAL 头
  uint8_t original_nal_header[2];
  memcpy(original_nal_header, nal_data, kH265NalHeaderSize);

  // FU 分片: 跳过原始 NAL 头 (2字节)
  size_t nal_payload_offset = nalu.offset + kH265NalHeaderSize;
  size_t nal_payload_size   = nalu.size - kH265NalHeaderSize;

  // 每个 FU 包 = PayloadHdr(2) + FU header(1) + FU payload
  size_t max_fu_payload = max_payload_len_ - kH265FuHeaderSize;
  size_t num_fragments  = (nal_payload_size + max_fu_payload - 1) / max_fu_payload;

  size_t offset = 0;
  for (size_t i = 0; i < num_fragments; ++i) {
    bool first = (i == 0);
    bool last  = (i == num_fragments - 1);
    size_t frag_size = std::min(max_fu_payload, nal_payload_size - offset);

    PacketUnit unit;
    unit.source_offset  = nal_payload_offset + offset;
    unit.source_length  = frag_size;
    unit.first_fragment = first;
    unit.last_fragment  = last;
    unit.aggregated     = false;
    memcpy(unit.nal_header, original_nal_header, kH265NalHeaderSize);

    packets_.push(unit);
    offset += frag_size;
  }

  return true;
}

size_t RtpPacketizerH265::NumPackets() const {
  return num_packets_left_;
}

bool RtpPacketizerH265::NextPacket(RtpPacketToSend* rtp_packet) {
  if (packets_.empty()) return false;

  PacketUnit unit = packets_.front();
  packets_.pop();
  --num_packets_left_;

  if (unit.first_fragment && unit.last_fragment && !unit.aggregated) {
    // 单 NAL 单元包：直接拷贝
    uint8_t* buffer = rtp_packet->AllocatePayload(unit.source_length);
    memcpy(buffer, payload_data_.data() + unit.source_offset,
           unit.source_length);
  } else {
    // FU 分片包
    size_t payload_size = kH265FuHeaderSize + unit.source_length;
    uint8_t* buffer = rtp_packet->AllocatePayload(payload_size);

    // PayloadHdr: 2 bytes, Type = 49 (FU), 保留 LayerId 和 TID
    buffer[0] = (unit.nal_header[0] & 0x81) | (kH265NalTypeFu << 1);
    buffer[1] = unit.nal_header[1];

    // FU header: S(1) | E(1) | FuType(6)
    uint8_t original_nal_type = (unit.nal_header[0] >> 1) & 0x3F;
    uint8_t fu_header = original_nal_type;
    if (unit.first_fragment) fu_header |= 0x80;  // S bit
    if (unit.last_fragment)  fu_header |= 0x40;  // E bit
    buffer[2] = fu_header;

    // FU payload
    memcpy(buffer + kH265FuHeaderSize,
           payload_data_.data() + unit.source_offset,
           unit.source_length);
  }

  rtp_packet->SetMarker(unit.last_fragment);
  return true;
}

// ==================== Depacketizer ====================

RtpDepacketizerH265::RtpDepacketizerH265() = default;
RtpDepacketizerH265::~RtpDepacketizerH265() = default;

bool RtpDepacketizerH265::Parse(ParsedPayload* parsed_payload,
                                  const uint8_t* payload_data,
                                  size_t payload_length) {
  if (!payload_data || payload_length < kH265NalHeaderSize) {
    RTC_LOG(LS_ERROR) << "H.265 RTP payload too short";
    return false;
  }

  uint8_t nal_type = GetH265NalType(payload_data);

  parsed_payload->video_header().codec = kVideoCodecH265;
  parsed_payload->video_header().is_first_packet_in_frame = false;

  if (nal_type == kH265NalTypeFu) {
    return ParseFuNalu(parsed_payload, payload_data, payload_length);
  } else if (nal_type == kH265NalTypeAp) {
    return ParseApNalu(parsed_payload, payload_data, payload_length);
  } else {
    return ParseSingleNalu(parsed_payload, payload_data, payload_length);
  }
}

bool RtpDepacketizerH265::ParseSingleNalu(ParsedPayload* parsed_payload,
                                             const uint8_t* payload_data,
                                             size_t payload_length) {
  uint8_t nal_type = GetH265NalType(payload_data);

  parsed_payload->video_header().is_first_packet_in_frame = true;

  if (IsH265KeyframeNalUnitType(nal_type) ||
      nal_type == kH265NalVps ||
      nal_type == kH265NalSps ||
      nal_type == kH265NalPps) {
    parsed_payload->video_header().frame_type = VideoFrameType::kVideoFrameKey;
  } else {
    parsed_payload->video_header().frame_type = VideoFrameType::kVideoFrameDelta;
  }

  parsed_payload->payload     = payload_data;
  parsed_payload->payload_length = payload_length;
  return true;
}

bool RtpDepacketizerH265::ParseFuNalu(ParsedPayload* parsed_payload,
                                        const uint8_t* payload_data,
                                        size_t payload_length) {
  if (payload_length < kH265FuHeaderSize) {
    RTC_LOG(LS_ERROR) << "FU packet too short";
    return false;
  }

  uint8_t fu_header = payload_data[2];
  bool    start_bit = (fu_header & 0x80) != 0;
  bool    end_bit   = (fu_header & 0x40) != 0;
  uint8_t fu_type   = fu_header & 0x3F;

  parsed_payload->video_header().is_first_packet_in_frame = start_bit;

  if (IsH265KeyframeNalUnitType(fu_type)) {
    parsed_payload->video_header().frame_type = VideoFrameType::kVideoFrameKey;
  } else {
    parsed_payload->video_header().frame_type = VideoFrameType::kVideoFrameDelta;
  }

  parsed_payload->payload        = payload_data;
  parsed_payload->payload_length = payload_length;
  return true;
}

bool RtpDepacketizerH265::ParseApNalu(ParsedPayload* parsed_payload,
                                        const uint8_t* payload_data,
                                        size_t payload_length) {
  // AP 包: PayloadHdr(2) + { NALU_Size(2) + NALU_Data } * N
  parsed_payload->video_header().is_first_packet_in_frame = true;
  parsed_payload->video_header().frame_type = VideoFrameType::kVideoFrameDelta;

  // 扫描 AP 中的各 NAL，如果有关键帧类型则标记
  size_t offset = kH265NalHeaderSize;
  while (offset + 2 < payload_length) {
    uint16_t nalu_size = (payload_data[offset] << 8) | payload_data[offset + 1];
    offset += 2;
    if (offset + nalu_size > payload_length) break;

    if (nalu_size >= kH265NalHeaderSize) {
      uint8_t type = GetH265NalType(payload_data + offset);
      if (IsH265KeyframeNalUnitType(type)) {
        parsed_payload->video_header().frame_type =
            VideoFrameType::kVideoFrameKey;
      }
    }
    offset += nalu_size;
  }

  parsed_payload->payload        = payload_data;
  parsed_payload->payload_length = payload_length;
  return true;
}

}  // namespace webrtc
```
#### 2.5 注册 H.265 编解码器工厂
文件: api/video_codecs/builtin_video_encoder_factory.cc（修改）
```
// 在已有的编码器工厂中添加 H.265 支持

#include "modules/video_coding/codecs/h265/h265_encoder_impl.h"

namespace webrtc {

// 在 SupportedFormats() 中添加:
std::vector<SdpVideoFormat> InternalEncoderFactory::GetSupportedFormats()
    const {
  std::vector<SdpVideoFormat> formats;

  // 已有的编解码器...
  formats.push_back(SdpVideoFormat("VP8"));
  formats.push_back(SdpVideoFormat("VP9"));

  // H.264
  for (const SdpVideoFormat& format : SupportedH264Codecs()) {
    formats.push_back(format);
  }

  // ===== 新增 H.265 =====
  SdpVideoFormat h265_format("H265");
  h265_format.parameters["profile-id"] = "1";    // Main profile
  h265_format.parameters["tier-flag"]  = "0";    // Main tier
  h265_format.parameters["level-id"]   = "93";   // Level 3.1
  formats.push_back(h265_format);
  // =======================

  return formats;
}

// 在 CreateVideoEncoder() 中添加:
std::unique_ptr<VideoEncoder> InternalEncoderFactory::CreateVideoEncoder(
    const SdpVideoFormat& format) {

  if (absl::EqualsIgnoreCase(format.name, "H265") ||
      absl::EqualsIgnoreCase(format.name, "HEVC")) {
    return std::make_unique<H265EncoderImpl>(
        cricket::VideoCodec(format));
  }

  // 已有的其他编解码器创建逻辑...
  if (absl::EqualsIgnoreCase(format.name, "VP8")) {
    return VP8Encoder::Create();
  }
  // ...

  return nullptr;
}

}  // namespace webrtc
```
文件: api/video_codecs/builtin_video_decoder_factory.cc（修改）
```
#include "modules/video_coding/codecs/h265/h265_decoder_impl.h"

namespace webrtc {

std::vector<SdpVideoFormat> InternalDecoderFactory::GetSupportedFormats()
    const {
  std::vector<SdpVideoFormat> formats;

  formats.push_back(SdpVideoFormat("VP8"));
  formats.push_back(SdpVideoFormat("VP9"));

  // H.264 formats...
  for (const SdpVideoFormat& format : SupportedH264DecoderCodecs()) {
    formats.push_back(format);
  }

  // ===== 新增 H.265 =====
  SdpVideoFormat h265_format("H265");
  h265_format.parameters["profile-id"] = "1";
  h265_format.parameters["tier-flag"]  = "0";
  h265_format.parameters["level-id"]   = "93";
  formats.push_back(h265_format);
  // =======================

  return formats;
}

std::unique_ptr<VideoDecoder> InternalDecoderFactory::CreateVideoDecoder(
    const SdpVideoFormat& format) {

  if (absl::EqualsIgnoreCase(format.name, "H265") ||
      absl::EqualsIgnoreCase(format.name, "HEVC")) {
    return std::make_unique<H265DecoderImpl>();
  }

  // 其他解码器...
  return nullptr;
}

}  // namespace webrtc
```
### 2.6 SDP 协商支持
文件: media/engine/webrtc_video_engine.cc（修改关键部分）
```
// 在 SDP 协商中添加 H.265 payload type

namespace cricket {

// 在 GetDefaultVideoCodecs() 或类似函数中添加 H.265
void AddH265Codec(std::vector<VideoCodec>* codecs) {
  // H.265 使用动态 payload type (96-127)
  VideoCodec h265_codec(107, "H265");  // PT=107

  // RFC 7798 规定的 SDP 参数
  h265_codec.SetParam("profile-space", "0");
  h265_codec.SetParam("profile-id", "1");       // Main profile
  h265_codec.SetParam("tier-flag", "0");         // Main tier
  h265_codec.SetParam("level-id", "93");         // Level 3.1
  h265_codec.SetParam("interop-constraints", "B00000000000");
  h265_codec.SetParam("profile-compatibility-indicator", "40000000");

  // 时钟频率 90000 Hz
  h265_codec.clockrate = 90000;

  codecs->push_back(h265_codec);
}

}  // namespace cricket
```
### 2.7 在 VideoCodecType 枚举中添加 H.265
文件: api/video_codecs/video_codec.h（修改）
```
// 在枚举中添加 (如果还没有):
enum VideoCodecType {
  kVideoCodecVP8,
  kVideoCodecVP9,
  kVideoCodecH264,
  kVideoCodecH265,   // ✨ 新增
  kVideoCodecAV1,
  kVideoCodecGeneric,
  kVideoCodecMultiplex,
};
```
## 三、GN 构建文件
### 3.1 H.265 编解码器模块 BUILD.gn
文件: modules/video_coding/codecs/h265/BUILD.gn
```
import("//build/config/linux/pkg_config.gni")

# FFmpeg 依赖配置
pkg_config("ffmpeg_config") {
  packages = [
    "libavcodec",
    "libavutil",
    "libswscale",
  ]
}

rtc_library("h265_globals") {
  sources = [
    "include/h265_globals.h",
  ]
  deps = [
    "//api/video_codecs:video_codecs_api",
  ]
}

rtc_library("h265_encoder") {
  sources = [
    "h265_encoder_impl.cc",
    "h265_encoder_impl.h",
  ]
  deps = [
    ":h265_globals",
    "//api:scoped_refptr",
    "//api/video:encoded_image",
    "//api/video:video_frame",
    "//api/video:video_frame_i420",
    "//api/video_codecs:video_codecs_api",
    "//common_video",
    "//media:rtc_media_base",
    "//modules/video_coding:video_codec_interface",
    "//rtc_base:checks",
    "//rtc_base:logging",
  ]
  public_configs = [ ":ffmpeg_config" ]

  # 链接 FFmpeg 库
  libs = [
    "avcodec",
    "avutil",
    "swscale",
    "x265",
  ]
}

rtc_library("h265_decoder") {
  sources = [
    "h265_decoder_impl.cc",
    "h265_decoder_impl.h",
  ]
  deps = [
    ":h265_globals",
    "//api:scoped_refptr",
    "//api/video:encoded_image",
    "//api/video:video_frame",
    "//api/video:video_frame_i420",
    "//api/video_codecs:video_codecs_api",
    "//common_video",
    "//rtc_base:checks",
    "//rtc_base:logging",
  ]
  public_configs = [ ":ffmpeg_config" ]

  libs = [
    "avcodec",
    "avutil",
    "swscale",
  ]
}

rtc_library("h265_rtp") {
  sources = [
    "../../rtp_rtcp/source/rtp_format_h265.cc",
    "../../rtp_rtcp/source/rtp_format_h265.h",
  ]
  deps = [
    ":h265_globals",
    "//modules/rtp_rtcp/source:rtp_format",
    "//rtc_base:checks",
    "//rtc_base:logging",
  ]
}
```
### 四、编译步骤
#### 4.1 完整编译流程
```
#!/bin/bash
# build_webrtc_h265.sh

set -e

echo "=== Step 1: 设置环境 ==="
export PATH=$PWD/depot_tools:$PATH
cd webrtc-checkout/src

echo "=== Step 2: 生成构建文件 ==="

# Linux x64 Debug 构建
gn gen out/Debug \
  --args='
    is_debug=true
    is_component_build=false
    rtc_include_tests=false
    rtc_use_h264=true
    rtc_use_h265=true
    use_rtti=true
    use_custom_libcxx=false
    treat_warnings_as_errors=false
    rtc_enable_protobuf=false
    ffmpeg_branding="Chrome"
    proprietary_codecs=true

    # FFmpeg 路径 (如果自己编译的)
    # ffmpeg_path="/usr/local"
  '

# Linux x64 Release 构建
gn gen out/Release \
  --args='
    is_debug=false
    is_component_build=false
    rtc_include_tests=false
    rtc_use_h264=true
    rtc_use_h265=true
    use_rtti=true
    use_custom_libcxx=false
    treat_warnings_as_errors=false
    rtc_enable_protobuf=false
    ffmpeg_branding="Chrome"
    proprietary_codecs=true
    is_official_build=true
    symbol_level=0
  '

echo "=== Step 3: 编译 ==="
# 编译整个 WebRTC
ninja -C out/Release

# 或只编译特定目标
# ninja -C out/Release :webrtc
# ninja -C out/Release modules/video_coding/codecs/h265:h265_encoder
# ninja -C out/Release modules/video_coding/codecs/h265:h265_decoder

echo "=== Step 4: 验证 ==="
echo "编译产物位于: out/Release/obj/libwebrtc.a"
ls -la out/Release/obj/libwebrtc.a

echo "=== 编译完成! ==="
```
#### 4.2 添加 GN 编译开关
文件: webrtc.gni（修改）
```
# 在 webrtc.gni 中添加 H.265 编译开关
declare_args() {
  # 启用 H.265 编解码器支持
  rtc_use_h265 = true
}
```
#### 4.3 主 BUILD.gn 集成
在 modules/video_coding/BUILD.gn 中添加条件编译:
```
if (rtc_use_h265) {
  deps += [
    "codecs/h265:h265_encoder",
    "codecs/h265:h265_decoder",
    "codecs/h265:h265_globals",
  ]
  defines += [ "RTC_USE_H265" ]
}
```
### 五、跨平台 / 硬件加速扩展
#### 5.1 硬件加速编码器选择（编码器初始化时自动检测）
```
bool H265EncoderImpl::InitFFmpegEncoder(int width, int height,
                                          int fps, int bitrate_kbps) {
  // 优先尝试硬件编码器
  struct HwEncoder {
    const char* name;
    const char* description;
  };

  static const HwEncoder hw_encoders[] = {
#if defined(WEBRTC_LINUX)
    {"hevc_vaapi",   "VA-API (Intel/AMD on Linux)"},
    {"hevc_nvenc",   "NVIDIA NVENC"},
    {"hevc_v4l2m2m", "V4L2 M2M (Raspberry Pi等)"},
#elif defined(WEBRTC_WIN)
    {"hevc_nvenc",   "NVIDIA NVENC"},
    {"hevc_amf",     "AMD AMF"},
    {"hevc_qsv",     "Intel Quick Sync"},
    {"hevc_mf",      "Windows Media Foundation"},
#elif defined(WEBRTC_MAC)
    {"hevc_videotoolbox", "Apple VideoToolbox"},
#elif defined(WEBRTC_ANDROID)
    {"hevc_mediacodec", "Android MediaCodec"},
#endif
  };

  // 按优先级尝试硬件编码器
  for (const auto& hw : hw_encoders) {
    codec_ = avcodec_find_encoder_by_name(hw.name);
    if (codec_) {
      RTC_LOG(LS_INFO) << "Found HW H.265 encoder: " << hw.description;
      break;
    }
  }

  // 回退到软件编码器
  if (!codec_) {
    codec_ = avcodec_find_encoder_by_name("libx265");
    if (!codec_) {
      codec_ = avcodec_find_encoder(AV_CODEC_ID_HEVC);
    }
    if (codec_) {
      RTC_LOG(LS_INFO) << "Using software H.265 encoder: " << codec_->name;
    }
  }

  if (!codec_) {
    RTC_LOG(LS_ERROR) << "No H.265 encoder available!";
    return false;
  }

  // ... 后续配置代码同上
  return true;
}
```
### 六、使用示例
#### 6.1 C++ 调用示例
```
#include "api/peer_connection_interface.h"
#include "api/create_peerconnection_factory.h"
#include "api/video_codecs/builtin_video_encoder_factory.h"
#include "api/video_codecs/builtin_video_decoder_factory.h"

// 创建支持 H.265 的 PeerConnectionFactory
rtc::scoped_refptr<webrtc::PeerConnectionFactoryInterface> CreateFactory() {
  auto encoder_factory = webrtc::CreateBuiltinVideoEncoderFactory();
  auto decoder_factory = webrtc::CreateBuiltinVideoDecoderFactory();

  // 验证 H.265 支持
  auto formats = encoder_factory->GetSupportedFormats();
  for (const auto& f : formats) {
    if (f.name == "H265") {
      RTC_LOG(LS_INFO) << "H.265 encoder is available!";
    }
  }

  return webrtc::CreatePeerConnectionFactory(
      nullptr /* network_thread */,
      nullptr /* worker_thread */,
      nullptr /* signaling_thread */,
      nullptr /* default_adm */,
      webrtc::CreateBuiltinAudioEncoderFactory(),
      webrtc::CreateBuiltinAudioDecoderFactory(),
      std::move(encoder_factory),
      std::move(decoder_factory),
      nullptr /* audio_mixer */,
      nullptr /* audio_processing */);
}

// 在 SDP 中优先使用 H.265
void PreferH265InSdp(std::string& sdp) {
  // 在 m=video 行中将 H.265 的 payload type 排在最前面
  // 例如: m=video 9 UDP/TLS/RTP/SAVPF 107 96 97 98
  // 107 是 H.265 的 payload type
  // 具体实现需要解析和修改 SDP 字符串
}
```
#### 6.2 JavaScript 端兼容 (信令层)
```
// 在 SDP offer/answer 中处理 H.265
async function createOfferWithH265(pc) {
  const offer = await pc.createOffer({
    offerToReceiveVideo: true,
    offerToReceiveAudio: true
  });

  // 修改 SDP 使 H.265 优先
  let sdp = offer.sdp;

  // 确认 SDP 中包含 H.265
  if (sdp.includes('H265') || sdp.includes('H265/90000')) {
    console.log('H.265 is supported in this WebRTC build');

    // 将 H.265 payload type 放到 m=video 行最前面
    sdp = preferCodec(sdp, 'H265');
  }

  await pc.setLocalDescription({
    type: 'offer',
    sdp: sdp
  });

  return offer;
}

function preferCodec(sdp, codec) {
  const lines = sdp.split('\r\n');
  let mLineIndex = -1;
  let codecPayloadType = null;

  // 找到 codec 的 payload type
  for (let i = 0; i < lines.length; i++) {
    if (lines[i].startsWith('m=video')) {
      mLineIndex = i;
    }
    const rtpmap = lines[i].match(
      /a=rtpmap:(\d+)\s+(\w+)\/\d+/
    );
    if (rtpmap && rtpmap[2].toUpperCase() === codec.toUpperCase()) {
      codecPayloadType = rtpmap[1];
    }
  }

  if (mLineIndex === -1 || !codecPayloadType) return sdp;

  // 在 m= 行中把目标 codec 的 PT 移到最前
  const parts = lines[mLineIndex].split(' ');
  const header = parts.slice(0, 3);
  let payloadTypes = parts.slice(3);
  payloadTypes = payloadTypes.filter(pt => pt !== codecPayloadType);
  payloadTypes.unshift(codecPayloadType);
  lines[mLineIndex] = [...header, ...payloadTypes].join(' ');

  return lines.join('\r\n');
}
```
### 七、常见问题排查
#### 7.1 编译错误处理
```
# 问题1: 找不到 FFmpeg 头文件
# 解决: 确保 pkg-config 可以找到 FFmpeg
export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig:$PKG_CONFIG_PATH
pkg-config --cflags --libs libavcodec libavutil libswscale

# 问题2: 链接时找不到 x265
# 解决: 确认 x265 已安装
sudo apt install libx265-dev
# 或检查自编译的 FFmpeg 是否包含 x265
ffmpeg -encoders 2>/dev/null | grep hevc

# 问题3: GN 报错 rtc_use_h265 未定义
# 解决: 确保在 webrtc.gni 中添加了声明
# 或在 gn gen 的 args 中移除该参数，手动修改 BUILD.gn

# 问题4: 运行时找不到 .so
export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH
```
#### 7.2 运行时验证
```
// 验证 H.265 编解码是否可用
void VerifyH265Support() {
  // 检查 FFmpeg 编码器
  const AVCodec* encoder = avcodec_find_encoder(AV_CODEC_ID_HEVC);
  printf("H.265 encoder: %s\n", encoder ? encoder->name : "NOT FOUND");

  // 检查 FFmpeg 解码器
  const AVCodec* decoder = avcodec_find_decoder(AV_CODEC_ID_HEVC);
  printf("H.265 decoder: %s\n", decoder ? decoder->name : "NOT FOUND");

  // 列出所有可用的 HEVC 编码器
  void* iter = nullptr;
  const AVCodec* codec;
  while ((codec = av_codec_iterate(&iter))) {
    if (codec->id == AV_CODEC_ID_HEVC && av_codec_is_encoder(codec)) {
      printf("  Available HEVC encoder: %s (%s)\n",
             codec->name, codec->long_name);
    }
  }
}
```
### 八、总结

模块 | 文件 | 说明
-- | -- | --
全局定义 | h265_globals.h | NAL类型、Profile/Level 枚举
编码器 | h265_encoder_impl.h/cc | 基于 FFmpeg/libx265 的编码实现
解码器 | h265_decoder_impl.h/cc | 基于 FFmpeg 的解码实现
RTP 打包 | rtp_format_h265.h/cc | RFC 7798 FU/AP/Single NAL 封装
工厂注册 | builtin_video_*_factory.cc | 在编解码器工厂中注册 H.265
SDP 协商 | webrtc_video_engine.cc | SDP 参数和 Payload Type 注册
构建系统 | BUILD.gn | GN 构建文件和编译开关

<br class="Apple-interchange-newline">

关键注意事项：
专利问题：H.265/HEVC 涉及专利费用，商用需要获取授权
浏览器兼容性：原生浏览器 WebRTC 不支持 H.265，此方案适用于 Native 客户端或自定义 Electron/CEF 应用
性能：建议优先使用硬件加速编码器（NVENC/VAAPI/VideoToolbox），软件编码 ultrafast 预设在中低分辨率下可满足实时需求
B 帧：实时通信场景必须禁用 B 帧（bframes=0），否则会引入额外延迟