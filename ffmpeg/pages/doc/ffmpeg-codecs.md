> Pinned source for FFmpeg master: [doc/ffmpeg-codecs.texi](https://github.com/FFmpeg/FFmpeg/blob/ad382e70c0f523c2e2dbfd316dfcbb5cff4fd55a/doc/ffmpeg-codecs.texi)

# Description

This document describes the codecs (decoders and encoders) provided by
the libavcodec library.

<a id="codec-options"></a>

# Codec Options

libavcodec provides some generic global options, which can be set on
all the encoders and decoders. In addition, each codec may support
so-called private options, which are specific for a given codec.

Sometimes, a global option may only affect a specific kind of codec,
and may be nonsensical or ignored by another, so you need to be aware
of the meaning of the specified options. Also some options are
meant only for decoding or encoding.

Options may be set by specifying -*option* *value* in the
FFmpeg tools, or by setting the value explicitly in the
`AVCodecContext` options or using the `libavutil/opt.h` API
for programmatic use.

The list of supported options follow:

- b *integer* (*encoding,audio,video*)
  Set bitrate in bits/s. Default value is 200K.

- ab *integer* (*encoding,audio*)
  Set audio bitrate (in bits/s). Default value is 128K.

- bt *integer* (*encoding,video*)
  Set video bitrate tolerance (in bits/s). In 1-pass mode, bitrate
  tolerance specifies how far ratecontrol is willing to deviate from the
  target average bitrate value. This is not related to min/max
  bitrate. Lowering tolerance too much has an adverse effect on quality.

- flags *flags* (*decoding/encoding,audio,video,subtitles*)
  Set generic flags.

Possible values:

- mv4
  Use four motion vector by macroblock (mpeg4).

- qpel
  Use 1/4 pel motion compensation.

- loop
  Use loop filter.

- qscale
  Use fixed qscale.

- pass1
  Use internal 2pass ratecontrol in first pass mode.

- pass2
  Use internal 2pass ratecontrol in second pass mode.

- gray
  Only decode/encode grayscale.

- psnr
  Set error\[?] variables during encoding.

- truncated
  Input bitstream might be randomly truncated.

- drop\_changed
  Don't output frames whose parameters differ from first decoded frame in stream.
  Error AVERROR\_INPUT\_CHANGED is returned when a frame is dropped.

- ildct
  Use interlaced DCT.

- low\_delay
  Force low delay.

- global\_header
  Place global headers in extradata instead of every keyframe.

- bitexact
  Only write platform-, build- and time-independent data. (except (I)DCT).
  This ensures that file and data checksums are reproducible and match between
  platforms. Its primary use is for regression testing.

- aic
  Apply H263 advanced intra coding / mpeg4 ac prediction.

- ilme
  Apply interlaced motion estimation.

- cgop
  Use closed gop.

- output\_corrupt
  Output even potentially corrupted frames.

- time\_base *rational number*
  Set codec time base.

It is the fundamental unit of time (in seconds) in terms of which
frame timestamps are represented. For fixed-fps content, timebase
should be `1 / frame_rate` and timestamp increments should be
identically 1.

- g *integer* (*encoding,video*)
  Set the group of picture (GOP) size. Default value is 12.

- ar *integer* (*decoding/encoding,audio*)
  Set audio sampling rate (in Hz).

- ac *integer* (*decoding/encoding,audio*)
  Set number of audio channels.

- cutoff *integer* (*encoding,audio*)
  Set cutoff bandwidth. (Supported only by selected encoders, see
  their respective documentation sections.)

- frame\_size *integer* (*encoding,audio*)
  Set audio frame size.

Each submitted frame except the last must contain exactly frame\_size
samples per channel. May be 0 when the codec has
CODEC\_CAP\_VARIABLE\_FRAME\_SIZE set, in that case the frame size is not
restricted. It is set by some decoders to indicate constant frame
size.

- frame\_number *integer*
  Set the frame number.

- delay *integer*

- qcomp *float* (*encoding,video*)
  Set video quantizer scale compression (VBR). It is used as a constant
  in the ratecontrol equation. Recommended range for default rc\_eq:
  0.0-1.0.

- qblur *float* (*encoding,video*)
  Set video quantizer scale blur (VBR).

- qmin *integer* (*encoding,video*)
  Set min video quantizer scale (VBR). Must be included between -1 and
  69, default value is 2.

- qmax *integer* (*encoding,video*)
  Set max video quantizer scale (VBR). Must be included between -1 and
  1024, default value is 31.

- qdiff *integer* (*encoding,video*)
  Set max difference between the quantizer scale (VBR).

- bf *integer* (*encoding,video*)
  Set max number of B frames between non-B-frames.

Must be an integer between -1 and 16. 0 means that B-frames are
disabled. If a value of -1 is used, it will choose an automatic value
depending on the encoder.

Default value is 0.

- b\_qfactor *float* (*encoding,video*)
  Set qp factor between P and B frames.

- codec\_tag *integer*

- bug *flags* (*decoding,video*)
  Workaround not auto detected encoder bugs.

Possible values:

- autodetect

- xvid\_ilace
  Xvid interlacing bug (autodetected if fourcc==XVIX)

- ump4
  (autodetected if fourcc==UMP4)

- no\_padding
  padding bug (autodetected)

- amv

- qpel\_chroma

- std\_qpel
  old standard qpel (autodetected per fourcc/version)

- qpel\_chroma2

- direct\_blocksize
  direct-qpel-blocksize bug (autodetected per fourcc/version)

- edge
  edge padding bug (autodetected per fourcc/version)

- hpel\_chroma

- dc\_clip

- ms
  Workaround various bugs in microsoft broken decoders.

- trunc
  trancated frames

- h264\_dp\_nnz
  H.264 nC derivation for partitioned slices, as done by JM rather than by
  9.2.1 (autodetected)

- strict *integer* (*decoding/encoding,audio,video*)
  Specify how strictly to follow the standards.

Possible values:

- very
  strictly conform to an older more strict version of the spec or reference software

- strict
  strictly conform to all the things in the spec no matter what consequences

- normal

- unofficial
  allow unofficial extensions

- experimental
  allow non standardized experimental things, experimental
  (unfinished/work in progress/not well tested) decoders and encoders.
  Note: experimental decoders can pose a security risk, do not use this for
  decoding untrusted input.

- b\_qoffset *float* (*encoding,video*)
  Set QP offset between P and B frames.

- err\_detect *flags* (*decoding,audio,video*)
  Set error detection flags.

Possible values:

- crccheck
  verify embedded CRCs

- bitstream
  detect bitstream specification deviations

- buffer
  detect improper bitstream length

- explode
  abort decoding on minor error detection

- ignore\_err
  ignore decoding errors, and continue decoding.
  This is useful if you want to analyze the content of a video and thus want
  everything to be decoded no matter what. This option will not result in a video
  that is pleasing to watch in case of errors.

- careful
  consider things that violate the spec and have not been seen in the wild as errors

- compliant
  consider all spec non compliancies as errors

- aggressive
  consider things that a sane encoder should not do as an error

- has\_b\_frames *integer*

- block\_align *integer*

- rc\_override\_count *integer*

- maxrate *integer* (*encoding,audio,video*)
  Set max bitrate tolerance (in bits/s). Requires bufsize to be set.

- minrate *integer* (*encoding,audio,video*)
  Set min bitrate tolerance (in bits/s). Most useful in setting up a CBR
  encode. It is of little use elsewise.

- bufsize *integer* (*encoding,audio,video*)
  Set ratecontrol buffer size (in bits).

- i\_qfactor *float* (*encoding,video*)
  Set QP factor between P and I frames.

- i\_qoffset *float* (*encoding,video*)
  Set QP offset between P and I frames.

- dct *integer* (*encoding,video*)
  Set DCT algorithm.

Possible values:

- auto
  autoselect a good one (default)

- fastint
  fast integer

- int
  accurate integer

- mmx

- altivec

- faan
  floating point AAN DCT

- lumi\_mask *float* (*encoding,video*)
  Compress bright areas stronger than medium ones.

- tcplx\_mask *float* (*encoding,video*)
  Set temporal complexity masking.

- scplx\_mask *float* (*encoding,video*)
  Set spatial complexity masking.

- p\_mask *float* (*encoding,video*)
  Set inter masking.

- dark\_mask *float* (*encoding,video*)
  Compress dark areas stronger than medium ones.

- idct *integer* (*decoding/encoding,video*)
  Select IDCT implementation.

Possible values:

- auto

- int

- simple

- simplemmx

- simpleauto
  Automatically pick a IDCT compatible with the simple one

- arm

- altivec

- sh4

- simplearm

- simplearmv5te

- simplearmv6

- simpleneon

- xvid

- faani
  floating point AAN IDCT

- slice\_count *integer*

- ec *flags* (*decoding,video*)
  Set error concealment strategy.

Possible values:

- guess\_mvs
  iterative motion vector (MV) search (slow)

- deblock
  use strong deblock filter for damaged MBs

- favor\_inter
  favor predicting from the previous frame instead of the current

- bits\_per\_coded\_sample *integer*

- aspect *rational number* (*encoding,video*)
  Set sample aspect ratio.

- sar *rational number* (*encoding,video*)
  Set sample aspect ratio. Alias to *aspect*.

- debug *flags* (*decoding/encoding,audio,video,subtitles*)
  Print specific debug info.

Possible values:

- pict
  picture info

- rc
  rate control

- bitstream

- mb\_type
  macroblock (MB) type

- qp
  per-block quantization parameter (QP)

- dct\_coeff

- green\_metadata
  display complexity metadata for the upcoming frame, GoP or for a given duration.

- skip

- startcode

- er
  error recognition

- mmco
  memory management control operations (H.264)

- bugs

- buffers
  picture buffer allocations

- thread\_ops
  threading operations

- nomc
  skip motion compensation

- cmp *integer* (*encoding,video*)
  Set full pel me compare function.

Possible values:

- sad
  sum of absolute differences, fast (default)

- sse
  sum of squared errors

- satd
  sum of absolute Hadamard transformed differences

- dct
  sum of absolute DCT transformed differences

- psnr
  sum of squared quantization errors (avoid, low quality)

- bit
  number of bits needed for the block

- rd
  rate distortion optimal, slow

- zero
  0

- vsad
  sum of absolute vertical differences

- vsse
  sum of squared vertical differences

- nsse
  noise preserving sum of squared differences

- w53
  5/3 wavelet, only used in snow

- w97
  9/7 wavelet, only used in snow

- dctmax

- chroma

- subcmp *integer* (*encoding,video*)
  Set sub pel me compare function.

Possible values:

- sad
  sum of absolute differences, fast (default)

- sse
  sum of squared errors

- satd
  sum of absolute Hadamard transformed differences

- dct
  sum of absolute DCT transformed differences

- psnr
  sum of squared quantization errors (avoid, low quality)

- bit
  number of bits needed for the block

- rd
  rate distortion optimal, slow

- zero
  0

- vsad
  sum of absolute vertical differences

- vsse
  sum of squared vertical differences

- nsse
  noise preserving sum of squared differences

- w53
  5/3 wavelet, only used in snow

- w97
  9/7 wavelet, only used in snow

- dctmax

- chroma

- mbcmp *integer* (*encoding,video*)
  Set macroblock compare function.

Possible values:

- sad
  sum of absolute differences, fast (default)

- sse
  sum of squared errors

- satd
  sum of absolute Hadamard transformed differences

- dct
  sum of absolute DCT transformed differences

- psnr
  sum of squared quantization errors (avoid, low quality)

- bit
  number of bits needed for the block

- rd
  rate distortion optimal, slow

- zero
  0

- vsad
  sum of absolute vertical differences

- vsse
  sum of squared vertical differences

- nsse
  noise preserving sum of squared differences

- w53
  5/3 wavelet, only used in snow

- w97
  9/7 wavelet, only used in snow

- dctmax

- chroma

- ildctcmp *integer* (*encoding,video*)
  Set interlaced dct compare function.

Possible values:

- sad
  sum of absolute differences, fast (default)

- sse
  sum of squared errors

- satd
  sum of absolute Hadamard transformed differences

- dct
  sum of absolute DCT transformed differences

- psnr
  sum of squared quantization errors (avoid, low quality)

- bit
  number of bits needed for the block

- rd
  rate distortion optimal, slow

- zero
  0

- vsad
  sum of absolute vertical differences

- vsse
  sum of squared vertical differences

- nsse
  noise preserving sum of squared differences

- w53
  5/3 wavelet, only used in snow

- w97
  9/7 wavelet, only used in snow

- dctmax

- chroma

- dia\_size *integer* (*encoding,video*)
  Set diamond type & size for motion estimation.
  - (1024, INT\_MAX)
    full motion estimation(slowest)
  - (768, 1024]
    umh motion estimation
  - (512, 768]
    hex motion estimation
  - (256, 512]
    l2s diamond motion estimation
  - \[2,256]
    var diamond motion estimation
  - (-1,  2)
    small diamond motion estimation
  - -1
    funny diamond motion estimation
  - (INT\_MIN, -1)
    sab diamond motion estimation

- last\_pred *integer* (*encoding,video*)
  Set amount of motion predictors from the previous frame.

- precmp *integer* (*encoding,video*)
  Set pre motion estimation compare function.

Possible values:

- sad
  sum of absolute differences, fast (default)

- sse
  sum of squared errors

- satd
  sum of absolute Hadamard transformed differences

- dct
  sum of absolute DCT transformed differences

- psnr
  sum of squared quantization errors (avoid, low quality)

- bit
  number of bits needed for the block

- rd
  rate distortion optimal, slow

- zero
  0

- vsad
  sum of absolute vertical differences

- vsse
  sum of squared vertical differences

- nsse
  noise preserving sum of squared differences

- w53
  5/3 wavelet, only used in snow

- w97
  9/7 wavelet, only used in snow

- dctmax

- chroma

- pre\_dia\_size *integer* (*encoding,video*)
  Set diamond type & size for motion estimation pre-pass.

- subq *integer* (*encoding,video*)
  Set sub pel motion estimation quality.

- me\_range *integer* (*encoding,video*)
  Set limit motion vectors range (1023 for DivX player).

- global\_quality *integer* (*encoding,audio,video*)

- slice\_flags *integer*

- mbd *integer* (*encoding,video*)
  Set macroblock decision algorithm (high quality mode).

Possible values:

- simple
  use mbcmp (default)

- bits
  use fewest bits

- rd
  use best rate distortion

- rc\_init\_occupancy *integer* (*encoding,video*)
  Set number of bits which should be loaded into the rc buffer before
  decoding starts.

- flags2 *flags* (*decoding/encoding,audio,video,subtitles*)

Possible values:

- fast
  Allow non spec compliant speedup tricks.

- noout
  Skip bitstream encoding.

- ignorecrop
  Ignore cropping information from sps.

- local\_header
  Place global headers at every keyframe instead of in extradata.

- chunks
  Frame data might be split into multiple chunks.

- showall
  Show all frames before the first keyframe.

- export\_mvs
  Export motion vectors into frame side-data (see `AV_FRAME_DATA_MOTION_VECTORS`)
  for codecs that support it. See also `doc/examples/export_mvs.c`.

- skip\_manual
  Do not skip samples and export skip information as frame side data.

- ass\_ro\_flush\_noop
  Do not reset ASS ReadOrder field on flush.

- icc\_profiles
  Generate/parse embedded ICC profiles from/to colorimetry tags.

- fixed\_frame\_size
  Force audio encoders to use a fixed frame size.

- export\_side\_data *flags* (*decoding/encoding,audio,video,subtitles*)

Possible values:

- mvs
  Export motion vectors into frame side-data (see `AV_FRAME_DATA_MOTION_VECTORS`)
  for codecs that support it. See also `doc/examples/export_mvs.c`.

- prft
  Export encoder Producer Reference Time into packet side-data (see `AV_PKT_DATA_PRFT`)
  for codecs that support it.

- venc\_params
  Export video encoding parameters through frame side data (see `AV_FRAME_DATA_VIDEO_ENC_PARAMS`)
  for codecs that support it. At present, those are H.264 and VP9.

- film\_grain
  Export film grain parameters through frame side data (see `AV_FRAME_DATA_FILM_GRAIN_PARAMS`).
  Supported at present by AV1 decoders.

- enhancements
  Export picture enhancement metadata through frame side data, e.g. LCEVC (see `AV_FRAME_DATA_LCEVC`).

- threads *integer* (*decoding/encoding,video*)
  Set the number of threads to be used, in case the selected codec
  implementation supports multi-threading.

Possible values:

- auto, 0
  automatically select the number of threads to set

Default value is `auto`.

- dc *integer* (*encoding,video*)
  Set intra\_dc\_precision.

- nssew *integer* (*encoding,video*)
  Set nsse weight.

- skip\_top *integer* (*decoding,video*)
  Set number of macroblock rows at the top which are skipped.

- skip\_bottom *integer* (*decoding,video*)
  Set number of macroblock rows at the bottom which are skipped.

- profile *integer* (*encoding,audio,video*)

Set encoder codec profile. Default value is `unknown`. Encoder specific
profiles are documented in the relevant encoder documentation.

- level *integer* (*encoding,audio,video*)

Set the encoder level. This level depends on the specific codec, and
might correspond to the profile level. It is set by default to
`unknown`.

Possible values:

- unknown

- lowres *integer* (*decoding,audio,video*)
  Decode at 1= 1/2, 2=1/4, 3=1/8 resolutions.

- mblmin *integer* (*encoding,video*)
  Set min macroblock lagrange factor (VBR). Zero selects an automatic limit.

- mblmax *integer* (*encoding,video*)
  Set max macroblock lagrange factor (VBR). Zero selects an automatic limit.

- skip\_loop\_filter *integer* (*decoding,video*)

- skip\_idct        *integer* (*decoding,video*)

- skip\_pred        *integer* (*decoding,video*)

- skip\_frame       *integer* (*decoding,video*)

Make decoder discard processing depending on the frame type selected
by the option value.

`skip_loop_filter` skips frame loop filtering, `skip_idct`
skips frame IDCT/dequantization, `skip_pred` skips prediction
(intra prediction and motion compensation), `skip_frame` skips
decoding.

With both `skip_pred` and `skip_idct` set to `all`
the decoder may skip all pixel operations and output frames with
undefined pixels but valid metadata, such as timestamps and frame
types.

Possible values:

- none
  Discard no frame.

- default
  Discard useless frames like 0-sized frames.

- noref
  Discard all non-reference frames.

- bidir
  Discard all bidirectional frames.

- nokey
  Discard all frames excepts keyframes.

- nointra
  Discard all frames except I frames.

- all
  Discard all frames.

Default value is `default`.

- bidir\_refine *integer* (*encoding,video*)
  Refine the two motion vectors used in bidirectional macroblocks.

- keyint\_min *integer* (*encoding,video*)
  Set minimum interval between IDR-frames.

- refs *integer* (*encoding,video*)
  Set reference frames to consider for motion compensation.

- trellis *integer* (*encoding,audio,video*)
  Set rate-distortion optimal quantization.

- mv0\_threshold *integer* (*encoding,video*)

- compression\_level *integer* (*encoding,audio,video*)

- bits\_per\_raw\_sample *integer*

- channel\_layout *integer* (*decoding/encoding,audio*)
  See channel layout syntax
  for the required syntax.

- rc\_max\_vbv\_use *float* (*encoding,video*)

- rc\_min\_vbv\_use *float* (*encoding,video*)

- color\_primaries *integer* (*decoding/encoding,video*)
  Possible values:
  - bt709
    BT.709
  - bt470m
    BT.470 M
  - bt470bg
    BT.470 BG
  - smpte170m
    SMPTE 170 M
  - smpte240m
    SMPTE 240 M
  - film
    Film
  - bt2020
    BT.2020
  - smpte428
  - smpte428\_1
    SMPTE ST 428-1
  - smpte431
    SMPTE 431-2
  - smpte432
    SMPTE 432-1
  - jedec-p22
    JEDEC P22

- color\_trc *integer* (*decoding/encoding,video*)
  Possible values:
  - bt709
    BT.709
  - gamma22
    BT.470 M
  - gamma28
    BT.470 BG
  - smpte170m
    SMPTE 170 M
  - smpte240m
    SMPTE 240 M
  - linear
    Linear
  - log
  - log100
    Log
  - log\_sqrt
  - log316
    Log square root
  - iec61966\_2\_4
  - iec61966-2-4
    IEC 61966-2-4
  - bt1361
  - bt1361e
    BT.1361
  - iec61966\_2\_1
  - iec61966-2-1
    IEC 61966-2-1
  - bt2020\_10
  - bt2020\_10bit
    BT.2020 - 10 bit
  - bt2020\_12
  - bt2020\_12bit
    BT.2020 - 12 bit
  - smpte2084
    SMPTE ST 2084
  - smpte428
  - smpte428\_1
    SMPTE ST 428-1
  - arib-std-b67
    ARIB STD-B67

- colorspace *integer* (*decoding/encoding,video*)
  Possible values:
  - rgb
    RGB
  - bt709
    BT.709
  - fcc
    FCC
  - bt470bg
    BT.470 BG
  - smpte170m
    SMPTE 170 M
  - smpte240m
    SMPTE 240 M
  - ycocg
    YCOCG
  - bt2020nc
  - bt2020\_ncl
    BT.2020 NCL
  - bt2020c
  - bt2020\_cl
    BT.2020 CL
  - smpte2085
    SMPTE 2085
  - chroma-derived-nc
    Chroma-derived NCL
  - chroma-derived-c
    Chroma-derived CL
  - ictcp
    ICtCp

- color\_range *integer* (*decoding/encoding,video*)
  If used as input parameter, it serves as a hint to the decoder, which
  color\_range the input has.
  Possible values:
  - tv
  - mpeg
  - limited
    MPEG (219\*2^(n-8))
  - pc
  - jpeg
  - full
    JPEG (2^n-1)

- chroma\_sample\_location *integer* (*decoding/encoding,video*)
  Possible values:
  - left

  - center

  - topleft

  - top

  - bottomleft

  - bottom

- alpha\_mode *integer* (*decoding/encoding,video*)
  Possible values:
  - premultiplied
  - straight

- log\_level\_offset *integer*
  Set the log level offset.

- slices *integer* (*encoding,video*)
  Number of slices, used in parallelized encoding.

- thread\_type *flags* (*decoding/encoding,video*)
  Select which multithreading methods to use.

Use of `frame` will increase decoding delay by one frame per
thread, so clients which cannot provide future frames should not use
it.

Possible values:

- slice
  Decode more than one part of a single frame at once.

Multithreading using slices works only when the video was encoded with
slices.

- frame
  Decode more than one frame at once.

Default value is `slice+frame`.

- audio\_service\_type *integer* (*encoding,audio*)
  Set audio service type.

Possible values:

- ma
  Main Audio Service

- ef
  Effects

- vi
  Visually Impaired

- hi
  Hearing Impaired

- di
  Dialogue

- co
  Commentary

- em
  Emergency

- vo
  Voice Over

- ka
  Karaoke

- request\_sample\_fmt *sample\_fmt* (*decoding,audio*)
  Set sample format audio decoders should prefer. Default value is
  `none`.

- pkt\_timebase *rational number*

- sub\_charenc *encoding* (*decoding,subtitles*)
  Set the input subtitles character encoding.

- field\_order  *field\_order* (*video*)
  Set/override the field order of the video.
  Possible values:
  - progressive
    Progressive video
  - tt
    Interlaced video, top field coded and displayed first
  - bb
    Interlaced video, bottom field coded and displayed first
  - tb
    Interlaced video, top coded first, bottom displayed first
  - bt
    Interlaced video, bottom coded first, top displayed first

- skip\_alpha *bool* (*decoding,video*)
  Set to 1 to disable processing alpha (transparency). This works like the
  `gray` flag in the `flags` option which skips chroma information
  instead of alpha. Default is 0.

- codec\_whitelist *list* (*input*)
  "," separated list of allowed decoders. By default all are allowed.

- dump\_separator *string* (*input*)
  Separator used to separate the fields printed on the command line about the
  Stream parameters.
  For example, to separate the fields with newlines and indentation:

```text
ffprobe -dump_separator "
                          "  -i ~/videos/matrixbench_mpeg2.mpg
```

- max\_pixels *integer* (*decoding/encoding,video*)
  Maximum number of pixels per image. This value can be used to avoid out of
  memory failures due to large images.

- apply\_cropping *bool* (*decoding,video*)
  Enable cropping if cropping parameters are multiples of the required
  alignment for the left and top parameters. If the alignment is not met the
  cropping will be partially applied to maintain alignment.
  Default is 1 (enabled).
  Note: The required alignment depends on if `AV_CODEC_FLAG_UNALIGNED` is set and the
  CPU. `AV_CODEC_FLAG_UNALIGNED` cannot be changed from the command line. Also hardware
  decoders will not apply left/top Cropping.

- lcevc-dec-params *string* (*decoding,video*)
  A :-separated list of key=value parameters passed to liblcevc-dec to initialize it.

# Decoders

Decoders are configured elements in FFmpeg which allow the decoding of
multimedia streams.

When you configure your FFmpeg build, all the supported native decoders
are enabled by default. Decoders requiring an external library must be enabled
manually via the corresponding `--enable-lib` option. You can list all
available decoders using the configure option `--list-decoders`.

You can disable all the decoders with the configure option
`--disable-decoders` and selectively enable / disable single decoders
with the options `--enable-decoder=*DECODER*` /
`--disable-decoder=*DECODER*`.

The option `-decoders` of the ff\* tools will display the list of
enabled decoders.

# Video Decoders

A description of some of the currently available video decoders
follows.

## av1

AOMedia Video 1 (AV1) decoder.

### Options

- operating\_point
  Select an operating point of a scalable AV1 bitstream (0 - 31). Default is 0.

## hevc

HEVC (AKA ITU-T H.265 or ISO/IEC 23008-2) decoder.

The decoder supports MV-HEVC multiview streams with at most two views. Views to
be output are selected by supplying a list of view IDs to the decoder (the
`view_ids` option). This option may be set either statically before
decoder init, or from the `get_format()` callback - useful for the case
when the view count or IDs change dynamically during decoding.

Only the base layer is decoded by default.

Note that if you are using the `ffmpeg` CLI tool, you should be using view
specifiers as documented in its manual, rather than the options documented here.

### Options

- view\_ids (MV-HEVC)
  Specify a list of view IDs that should be output. This option can also be set to
  a single '-1', which will cause all views defined in the VPS to be decoded and
  output.

- view\_ids\_available (MV-HEVC)
  This option may be read by the caller to retrieve an array of view IDs available
  in the active VPS. The array is empty for single-layer video.

The value of this option is guaranteed to be accurate when read from the
`get_format()` callback. It may also be set at other times (e.g. after
opening the decoder), but the value is informational only and may be incorrect
(e.g. when the stream contains multiple distinct VPS NALUs).

- view\_pos\_available (MV-HEVC)
  This option may be read by the caller to retrieve an array of view positions
  (left, right, or unspecified) available in the active VPS, as
  `AVStereo3DView` values. When the array is available, its elements apply to
  the corresponding elements of `view_ids_available`, i.e.
  `view_pos_available[i]` contains the position of view with ID
  `view_ids_available[i]`.

Same validity restrictions as for `view_ids_available` apply to
this option.

- tile\_interleave
  Decode pictures split into tile columns in CTB row order rather than in tile
  scan order, so that frame threading keeps overlapping. With the tile scan the
  lower CTB rows are published only once the last tile column has been decoded,
  which stalls the frames waiting for them. Only the order in which the CTBs are
  decoded changes, the output is the same.

The default of -1 takes this order for eligible pictures when frame threading is
in use, 0 disables it, and 1 takes it for eligible pictures even without frame
threading. A picture is eligible when it has two or more tile columns, does not
use entropy coding synchronization and packs its tiles into slices in a layout
the traversal supports. Every other picture is decoded in tile scan order as
before. With slice threading, a picture whose tiles are all carried in one
slice is still decoded tile-parallel, whatever this option is set to.

## vvc

Versatile Video Coding (VVC, ITU-T H.266 or ISO/IEC 23090-3) decoder.

The software decoder supports monochrome, 4:2:0, 4:2:2 and 4:4:4 video
with 8, 10, 12, 14 or 16 bits per sample.

On supported devices, VAAPI can decode 8-bit and 10-bit 4:2:0 video
conforming to the Main 10 profile.

The decoder supports multilayer bitstreams. It decodes the layers of the
target output layer set (OLS) and outputs the pictures of its output layers,
the pictures of an access unit in ascending `nuh_layer_id` order. Each
frame of a multilayer bitstream carries its `nuh_layer_id` in the
`vvc_layer_id` frame metadata entry.

An output layer set that requires decoding multiple layers is decoded
in software.

### Options

- target\_ols
  Index of the target OLS. The default of -1 follows the operating point
  information (OPI) NAL unit when it specifies an OLS. Otherwise, in the
  first access unit, select the OLS with the most layers. Among those with
  the most layers, prefer the one with the most output layers, then the
  lowest index.

- output\_layer
  Output only the layer with this `nuh_layer_id`, which must be an output
  layer of the target OLS. The layers it depends on are still decoded. The
  default of -1 outputs all output layers of the target OLS.

## rawvideo

Raw video decoder.

This decoder decodes rawvideo streams.

### Options

- top *top\_field\_first*
  Specify the assumed field type of the input video.
  - -1
    the video is assumed to be progressive (default)
  - 0
    bottom-field-first is assumed
  - 1
    top-field-first is assumed

## libastcenc

ARM ASTC Encoder wrapper for decoding ASTC textures.

This decoder requires the Arm ASTC Encoder (astc-encoder) library version
5.4 or newer, installed as `astcenc/astcenc.h` next to a library that
`-lastcenc` finds. Pass `--enable-version3` together with
`--enable-libastcenc` to configure.

The `.astc` header does not record the intended decoding profile.
Individual blocks identify their endpoint encodings, but this does not
establish the sRGB versus linear interpretation. The decoder therefore uses
the container metadata or `dec_profile`: a KTX sRGB texture is decoded
as `ldr-srgb`, while a KTX texture in the linear format is sampled with
HDR precision (`hdr-ldr-a`, half-float output) because the linear GL
internal format says nothing about LDR. A raw `.astc` file carries no
profile at all, so it falls back to `ldr-srgb`; use `dec_profile`
for a raw HDR image:

```text
ffmpeg -dec_profile hdr-ldr-a -i input.astc output.png
```

### Options

- dec\_profile *int*
  Color profile to decode with, overriding the container metadata. It must
  match the profile the texture was encoded with: `astcenc` substitutes
  a fixed magenta error color for blocks whose endpoints do not fit the
  selected profile. The values are `ldr`, `ldr-srgb`,
  `hdr-ldr-a` and `hdr`. Without this option the profile published
  by the container is used; a raw `.astc` stream, which publishes none,
  falls back to `ldr-srgb`.

## libdav1d

dav1d AV1 decoder.

libdav1d allows libavcodec to decode the AOMedia Video 1 (AV1) codec.
Requires the presence of the libdav1d headers and library during configuration.
You need to explicitly configure the build with `--enable-libdav1d`.

### Options

The following options are supported by the libdav1d wrapper.

- max\_frame\_delay
  Set max amount of frames the decoder may buffer internally. The default value is 0
  (autodetect).

- filmgrain
  Apply film grain to the decoded video if present in the bitstream. Defaults to the
  internal default of the library.
  This option is deprecated and will be removed in the future. See the global option
  `export_side_data` to export Film Grain parameters instead of applying it.

- oppoint
  Select an operating point of a scalable AV1 bitstream (0 - 31). Defaults to the
  internal default of the library.

- alllayers
  Output all spatial layers of a scalable AV1 bitstream. The default value is false.

## libdavs2

AVS2-P2/IEEE1857.4 video decoder wrapper.

This decoder allows libavcodec to decode AVS2 streams with davs2 library.

## libuavs3d

AVS3-P2/IEEE1857.10 video decoder.

libuavs3d allows libavcodec to decode AVS3 streams.
Requires the presence of the libuavs3d headers and library during configuration.
You need to explicitly configure the build with `--enable-libuavs3d`.

### Options

The following option is supported by the libuavs3d wrapper.

- frame\_threads
  Set amount of frame threads to use during decoding. The default value is 0 (autodetect).

## libxevd

eXtra-fast Essential Video Decoder (XEVD) MPEG-5 EVC decoder wrapper.

This decoder requires the presence of the libxevd headers and library
during configuration. You need to explicitly configure the build with
`--enable-libxevd`.

The xevd project website is at <https://github.com/mpeg5/xevd>.

### Options

The following options are supported by the libxevd wrapper.
The xevd-equivalent options or values are listed in parentheses for easy migration.

To get a more accurate and extensive documentation of the libxevd options,
invoke the command  `xevd_app --help` or consult the libxevd documentation.

- threads (*threads*)
  Force to use a specific number of threads

## QSV Decoders

The family of Intel QuickSync Video decoders (VC1, MPEG-2, H.264, HEVC,
JPEG/MJPEG, VP8, VP9, AV1, VVC).

### Common Options

The following options are supported by all qsv decoders.

- *async\_depth*
  Internal parallelization depth, the higher the value the higher the latency.

- *gpu\_copy*
  A GPU-accelerated copy between video and system memory
  - default
  - on
  - off

### HEVC Options

Extra options for hevc\_qsv.

- *load\_plugin*
  A user plugin to load in an internal session
  - none
  - hevc\_sw
  - hevc\_hw

- *load\_plugins*
  A :-separate list of hexadecimal plugin UIDs to load in an internal session

## v210

Uncompressed 4:2:2 10-bit decoder.

### Options

- custom\_stride
  Set the line size of the v210 data in bytes. The default value is 0
  (autodetect). You can use the special -1 value for a strideless v210 as seen in
  BOXX files.

# Audio Decoders

A description of some of the currently available audio decoders
follows.

## aac

The native AAC, fixed-point AAC and LATM decoders accept the following
playback gain options. MPEG-4 dynamic range control is applied to Main, LC
and SSR streams, including HE-AAC. LTP and ER profiles retain their
existing output gain. Gains sent before the first audio can be lost. When
switching from HE-AAC to LC, the overlap can have the wrong gain.

- drc\_scale
  Scale both cuts and boosts signalled by MPEG-4 AAC dynamic range control.
  The default of 0 disables them, 0.5 halves the change in dB, and 1 applies
  the full gain.

- target\_level
  Set the target output level in dBFS from -70 to 0. The default of 0 disables
  normalization. When a program reference level is present, normalization
  applies independently of `drc_scale`. For xHE-AAC the decoder uses
  the signalled loudness metadata.

- dual\_mono\_mode
  Choose which dual-mono channels to play. The default `auto` follows
  the channel recommendation in the packet side data when available.
  Use `main` or `sub` to copy the first or second channel to both
  output channels. Use `both` to keep the channels separate.

For Japanese ADTS that starts with channel configuration 0 and no program
configuration element, any explicit choice, including `both`, assumes
dual mono. The `auto` mode does so only with a channel recommendation.

## ac3

AC-3 audio decoder.

This decoder implements part of ATSC A/52:2010 and ETSI TS 102 366, as well as
the undocumented RealAudio 3 (a.k.a. dnet).

### AC-3 Decoder Options

- -drc\_scale *value*
  Dynamic Range Scale Factor. The factor to apply to dynamic range values
  from the AC-3 stream. This factor is applied exponentially. The default value is 1.
  There are 3 notable scale factor ranges:
  - drc\_scale == 0
    DRC disabled. Produces full range audio.
  - 0 < drc\_scale <= 1
    DRC enabled.  Applies a fraction of the stream DRC value.
    Audio reproduction is between full range and full compression.
  - drc\_scale > 1
    DRC enabled. Applies drc\_scale asymmetrically.
    Loud sounds are fully compressed.  Soft sounds are enhanced.

## alac

Apple Lossless Audio Codec decoder.

### ALAC Decoder options

- -rice\_history\_bug *boolean*
  Some files written by older FFmpeg ALAC encoders use an incorrect Rice history
  update after a run of zeros. To decode an affected file, set
  `-rice_history_bug 1` before `-i`. Leave this option disabled
  (the default) for correctly encoded files.

## dca

DCA (DTS Coherent Acoustics) audio decoder, including the DTS-HD extensions.

### DCA Decoder Options

- -downmix *channel\_layout*
  Request a smaller channel layout from the decoder: `stereo`,
  `5.0(side)`, `5.1(side)` or `7.1`.

A DTS:X stream in the standard presentation decodes to 7.1.4 by default. Its
four height channels are carried in an extension at the end of each lossless
(XLL) frame, and the encoder also folds them into the 7.1 bed, so the decoder
removes them from the bed when it outputs them. Requesting `7.1` outputs
the bed as coded instead, with the heights folded in, and so does every
smaller layout. A `7.1` request has no effect on other streams.

## flac

FLAC audio decoder.

This decoder aims to implement the complete FLAC specification from Xiph.

### FLAC Decoder options

- -use\_buggy\_lpc
  The lavc FLAC encoder used to produce buggy streams with high lpc values
  (like the default value). This option makes it possible to decode such streams
  correctly by using lavc's old buggy lpc logic for decoding.

## ffwavesynth

Internal wave synthesizer.

This decoder generates wave patterns according to predefined sequences. Its
use is purely internal and the format of the data it accepts is not publicly
documented.

## libgsm

libgsm decoder wrapper.

libgsm allows libavcodec to decode the GSM full rate audio codec. Requires
the presence of the libgsm headers and library during configuration. You need
to explicitly configure the build with `--enable-libgsm`.

This decoder supports both the ordinary GSM and the Microsoft variant.

## libilbc

libilbc decoder wrapper.

libilbc allows libavcodec to decode the Internet Low Bitrate Codec (iLBC)
audio codec. Requires the presence of the libilbc headers and library during
configuration. You need to explicitly configure the build with
`--enable-libilbc`.

### Options

The following option is supported by the libilbc wrapper.

- enhance

Enable the enhancement of the decoded audio when set to 1. The default
value is 0 (disabled).

## libmpeghdec

libmpeghdec decoder wrapper.

libmpeghdec allows libmpeghdec to decode the MPEG-H 3D audio codec.
Requires the presence of the libmpeghdec headers and library during
configuration. You need to explicitly configure the build with
`--enable-libmpeghdec --enable-nonfree`.

## libopencore-amrnb

libopencore-amrnb decoder wrapper.

libopencore-amrnb allows libavcodec to decode the Adaptive Multi-Rate
Narrowband audio codec. Using it requires the presence of the
libopencore-amrnb headers and library during configuration. You need to
explicitly configure the build with `--enable-libopencore-amrnb`.

An FFmpeg native decoder for AMR-NB exists, so users can decode AMR-NB
without this library.

## libopencore-amrwb

libopencore-amrwb decoder wrapper.

libopencore-amrwb allows libavcodec to decode the Adaptive Multi-Rate
Wideband audio codec. Using it requires the presence of the
libopencore-amrwb headers and library during configuration. You need to
explicitly configure the build with `--enable-libopencore-amrwb`.

An FFmpeg native decoder for AMR-WB exists, so users can decode AMR-WB
without this library.

## libopus

libopus decoder wrapper.

libopus allows libavcodec to decode the Opus Interactive Audio Codec.
Requires the presence of the libopus headers and library during
configuration. You need to explicitly configure the build with
`--enable-libopus`.

An FFmpeg native decoder for Opus exists, so users can decode Opus
without this library.

## pcm\_dvda

PCM DVD-Audio decoder.

Decodes the LPCM variant stored in DVD-Audio AOB files. Unlike DVD-Video
LPCM it supports sample rates up to 192 kHz and allows splitting the
channels into two groups with different quantization.

## s302m

SMPTE ST 302 decoder.

SMPTE ST 302 is a method for storing AES3 data format within an MPEG Transport
Stream. AES3 streams can contain LPCM streams of 2, 4, 6 or 8 channels with a
bit depth of 16, 20 or 24-bits at a sample rate of 48 kHz.
They can also contain non-PCM codec streams such as AC-3 or Dolby-E.

Decoding non-PCM streams directly requires that the necessary stream decoder be
present in the build. At present, only Dolby-E decoding is supported.
The decoded sample format, sample rate and channel layout must remain constant.
It also requires that the carrier stream not contain a mix of other signals like
LPCM or pauses alongside the non-PCM data. Finally, each non-PCM packet must be
fully contained within its parent S302M packet.

### Options

The following options are supported by the s302m decoder.

- non\_pcm\_mode *mode*
  Specify how to process non-PCM streams

  - copy
    Treat data as if it were LPCM.
  - drop
    Discard the stream.
  - decode\_copy
    Decode if possible else treat the same as `copy`.
  - decode\_drop
    Decode if possible else treat the same as `drop`.

The default value is `decode_drop`. This option does not affect the processing of
LPCM streams.

- non\_pcm\_options *options*
  Set options for non-PCM decoder using a list of key=value pairs separated by ":".
  Consult the docs for the non-PCM decoder for its options.

# Subtitles Decoders

## libaribb24

ARIB STD-B24 caption decoder.

Implements profiles A and C of the ARIB STD-B24 standard.

### libaribb24 Decoder Options

- -aribb24-base-path *path*
  Sets the base path for the libaribb24 library. This is utilized for reading of
  configuration files (for custom unicode conversions), and for dumping of
  non-text symbols as images under that location.

Unset by default.

- -aribb24-skip-ruby-text *boolean*
  Tells the decoder wrapper to skip text blocks that contain half-height ruby
  text.

Enabled by default.

## libaribcaption

Yet another ARIB STD-B24 caption decoder using external *libaribcaption*
library.

Implements profiles A and C of the Japanese ARIB STD-B24 standard,
Brazilian ABNT NBR 15606-1, and Philippines version of ISDB-T.

Requires the presence of the libaribcaption headers and library
(<https://github.com/xqq/libaribcaption>) during configuration.
You need to explicitly configure the build with `--enable-libaribcaption`.
If both *libaribb24* and *libaribcaption* are enabled, *libaribcaption*
decoder precedes.

### libaribcaption Decoder Options

- -sub\_type *subtitle\_type*
  Specifies the format of the decoded subtitles.

  - bitmap
    Graphical image.
  - ass
    ASS formatted text.
  - text
    Simple text based output without formatting.

The default is *ass* as same as *libaribb24* decoder.
Some present players (e.g., *mpv*) expect ASS format for ARIB caption.

- -caption\_encoding *encoding\_scheme*
  Specifies the encoding scheme of input subtitle text.

  - auto
    Automatically detect text encoding (default).
  - jis
    8bit-char JIS encoding defined in ARIB STD B24.
    This encoding used in Japan for ISDB captions.
  - utf8
    UTF-8 encoding defined in ARIB STD B24.
    This encoding is used in Philippines for ISDB-T captions.
  - latin
    Latin character encoding defined in ABNT NBR 15606-1.
    This encoding is used in South America for SBTVD / ISDB-Tb captions.

- -font *font\_name\[,font\_name2,...]*
  Specify comma-separated list of font family names to be used for *bitmap*
  or *ass* type subtitle rendering.
  Only first font name is used for *ass* type subtitle.

If not specified, use internally defined default font family.

- -ass\_single\_rect *boolean*
  ARIB STD-B24 specifies that some captions may be displayed at different
  positions at a time (multi-rectangle subtitle).
  Since some players (e.g., old *mpv*) can't handle multiple ASS rectangles
  in a single AVSubtitle, or multiple ASS rectangles of indeterminate duration
  with the same start timestamp, this option can change the behavior so that
  all the texts are displayed in a single ASS rectangle.

The default is *false*.

If your player cannot handle AVSubtitles with multiple ASS rectangles properly,
set this option to *true* or define `ASS_SINGLE_RECT=1` to change
default behavior at compilation.

- -force\_outline\_text *boolean*
  Specify whether always render outline text for all characters regardless of
  the indication by character style.

The default is *false*.

- -outline\_width *number* (0.0 - 3.0)
  Specify width for outline text, in dots (relative).

The default is *1.5*.

- -ignore\_background *boolean*
  Specify whether to ignore background color rendering.

The default is *false*.

- -ignore\_ruby *boolean*
  Specify whether to ignore rendering for ruby-like (furigana) characters.

The default is *false*.

- -replace\_drcs *boolean*
  Specify whether to render replaced DRCS characters as Unicode characters.

The default is *true*.

- -replace\_msz\_ascii *boolean*
  Specify whether to replace MSZ (Middle Size; half width) fullwidth
  alphanumerics with halfwidth alphanumerics.

The default is *true*.

- -replace\_msz\_japanese *boolean*
  Specify whether to replace some MSZ (Middle Size; half width) fullwidth
  japanese special characters with halfwidth ones.

The default is *true*.

- -replace\_msz\_glyph *boolean*
  Specify whether to replace MSZ (Middle Size; half width) characters
  with halfwidth glyphs if the fonts supports it.
  This option works under FreeType or DirectWrite renderer
  with Adobe-Japan1 compliant fonts.
  e.g., IBM Plex Sans JP, Morisawa BIZ UDGothic, Morisawa BIZ UDMincho,
  Yu Gothic, Yu Mincho, and Meiryo.

The default is *true*.

- -canvas\_size *image\_size*
  Specify the resolution of the canvas to render subtitles to; usually, this
  should be frame size of input video.
  This only applies when `-subtitle_type` is set to *bitmap*.

## The libaribcaption decoder assumes input frame size for bitmap rendering as below:

## PROFILE\_A : 1440 x 1080 with SAR (PAR) 4:3

PROFILE\_C : 320 x 180 with SAR (PAR) 1:1

If actual frame size of input video does not match above assumption,
the rendered captions may be distorted.
To make the captions undistorted, add `-canvas_size` option to specify
actual input video size.

Note that the `-canvas_size` option is not required for video with
different size but same aspect ratio.
In such cases, the caption will be stretched or shrunk to actual video size
if `-canvas_size` option is not specified.
If `-canvas_size` option is specified with different size,
the caption will be stretched or shrunk as specified size with calculated SAR.

### libaribcaption decoder usage examples

Display MPEG-TS file with ARIB subtitle by `ffplay` tool:

```text
ffplay -sub_type bitmap MPEG.TS
```

Display MPEG-TS file with input frame size 1920x1080 by `ffplay` tool:

```text
ffplay -sub_type bitmap -canvas_size 1920x1080 MPEG.TS
```

Embed ARIB subtitle in transcoded video:

```text
ffmpeg -sub_type bitmap -i src.m2t -filter_complex "[0:v][0:s]overlay" -vcodec h264 dest.mp4
```

## cc\_dec

CEA-608 closed caption decoder (`cc_dec`). It decodes the line 21 captions
carried in ATSC A/53 `cc_data` (for example the `+subcc` stream of
the `movie` source, or the output of the SCC demuxer) into ASS events: one
event for each caption row, placed with `\pos`. Flashing, background and
foreground attributes are mapped to ASS override tags.

Each of the two fields carries two data channels. A caption is decoded when it
is addressed to the selected field and data channel (CC1 and CC3 are channel 1
of the first and second field, CC2 and CC4 channel 2).

When 45 consecutive pairs of the selected field carry no valid data (a parity
error, or the field's `cc_valid` cleared), the display is erased and stays
off until 15 consecutive valid pairs have been received (CTA-608-E C.21). A
packet is read as one `cc_data` structure, so where several were joined
into one, a loss of data signalled in a later one is not detected.

In the default mode a roll-up row is one event, from its first character to the
next change. Use `real_time` to follow the text as it is typed.

### Options

- real\_time
  Emit the captions as they are decoded instead of when they are complete, for
  display with a minimum delay. Default is `false`.

- real\_time\_latency\_msec
  Minimum time between two periodic real-time updates, in milliseconds, while
  text is being typed or rolled. A command that changes the whole display (end of
  caption, erase display) is shown at once, and so is the update still waiting at
  the end of the stream. The range is 0 to 500. Default is `200`.

- data\_field
  Select the field to decode: `first`, `second`, or `auto` (the
  default) to pick the field of the first `cc_data` triplet that appears. A
  stream that sends the two fields alternately may start with the second one:
  select the field explicitly in that case.

- data\_channel
  Select the data channel of the field to decode, 1 (CC1 or CC3, the default) or
  2 (CC2 or CC4). Data addressed to the other channel is ignored, so a stream
  that only carries CC2 or CC4 needs this option.

The `subtitles` filter opens its own decoder with the default options, so
it cannot burn in such a stream directly. Decode it to a subtitle file first and
burn that in:

```text
ffmpeg -data_channel 2 -i in.scc out.ass
ffmpeg -i video.mp4 -vf subtitles=out.ass out.mp4
```

## dvbsub

### Options

- compute\_clut
  - -2
    Compute clut once if no matching CLUT is in the stream.
  - -1
    Compute clut if no matching CLUT is in the stream.
  - 0
    Never compute CLUT
  - 1
    Always compute CLUT and override the one provided in the stream.
- dvb\_substream
  Selects the dvb substream, or all substreams if -1 which is default.

## dvdsub

This codec decodes the bitmap subtitles used in DVDs; the same subtitles can
also be found in VobSub file pairs and in some Matroska files.

### Options

- palette
  Specify the global palette used by the bitmaps. When stored in VobSub, the
  palette is normally specified in the index file; in Matroska, the palette is
  stored in the codec extra-data in the same format as in VobSub. In DVDs, the
  palette is stored in the IFO file, and therefore not available when reading
  from dumped VOB files.

The format for this option is a string containing 16 24-bits hexadecimal
numbers (without 0x prefix) separated by commas, for example `0d00ee,
ee450d, 101010, eaeaea, 0ce60b, ec14ed, ebff0b, 0d617a, 7b7b7b, d1d1d1,
7b2a0e, 0d950c, 0f007b, cf0dec, cfa80c, 7c127b`.

- ifo\_palette
  Specify the IFO file from which the global palette is obtained.
  (experimental)

- forced\_subs\_only
  Only decode subtitle entries marked as forced. Some titles have forced
  and non-forced subtitles in the same track. Setting this flag to `1`
  will only keep the forced subtitles. Default value is `0`.

## libzvbi-teletext

Libzvbi allows libavcodec to decode DVB teletext pages and DVB teletext
subtitles. Requires the presence of the libzvbi headers and library during
configuration. You need to explicitly configure the build with
`--enable-libzvbi`.

### Options

- txt\_page
  List of teletext page numbers to decode. Pages that do not match the specified
  list are dropped. You may use the special `*` string to match all pages,
  or `subtitle` to match all subtitle pages.
  Default value is \*.
- txt\_default\_region
  Set default character set used for decoding, a value between 0 and 87 (see
  ETS 300 706, Section 15, Table 32). Default value is -1, which does not
  override the libzvbi default. This option is needed for some legacy level 1.0
  transmissions which cannot signal the proper charset.
- txt\_chop\_top
  Discards the top teletext line. Default value is 1.
- txt\_format
  Specifies the format of the decoded subtitles.
  - bitmap
    The default format, you should use this for teletext pages, because certain
    graphics and colors cannot be expressed in simple text or even ASS.
  - text
    Simple text based output without formatting.
  - ass
    Formatted ASS output, subtitle pages and teletext pages are returned in
    different styles, subtitle pages are stripped down to text, but an effort is
    made to keep the text alignment and the formatting.
- txt\_left
  X offset of generated bitmaps, default is 0.
- txt\_top
  Y offset of generated bitmaps, default is 0.
- txt\_chop\_spaces
  Chops leading and trailing spaces and removes empty lines from the generated
  text. This option is useful for teletext based subtitles where empty spaces may
  be present at the start or at the end of the lines or empty lines may be
  present between the subtitle lines because of double-sized teletext characters.
  Default value is 1.
- txt\_duration
  Sets the display duration of the decoded teletext pages or subtitles in
  milliseconds. Default value is -1 which means infinity or until the next
  subtitle event comes.
- txt\_transparent
  Force transparent background of the generated teletext bitmaps. Default value
  is 0 which means an opaque background.
- txt\_opacity
  Sets the opacity (0-255) of the teletext background. If
  `txt_transparent` is not set, it only affects characters between a start
  box and an end box, typically subtitles. Default value is 0 if
  `txt_transparent` is set, 255 otherwise.

# Encoders

Encoders are configured elements in FFmpeg which allow the encoding of
multimedia streams.

When you configure your FFmpeg build, all the supported native encoders
are enabled by default. Encoders requiring an external library must be enabled
manually via the corresponding `--enable-lib` option. You can list all
available encoders using the configure option `--list-encoders`.

You can disable all the encoders with the configure option
`--disable-encoders` and selectively enable / disable single encoders
with the options `--enable-encoder=*ENCODER*` /
`--disable-encoder=*ENCODER*`.

The option `-encoders` of the ff\* tools will display the list of
enabled encoders.

# Audio Encoders

A description of some of the currently available audio encoders
follows.

<a id="aacenc"></a>

## aac

Advanced Audio Coding (AAC) encoder.

This encoder is the default AAC encoder, natively implemented into FFmpeg.

### Options

- b
  Set bit rate in bits/s. Setting this automatically activates constant bit rate
  (CBR) mode. If this option is unspecified it is set to 128kbps.

- q
  Set quality for variable bit rate (VBR) mode. This option is valid only using
  the `ffmpeg` command-line tool. For library interface users, use
  `global_quality`.

With the default `nmr` coder, VBR holds a constant noise-to-mask target
and lets the bitrate follow the content. Higher values are finer: `1`
lands near 128 kbps for typical stereo music, and each doubling of the value
raises the rate by roughly a third; values above about 6 make no further
difference. A quality setting takes precedence over `b` and
`aac_rc`.

- cutoff
  Set cutoff frequency. If unspecified will allow the encoder to dynamically
  adjust the cutoff to improve clarity on low bitrates.

- aac\_coder
  Set AAC encoder coding method. Possible values:

  - twoloop
    Two loop searching (TLS) method. This is the default method.

This method first sets quantizers depending on band thresholds and then tries
to find an optimal combination by adding or subtracting a specific value from
all quantizers and adjusting some individual quantizer a little.  Will tune
itself based on whether `aac_is`, `aac_ms` and `aac_pns`
are enabled.

- anmr
  Average noise to mask ratio (ANMR) trellis-based solution.

This is an experimental coder which currently produces a lower quality, is more
unstable and is slower than the default twoloop coder but has potential.
Currently has no support for the `aac_is` or `aac_pns` options.
Not currently recommended.

- fast
  Constant quantizer method.

Uses a cheaper version of twoloop algorithm that doesn't try to do as many
clever adjustments. Worse with low bitrates (less than 64kbps), but is better
and much faster at higher bitrates.

- aac\_rc
  Rate-control mode of the `nmr` coder when a bitrate is set with `b`
  (other coders ignore it; `q` takes precedence). Possible values:

  - cbr
    Constant bitrate within the decoder's bit reservoir. This is the default.

  - abr
    Average bitrate: a constant-quality target, as in VBR, whose set-point a slow
    servo moves to meet `b` over the length of the stream. Local quality
    stays constant, so short files and individual passages can deviate from the
    requested rate; the average converges over minutes rather than seconds. Below
    roughly 56 kbps stereo the rate lands above the request; use `cbr` there.

- aac\_ms
  Sets mid/side coding mode. The default value of "auto" will automatically use
  M/S with bands which will benefit from such coding. Can be forced for all bands
  using the value "enable", which is mainly useful for debugging or disabled using
  "disable".

- aac\_is
  Sets intensity stereo coding tool usage. By default, it's enabled and will
  automatically toggle IS for similar pairs of stereo bands if it's beneficial.
  Can be disabled for debugging by setting the value to "disable".

- aac\_pns
  Uses perceptual noise substitution to replace low entropy high frequency bands
  with imperceptible white noise during the decoding process. By default, it's
  enabled, but can be disabled for debugging purposes by using "disable".

- aac\_tns
  Enables the use of a multitap FIR filter which spans through the high frequency
  bands to hide quantization noise during the encoding process and is reverted
  by the decoder. As well as decreasing unpleasant artifacts in the high range
  this also reduces the entropy in the high bands and allows for more bits to
  be used by the mid-low bands. By default it's enabled but can be disabled for
  debugging by setting the option to "disable".

- aac\_ltp
  Enables the use of the long term prediction extension which increases coding
  efficiency in very low bandwidth situations such as encoding of voice or
  solo piano music by extending constant harmonic peaks in bands throughout
  frames. This option is implied by profile:a aac\_low.
  Use in conjunction with `-ar` to decrease the samplerate.

- profile
  Sets the encoding profile, possible values:

  - aac\_low
    The default, AAC "Low-complexity" profile. Is the most compatible and produces
    decent quality.

  - mpeg2\_aac\_low
    Equivalent to `-profile:a aac_low -aac_pns 0`. PNS was introduced with the
    MPEG4 specifications.

  - aac\_ltp
    Long term prediction profile, is enabled by and will enable the `aac_ltp`
    option. Introduced in MPEG4.

If this option is unspecified it is set to `aac_low`.

## ac3 and ac3\_fixed

AC-3 audio encoders.

These encoders implement part of ATSC A/52:2010 and ETSI TS 102 366.

The *ac3* encoder uses floating-point math, while the *ac3\_fixed*
encoder only uses fixed-point integer math. This does not mean that one is
always faster, just that one or the other may be better suited to a
particular system. The *ac3\_fixed* encoder is not the default codec for
any of the output formats, so it must be specified explicitly using the option
`-acodec ac3_fixed` in order to use it.

### AC-3 Metadata

The AC-3 metadata options are used to set parameters that describe the audio,
but in most cases do not affect the audio encoding itself. Some of the options
do directly affect or influence the decoding and playback of the resulting
bitstream, while others are just for informational purposes. A few of the
options will add bits to the output stream that could otherwise be used for
audio data, and will thus affect the quality of the output. Those will be
indicated accordingly with a note in the option list below.

These parameters are described in detail in several publicly-available
documents.

- [A/52:2010 - Digital Audio Compression (AC-3) (E-AC-3) Standard](http://www.atsc.org/cms/standards/a_52-2010.pdf)
- [A/54 - Guide to the Use of the ATSC Digital Television Standard](http://www.atsc.org/cms/standards/a_54a_with_corr_1.pdf)
- [Dolby Metadata Guide](http://www.dolby.com/uploadedFiles/zz-_Shared_Assets/English_PDFs/Professional/18_Metadata.Guide.pdf)
- [Dolby Digital Professional Encoding Guidelines](http://www.dolby.com/uploadedFiles/zz-_Shared_Assets/English_PDFs/Professional/46_DDEncodingGuidelines.pdf)

#### Metadata Control Options

- -per\_frame\_metadata *boolean*
  Allow Per-Frame Metadata. Specifies if the encoder should check for changing
  metadata for each frame.
  - 0
    The metadata values set at initialization will be used for every frame in the
    stream. (default)
  - 1
    Metadata values can be changed before encoding each frame.

#### Downmix Levels

- -center\_mixlev *level*
  Center Mix Level. The amount of gain the decoder should apply to the center
  channel when downmixing to stereo. This field will only be written to the
  bitstream if a center channel is present. The value is specified as a scale
  factor. There are 3 valid values:
  - 0.707
    Apply -3dB gain
  - 0.595
    Apply -4.5dB gain (default)
  - 0.500
    Apply -6dB gain

- -surround\_mixlev *level*
  Surround Mix Level. The amount of gain the decoder should apply to the surround
  channel(s) when downmixing to stereo. This field will only be written to the
  bitstream if one or more surround channels are present. The value is specified
  as a scale factor.  There are 3 valid values:
  - 0.707
    Apply -3dB gain
  - 0.500
    Apply -6dB gain (default)
  - 0.000
    Silence Surround Channel(s)

#### Audio Production Information

Audio Production Information is optional information describing the mixing
environment.  Either none or both of the fields are written to the bitstream.

- -mixing\_level *number*
  Mixing Level. Specifies peak sound pressure level (SPL) in the production
  environment when the mix was mastered. Valid values are 80 to 111, or -1 for
  unknown or not indicated. The default value is -1, but that value cannot be
  used if the Audio Production Information is written to the bitstream. Therefore,
  if the `room_type` option is not the default value, the `mixing_level`
  option must not be -1.

- -room\_type *type*
  Room Type. Describes the equalization used during the final mixing session at
  the studio or on the dubbing stage. A large room is a dubbing stage with the
  industry standard X-curve equalization; a small room has flat equalization.
  This field will not be written to the bitstream if both the `mixing_level`
  option and the `room_type` option have the default values.
  - 0
  - notindicated
    Not Indicated (default)
  - 1
  - large
    Large Room
  - 2
  - small
    Small Room

#### Other Metadata Options

- -copyright *boolean*
  Copyright Indicator. Specifies whether a copyright exists for this audio.
  - 0
  - off
    No Copyright Exists (default)
  - 1
  - on
    Copyright Exists

- -dialnorm *value*
  Dialogue Normalization. Indicates how far the average dialogue level of the
  program is below digital 100% full scale (0 dBFS). This parameter determines a
  level shift during audio reproduction that sets the average volume of the
  dialogue to a preset level. The goal is to match volume level between program
  sources. A value of -31dB will result in no volume level change, relative to
  the source volume, during audio reproduction. Valid values are whole numbers in
  the range -31 to -1, with -31 being the default.

- -dsur\_mode *mode*
  Dolby Surround Mode. Specifies whether the stereo signal uses Dolby Surround
  (Pro Logic). This field will only be written to the bitstream if the audio
  stream is stereo. Using this option does **NOT** mean the encoder will actually
  apply Dolby Surround processing.
  - 0
  - notindicated
    Not Indicated (default)
  - 1
  - off
    Not Dolby Surround Encoded
  - 2
  - on
    Dolby Surround Encoded

- -original *boolean*
  Original Bit Stream Indicator. Specifies whether this audio is from the
  original source and not a copy.
  - 0
  - off
    Not Original Source
  - 1
  - on
    Original Source (default)

### Extended Bitstream Information

The extended bitstream options are part of the Alternate Bit Stream Syntax as
specified in Annex D of the A/52:2010 standard. It is grouped into 2 parts.
If any one parameter in a group is specified, all values in that group will be
written to the bitstream.  Default values are used for those that are written
but have not been specified.  If the mixing levels are written, the decoder
will use these values instead of the ones specified in the `center_mixlev`
and `surround_mixlev` options if it supports the Alternate Bit Stream
Syntax.

#### Extended Bitstream Information - Part 1

- -dmix\_mode *mode*
  Preferred Stereo Downmix Mode. Allows the user to select either Lt/Rt
  (Dolby Surround) or Lo/Ro (normal stereo) as the preferred stereo downmix mode.
  - 0
  - notindicated
    Not Indicated (default)
  - 1
  - ltrt
    Lt/Rt Downmix Preferred
  - 2
  - loro
    Lo/Ro Downmix Preferred

- -ltrt\_cmixlev *level*
  Lt/Rt Center Mix Level. The amount of gain the decoder should apply to the
  center channel when downmixing to stereo in Lt/Rt mode.
  - 1.414
    Apply +3dB gain
  - 1.189
    Apply +1.5dB gain
  - 1.000
    Apply 0dB gain
  - 0.841
    Apply -1.5dB gain
  - 0.707
    Apply -3.0dB gain
  - 0.595
    Apply -4.5dB gain (default)
  - 0.500
    Apply -6.0dB gain
  - 0.000
    Silence Center Channel

- -ltrt\_surmixlev *level*
  Lt/Rt Surround Mix Level. The amount of gain the decoder should apply to the
  surround channel(s) when downmixing to stereo in Lt/Rt mode.
  - 0.841
    Apply -1.5dB gain
  - 0.707
    Apply -3.0dB gain
  - 0.595
    Apply -4.5dB gain
  - 0.500
    Apply -6.0dB gain (default)
  - 0.000
    Silence Surround Channel(s)

- -loro\_cmixlev *level*
  Lo/Ro Center Mix Level. The amount of gain the decoder should apply to the
  center channel when downmixing to stereo in Lo/Ro mode.
  - 1.414
    Apply +3dB gain
  - 1.189
    Apply +1.5dB gain
  - 1.000
    Apply 0dB gain
  - 0.841
    Apply -1.5dB gain
  - 0.707
    Apply -3.0dB gain
  - 0.595
    Apply -4.5dB gain (default)
  - 0.500
    Apply -6.0dB gain
  - 0.000
    Silence Center Channel

- -loro\_surmixlev *level*
  Lo/Ro Surround Mix Level. The amount of gain the decoder should apply to the
  surround channel(s) when downmixing to stereo in Lo/Ro mode.
  - 0.841
    Apply -1.5dB gain
  - 0.707
    Apply -3.0dB gain
  - 0.595
    Apply -4.5dB gain
  - 0.500
    Apply -6.0dB gain (default)
  - 0.000
    Silence Surround Channel(s)

#### Extended Bitstream Information - Part 2

- -dsurex\_mode *mode*
  Dolby Surround EX Mode. Indicates whether the stream uses Dolby Surround EX
  (7.1 matrixed to 5.1). Using this option does **NOT** mean the encoder will actually
  apply Dolby Surround EX processing.
  - 0
  - notindicated
    Not Indicated (default)
  - 1
  - on
    Dolby Surround EX Off
  - 2
  - off
    Dolby Surround EX On

- -dheadphone\_mode *mode*
  Dolby Headphone Mode. Indicates whether the stream uses Dolby Headphone
  encoding (multi-channel matrixed to 2.0 for use with headphones). Using this
  option does **NOT** mean the encoder will actually apply Dolby Headphone
  processing.
  - 0
  - notindicated
    Not Indicated (default)
  - 1
  - on
    Dolby Headphone Off
  - 2
  - off
    Dolby Headphone On

- -ad\_conv\_type *type*
  A/D Converter Type. Indicates whether the audio has passed through HDCD A/D
  conversion.
  - 0
  - standard
    Standard A/D Converter (default)
  - 1
  - hdcd
    HDCD A/D Converter

### Other AC-3 Encoding Options

- -stereo\_rematrixing *boolean*
  Stereo Rematrixing. Enables/Disables use of rematrixing for stereo input. This
  is an optional AC-3 feature that increases quality by selectively encoding
  the left/right channels as mid/side. This option is enabled by default, and it
  is highly recommended that it be left as enabled except for testing purposes.

- cutoff *frequency*
  Set lowpass cutoff frequency. If unspecified, the encoder selects a default
  determined by various other encoding parameters.

### Floating-Point-Only AC-3 Encoding Options

These options are only valid for the floating-point encoder and do not exist
for the fixed-point encoder due to the corresponding features not being
implemented in fixed-point.

- -channel\_coupling *boolean*
  Enables/Disables use of channel coupling, which is an optional AC-3 feature
  that increases quality by combining high frequency information from multiple
  channels into a single channel. The per-channel high frequency information is
  sent with less accuracy in both the frequency and time domains. This allows
  more bits to be used for lower frequencies while preserving enough information
  to reconstruct the high frequencies. This option is enabled by default for the
  floating-point encoder and should generally be left as enabled except for
  testing purposes or to increase encoding speed.
  - -1
  - auto
    Selected by Encoder (default)
  - 0
  - off
    Disable Channel Coupling
  - 1
  - on
    Enable Channel Coupling

- -cpl\_start\_band *number*
  Coupling Start Band. Sets the channel coupling start band, from 1 to 15. If a
  value higher than the bandwidth is used, it will be reduced to 1 less than the
  coupling end band. If *auto* is used, the start band will be determined by
  the encoder based on the bit rate, sample rate, and channel layout. This option
  has no effect if channel coupling is disabled.
  - -1
  - auto
    Selected by Encoder (default)

<a id="flac"></a>

## flac

FLAC (Free Lossless Audio Codec) Encoder

### Options

The following options are supported by FFmpeg's flac encoder.

- compression\_level
  Sets the compression level, which chooses defaults for many other options
  if they are not set explicitly. Valid values are from 0 to 12, 5 is the
  default.

- frame\_size
  Sets the size of the frames in samples per channel.

- lpc\_coeff\_precision
  Sets the LPC coefficient precision, valid values are from 1 to 15, 15 is the
  default.

- lpc\_type
  Sets the first stage LPC algorithm
  - none
    LPC is not used

  - fixed
    fixed LPC coefficients

  - levinson

  - cholesky

- lpc\_passes
  Number of passes to use for Cholesky factorization during LPC analysis

- min\_partition\_order
  The minimum partition order

- max\_partition\_order
  The maximum partition order

- prediction\_order\_method
  - estimation
  - 2level
  - 4level
  - 8level
  - search
    Bruteforce search
  - log

- ch\_mode
  Channel mode
  - auto
    The mode is chosen automatically for each frame
  - indep
    Channels are independently coded
  - left\_side
  - right\_side
  - mid\_side

- exact\_rice\_parameters
  Chooses if rice parameters are calculated exactly or approximately.
  if set to 1 then they are chosen exactly, which slows the code down slightly and
  improves compression slightly.

- multi\_dim\_quant
  Multi Dimensional Quantization. If set to 1 then a 2nd stage LPC algorithm is
  applied after the first stage to finetune the coefficients. This is quite slow
  and slightly improves compression.

## g723\_1

ITU-T G.723.1 encoder, 6.3 kbit/s only.

### Options

- highpass *boolean*
  Remove the DC component of the input with a high-pass filter. Enabled by
  default; disable it for input that is already filtered.

<a id="opusenc"></a>

## opus

Opus encoder.

This is a native FFmpeg encoder for the Opus format. Currently, it's in development and
only implements the CELT part of the codec. Its quality is usually worse and at best
is equal to the libopus encoder.

### Options

- b
  Set bit rate in bits/s. If unspecified it uses the number of channels and the layout
  to make a good guess.

- opus\_delay
  Sets the maximum delay in milliseconds. Lower delays than 20ms will very quickly
  decrease quality.

<a id="libfdk-aac-enc"></a>

## libfdk\_aac

libfdk-aac AAC (Advanced Audio Coding) encoder wrapper.

The libfdk-aac library is based on the Fraunhofer FDK AAC code from
the Android project.

Requires the presence of the libfdk-aac headers and library during
configuration. You need to explicitly configure the build with
`--enable-libfdk-aac`. The library is also incompatible with GPL,
so if you allow the use of GPL, you should configure with
`--enable-gpl --enable-nonfree --enable-libfdk-aac`.

This encoder has support for the AAC-HE profiles.

VBR encoding, enabled through the `vbr` or `flags
+qscale` options, is experimental and only works with some
combinations of parameters.

Support for encoding 7.1 audio is only available with libfdk-aac 0.1.3 or
higher.

For more information see the fdk-aac project at
<http://sourceforge.net/p/opencore-amr/fdk-aac/>.

### Options

The following options are mapped on the shared FFmpeg codec options.

- b
  Set bit rate in bits/s. If the bitrate is not explicitly specified, it
  is automatically set to a suitable value depending on the selected
  profile.

In case VBR mode is enabled the option is ignored.

- ar
  Set audio sampling rate (in Hz).

- channels
  Set the number of audio channels.

- flags +qscale
  Enable fixed quality, VBR (Variable Bit Rate) mode.
  Note that VBR is implicitly enabled when the `vbr` value is
  positive.

- cutoff
  Set cutoff frequency. If not specified (or explicitly set to 0) it
  will use a value automatically computed by the library. Default value
  is 0.

- profile
  Set audio profile.

The following profiles are recognized:

- aac\_low
  Low Complexity AAC (LC)

- aac\_he
  High Efficiency AAC (HE-AAC)

- aac\_he\_v2
  High Efficiency AAC version 2 (HE-AACv2)

- aac\_ld
  Low Delay AAC (LD)

- aac\_eld
  Enhanced Low Delay AAC (ELD)

If not specified it is set to `aac_low`.

The following are private options of the libfdk\_aac encoder.

- afterburner
  Enable afterburner feature if set to 1, disabled if set to 0. This
  improves the quality but also the required processing power.

Default value is 1.

- eld\_sbr
  Enable SBR (Spectral Band Replication) for ELD if set to 1, disabled
  if set to 0.

Default value is 0.

- eld\_v2
  Enable ELDv2 (LD-MPS extension for ELD stereo signals) for ELDv2 if set to 1,
  disabled if set to 0.

Note that option is available when fdk-aac version (AACENCODER\_LIB\_VL0.AACENCODER\_LIB\_VL1.AACENCODER\_LIB\_VL2) > (4.0.0).

Default value is 0.

- signaling
  Set SBR/PS signaling style.

It can assume one of the following values:

- default
  choose signaling implicitly (explicit hierarchical by default,
  implicit if global header is disabled)

- implicit
  implicit backwards compatible signaling

- explicit\_sbr
  explicit SBR, implicit PS signaling

- explicit\_hierarchical
  explicit hierarchical signaling

Default value is `default`.

- latm
  Output LATM/LOAS encapsulated data if set to 1, disabled if set to 0.

Default value is 0.

- header\_period
  Set StreamMuxConfig and PCE repetition period (in frames) for sending
  in-band configuration buffers within LATM/LOAS transport layer.

Must be a 16-bits non-negative integer.

Default value is 0.

- vbr
  Set VBR mode, from 1 to 5. 1 is lowest quality (though still pretty
  good) and 5 is highest quality. A value of 0 will disable VBR, and CBR
  (Constant Bit Rate) is enabled.

Currently only the `aac_low` profile supports VBR encoding.

VBR modes 1-5 correspond to roughly the following average bit rates:

- 1
  32 kbps/channel
- 2
  40 kbps/channel
- 3
  48-56 kbps/channel
- 4
  64 kbps/channel
- 5
  about 80-96 kbps/channel

Default value is 0.

- frame\_length
  Set the audio frame length in samples. Default value is the internal
  default of the library. Refer to the library's documentation for information
  about supported values.

### Examples

-

Use `ffmpeg` to convert an audio file to VBR AAC in an M4A (MP4)
container:

```text
ffmpeg -i input.wav -codec:a libfdk_aac -vbr 3 output.m4a
```

-

Use `ffmpeg` to convert an audio file to CBR 64k kbps AAC, using the
High-Efficiency AAC profile:

```text
ffmpeg -i input.wav -c:a libfdk_aac -profile:a aac_he -b:a 64k output.m4a
```

## libfdk-xhe-aac

libfdk-xhe-aac (Extended High-Efficiency Advanced Audio Coding) encoder wrapper.

The libfdk-xhe-aac library is based on the Fraunhofer FDK Extended High
Efficiency AAC Encoder Software code from the Android project.

Requires the presence of the libfdk-xhe-aac headers and library during
configuration. You need to explicitly configure the build with
`--enable-libfdk-xhe-aac`. The library is also incompatible with GPL,
so if you allow the use of GPL, you should configure with
`--enable-gpl --enable-nonfree --enable-libfdk-xhe-aac`.

### Options

The following are private options of the libfdk\_xhe\_aac encoder.

- vbr
  Set VBR mode, from 0 to 6. 0 is lowest quality and 6 is highest quality.
  A value of -1 will disable VBR, and CBR (Constant Bit Rate) is enabled.

If not set, the default is CBR.

- live\_loudness\_level
  Set the expected loudness level of the stream, between -31 and -10
  dB LUFS. Defaults to -24 dB LUFS if not set.

- rap\_length
  The duration between encoded Random Access Points in the bitstream.

- stream\_id
  A unique ID of the encoded stream within an adaptation set. The ID
  is embedded into the encoded bitstream.

If not set, the encoder tries to generate a hopefully unique ID for
the stream.

In order to do two pass encoding (where the first pass measures the
loudness of the stream, and the second pass uses that information
for accurately preserving the dynamics of the stream), invoke ffmpeg
e.g. like this:

```text
ffmpeg -i input.wav -c:a libfdk_xhe_aac -pass 1 -f null -
ffmpeg -i input.wav -c:a libfdk_xhe_aac -pass 2 out.m4a
```

Doing two pass encoding is the recommended way to use the libfdk\_xhe\_aac
encoder.

<a id="liblc3-enc"></a>

## liblc3

liblc3 LC3 (Low Complexity Communication Codec) encoder wrapper.

Requires the presence of the liblc3 headers and library during configuration.
You need to explicitly configure the build with `--enable-liblc3`.

This encoder has support for the Bluetooth SIG LC3 codec for the LE Audio
protocol, and the following features of LC3plus:
------------------------------------------------

## Frame duration of 2.5 and 5ms.

High-Resolution mode, 48 KHz, and 96 kHz sampling rates.

For more information see the liblc3 project at
<https://github.com/google/liblc3>.

### Options

The following options are mapped on the shared FFmpeg codec options.

- b *bitrate*
  Set the bit rate in bits/s. This will determine the fixed size of the encoded
  frames, for a selected frame duration.

- ar *frequency*
  Set the audio sampling rate (in Hz).

- channels
  Set the number of audio channels.

- frame\_duration
  Set the audio frame duration in milliseconds. Default value is 10ms.
  Allowed frame durations are 2.5ms, 5ms, 7.5ms and 10ms.
  LC3 (Bluetooth LE Audio), allows 7.5ms and 10ms; and LC3plus 2.5ms, 5ms
  and 10ms.

The 10ms frame duration is available in LC3 and LC3 plus standard.
In this mode, the produced bitstream can be referenced either as LC3 or LC3plus.

- high\_resolution *boolean*
  Enable the high-resolution mode if set to 1. The high-resolution mode is
  available with all LC3plus frame durations and for a sampling rate of 48 KHz,
  and 96 KHz.

The encoder automatically turns off this mode at lower sampling rates and
activates it at 96 KHz.

This mode should be preferred at high bitrates. In this mode, the audio
bandwidth is always up to the Nyquist frequency, compared to LC3 at 48 KHz,
which limits the bandwidth to 20 KHz.

<a id="libmp3lame"></a>

## libmp3lame

LAME (Lame Ain't an MP3 Encoder) MP3 encoder wrapper.

Requires the presence of the libmp3lame headers and library during
configuration. You need to explicitly configure the build with
`--enable-libmp3lame`.

See libshine for a fixed-point MP3 encoder, although with a
lower quality.

### Options

The following options are supported by the libmp3lame wrapper. The
`lame`-equivalent of the options are listed in parentheses.

- b (*-b*)
  Set bitrate expressed in bits/s for CBR or ABR. LAME `bitrate` is
  expressed in kilobits/s.

- q (*-V*)
  Set constant quality setting for VBR. This option is valid only
  using the `ffmpeg` command-line tool. For library interface
  users, use `global_quality`.

- compression\_level (*-q*)
  Set algorithm quality. Valid arguments are integers in the 0-9 range,
  with 0 meaning highest quality but slowest, and 9 meaning fastest
  while producing the worst quality.

- cutoff (*--lowpass*)
  Set lowpass cutoff frequency. If unspecified, the encoder dynamically
  adjusts the cutoff.

- strict (*--strictly-enforce-ISO*)
  Enable LAME's strict ISO buffer constraints when set to `strict` or
  `very`. Other values leave LAME's default buffer constraints unchanged.
  This can improve compatibility with some decoders, at the cost of reduced
  bit reservoir usage.

- reservoir
  Enable use of bit reservoir when set to 1. Default value is 1. LAME
  has this enabled by default, but can be overridden by use
  `--nores` option.

- joint\_stereo (*-m j*)
  Enable the encoder to use (on a frame by frame basis) either L/R
  stereo or mid/side stereo. Default value is 1.

- abr (*--abr*)
  Enable the encoder to use ABR when set to 1. The `lame`
  `--abr` sets the target bitrate, while this options only
  tells FFmpeg to use ABR still relies on `b` to set bitrate.

- copyright (*-c*)
  Set MPEG audio copyright flag when set to 1. The default value is 0
  (disabled).

- original (*-o*)
  Set MPEG audio original flag when set to 1. The default value is 1
  (enabled).

## libopencore-amrnb

OpenCORE Adaptive Multi-Rate Narrowband encoder.

Requires the presence of the libopencore-amrnb headers and library during
configuration. You need to explicitly configure the build with
`--enable-libopencore-amrnb --enable-version3`.

This is a mono-only encoder. Officially it only supports 8000Hz sample rate,
but you can override it by setting `strict` to `unofficial` or
lower.

### Options

- b
  Set bitrate in bits per second. Only the following bitrates are supported,
  otherwise libavcodec will round to the nearest valid bitrate.

  - 4750
  - 5150
  - 5900
  - 6700
  - 7400
  - 7950
  - 10200
  - 12200

- dtx
  Allow discontinuous transmission (generate comfort noise) when set to 1. The
  default value is 0 (disabled).

## libopus

libopus Opus Interactive Audio Codec encoder wrapper.

Requires the presence of the libopus headers and library during
configuration. You need to explicitly configure the build with
`--enable-libopus`.

### Option Mapping

Most libopus options are modelled after the `opusenc` utility from
opus-tools. The following is an option mapping chart describing options
supported by the libopus wrapper, and their `opusenc`-equivalent
in parentheses.

- b (*bitrate*)
  Set the bit rate in bits/s.  FFmpeg's `b` option is
  expressed in bits/s, while `opusenc`'s `bitrate` in
  kilobits/s.

- vbr (*vbr*, *hard-cbr*, and *cvbr*)
  Set VBR mode. The FFmpeg `vbr` option has the following
  valid arguments, with the `opusenc` equivalent options
  in parentheses:

  - off (*hard-cbr*)
    Use constant bit rate encoding.

  - on (*vbr*)
    Use variable bit rate encoding (the default).

  - constrained (*cvbr*)
    Use constrained variable bit rate encoding.

- compression\_level (*comp*)
  Set encoding algorithm complexity. Valid options are integers in
  the 0-10 range. 0 gives the fastest encodes but lower quality, while 10
  gives the highest quality but slowest encoding. The default is 10.

- frame\_duration (*framesize*)
  Set maximum frame size, or duration of a frame in milliseconds. The
  argument must be exactly the following: 2.5, 5, 10, 20, 40, 60. Smaller
  frame sizes achieve lower latency but less quality at a given bitrate.
  Sizes greater than 20ms are only interesting at fairly low bitrates.
  The default is 20ms.

- packet\_loss (*expect-loss*)
  Set expected packet loss percentage. The default is 0.

- fec (*n/a*)
  Enable inband forward error correction. `packet_loss` must be non-zero
  to take advantage - frequency of FEC 'side-data' is proportional to expected packet loss.
  Default is disabled.

- application (N.A.)
  Set intended application type. Valid options are listed below:

  - voip
    Favor improved speech intelligibility.
  - audio
    Favor faithfulness to the input (the default).
  - lowdelay
    Restrict to only the lowest delay modes by disabling voice-optimized
    modes.

- cutoff (N.A.)
  Set cutoff bandwidth in Hz. The argument must be exactly one of the
  following: 4000, 6000, 8000, 12000, or 20000, corresponding to
  narrowband, mediumband, wideband, super wideband, and fullband
  respectively. The default is 0 (cutoff disabled). Note that libopus
  forces a wideband cutoff for bitrates < 15 kbps, unless CELT-only
  (`application` set to `lowdelay`) mode is used.

- mapping\_family (*mapping\_family*)
  Set channel mapping family to be used by the encoder. The default value of -1
  uses mapping family 0 for mono and stereo inputs, and mapping family 1
  otherwise. The default also disables the surround masking and LFE bandwidth
  optimizations in libopus, and requires that the input contains 8 channels or
  fewer.

Other values include 0 for mono and stereo, 1 for surround sound with masking
and LFE bandwidth optimizations, and 255 for independent streams with an
unspecified channel layout.

- dtx (N.A.)
  Allow discontinuous transmission when set to 1. The default value is 0
  (disabled).

- apply\_phase\_inv (N.A.) (requires libopus >= 1.2)
  If set to 0, disables the use of phase inversion for intensity stereo,
  improving the quality of mono downmixes, but slightly reducing normal stereo
  quality. The default is 1 (phase inversion enabled).

<a id="libshine"></a>

## libshine

Shine Fixed-Point MP3 encoder wrapper.

Shine is a fixed-point MP3 encoder. It has a far better performance on
platforms without an FPU, e.g. armel CPUs, and some phones and tablets.
However, as it is more targeted on performance than quality, it is not on par
with LAME and other production-grade encoders quality-wise. Also, according to
the project's homepage, this encoder may not be free of bugs as the code was
written a long time ago and the project was dead for at least 5 years.

This encoder only supports stereo and mono input. This is also CBR-only.

The original project (last updated in early 2007) is at
<http://sourceforge.net/projects/libshine-fxp/>. We only support the
updated fork by the Savonet/Liquidsoap project at <https://github.com/savonet/shine>.

Requires the presence of the libshine headers and library during
configuration. You need to explicitly configure the build with
`--enable-libshine`.

See also libmp3lame.

### Options

The following options are supported by the libshine wrapper. The
`shineenc`-equivalent of the options are listed in parentheses.

- b (*-b*)
  Set bitrate expressed in bits/s for CBR. `shineenc` `-b` option
  is expressed in kilobits/s.

- compression\_level (*-Q*)
  Set the quality with shine 4.0 and later: `0` is the fast path without
  the psychoacoustic model, `1` enables the model and is the default.
  Ignored with shine 3.x.

## libtwolame

TwoLAME MP2 encoder wrapper.

Requires the presence of the libtwolame headers and library during
configuration. You need to explicitly configure the build with
`--enable-libtwolame`.

### Options

The following options are supported by the libtwolame wrapper. The
`twolame`-equivalent options follow the FFmpeg ones and are in
parentheses.

- b (*-b*)
  Set bitrate expressed in bits/s for CBR. `twolame` `b`
  option is expressed in kilobits/s. Default value is 128k.

- q (*-V*)
  Set quality for experimental VBR support. Maximum value range is
  from -50 to 50, useful range is from -10 to 10. The higher the
  value, the better the quality. This option is valid only using the
  `ffmpeg` command-line tool. For library interface users,
  use `global_quality`.

- mode (*--mode*)
  Set the mode of the resulting audio. Possible values:

  - auto
    Choose mode automatically based on the input. This is the default.
  - stereo
    Stereo
  - joint\_stereo
    Joint stereo
  - dual\_channel
    Dual channel
  - mono
    Mono

- psymodel (*--psyc-mode*)
  Set psychoacoustic model to use in encoding. The argument must be
  an integer between -1 and 4, inclusive. The higher the value, the
  better the quality. The default value is 3.

- energy\_levels (*--energy*)
  Enable energy levels extensions when set to 1. The default value is
  0 (disabled).

- error\_protection (*--protect*)
  Enable CRC error protection when set to 1. The default value is 0
  (disabled).

- copyright (*--copyright*)
  Set MPEG audio copyright flag when set to 1. The default value is 0
  (disabled).

- original (*--original*)
  Set MPEG audio original flag when set to 1. The default value is 0
  (disabled).

## libvo-amrwbenc

VisualOn Adaptive Multi-Rate Wideband encoder.

Requires the presence of the libvo-amrwbenc headers and library during
configuration. You need to explicitly configure the build with
`--enable-libvo-amrwbenc --enable-version3`.

This is a mono-only encoder. Officially it only supports 16000Hz sample
rate, but you can override it by setting `strict` to
`unofficial` or lower.

### Options

- b
  Set bitrate in bits/s. Only the following bitrates are supported, otherwise
  libavcodec will round to the nearest valid bitrate.

  - 6600
  - 8850
  - 12650
  - 14250
  - 15850
  - 18250
  - 19850
  - 23050
  - 23850

- dtx
  Allow discontinuous transmission (generate comfort noise) when set to 1. The
  default value is 0 (disabled).

## libvorbis

libvorbis encoder wrapper.

Requires the presence of the libvorbisenc headers and library during
configuration. You need to explicitly configure the build with
`--enable-libvorbis`.

### Options

The following options are supported by the libvorbis wrapper. The
`oggenc`-equivalent of the options are listed in parentheses.

To get a more accurate and extensive documentation of the libvorbis
options, consult the libvorbisenc's and `oggenc`'s documentations.
See <http://xiph.org/vorbis/>,
<http://wiki.xiph.org/Vorbis-tools>, and oggenc(1).

- b (*-b*)
  Set bitrate expressed in bits/s for ABR. `oggenc` `-b` is
  expressed in kilobits/s.

- q (*-q*)
  Set constant quality setting for VBR. The value should be a float
  number in the range of -1.0 to 10.0. The higher the value, the better
  the quality. The default value is `3.0`.

This option is valid only using the `ffmpeg` command-line tool.
For library interface users, use `global_quality`.

- cutoff (*--advanced-encode-option lowpass\_frequency=N*)
  Set cutoff bandwidth in Hz, a value of 0 disables cutoff. `oggenc`'s
  related option is expressed in kHz. The default value is `0` (cutoff
  disabled).

- minrate (*-m*)
  Set minimum bitrate expressed in bits/s. `oggenc` `-m` is
  expressed in kilobits/s.

- maxrate (*-M*)
  Set maximum bitrate expressed in bits/s. `oggenc` `-M` is
  expressed in kilobits/s. This only has effect on ABR mode.

- iblock (*--advanced-encode-option impulse\_noisetune=N*)
  Set noise floor bias for impulse blocks. The value is a float number from
  -15.0 to 0.0. A negative bias instructs the encoder to pay special attention
  to the crispness of transients in the encoded audio. The tradeoff for better
  transient response is a higher bitrate.

<a id="mjpegenc"></a>

## mjpeg

Motion JPEG encoder.

### Options

- huffman
  Set the huffman encoding strategy. Possible values:

  - default
    Use the default huffman tables. This is the default strategy.

  - optimal
    Compute and use optimal huffman tables.

- intra\_dc\_precision *integer*
  Set the precision of the DC coefficient minus 8. Valid range is 0 to 3.
  Higher values quantize DC more finely as the DC entry of the written
  quantization table is 8 >> *intra\_dc\_precision* so 3 gives a DC
  quantizer of 1. Default is 0 which keeps the previous fixed DC
  quantizer of 8.

Combined with `-q:v 1` and an `intra_matrix` of all 8s,
a value of 3 produces a quantization table of all ones.

<a id="wavpackenc"></a>

## wavpack

WavPack lossless audio encoder.

### Options

The equivalent options for `wavpack` command line utility are listed in
parentheses.

#### Shared options

The following shared options are effective for this encoder. Only special notes
about this particular encoder will be documented here. For the general meaning
of the options, see codec-options.

- frame\_size (*--blocksize*)
  For this encoder, the range for this option is between 128 and 131072. Default
  is automatically decided based on sample rate and number of channel.

For the complete formula of calculating default, see
`libavcodec/wavpackenc.c`.

- compression\_level (*-f*, *-h*, *-hh*, and *-x*)

#### Private options

- joint\_stereo (*-j*)
  Set whether to enable joint stereo. Valid values are:

  - on (*1*)
    Force mid/side audio encoding.
  - off (*0*)
    Force left/right audio encoding.
  - auto
    Let the encoder decide automatically.

- optimize\_mono
  Set whether to enable optimization for mono. This option is only effective for
  non-mono streams. Available values:

  - on
    enabled
  - off
    disabled

# Video Encoders

A description of some of the currently available video encoders
follows.

## a64\_multi, a64\_multi5

A64 / Commodore 64 multicolor charset encoder. `a64_multi5` is extended with 5th color (colram).

## Cinepak

Cinepak aka CVID encoder.
Compatible with Windows 3.1 and vintage MacOS.

### Options

- g *integer*
  Keyframe interval.
  A keyframe is inserted at least every `-g` frames, sometimes sooner.

- q:v *integer*
  Quality factor. Lower is better. Higher gives lower bitrate.
  The following table lists bitrates when encoding akiyo\_cif.y4m for various values of `-q:v` with `-g 100`:

  - `-q:v 1` 1918 kb/s
  - `-q:v 2` 1735 kb/s
  - `-q:v 4` 1500 kb/s
  - `-q:v 10` 1041 kb/s
  - `-q:v 20` 826 kb/s
  - `-q:v 40` 553 kb/s
  - `-q:v 100` 394 kb/s
  - `-q:v 200` 312 kb/s
  - `-q:v 400` 266 kb/s
  - `-q:v 1000` 237 kb/s

- max\_extra\_cb\_iterations *integer*
  Max extra codebook recalculation passes, more is better and slower.

- skip\_empty\_cb *boolean*
  Avoid wasting bytes, ignore vintage MacOS decoder.

- max\_strips *integer*

- min\_strips *integer*
  The minimum and maximum number of strips to use.
  Wider range sometimes improves quality.
  More strips is generally better quality but costs more bits.
  Fewer strips tend to yield more keyframes.
  Vintage compatible is 1..3.

- strip\_number\_adaptivity *integer*
  How much number of strips is allowed to change between frames.
  Higher is better but slower.

<a id="ffv1"></a>

## ffv1

FFv1 Encoder

### Options

The following options are supported by FFmpeg's FFv1 encoder.

- context
  Sets the context size, 0 (default) is small, 1 is big, 2 is minimal.
  The minimal context set compresses better when coding many slices, as each
  slice has too little data for larger context sets to adapt to.

- coder
  Set the coder,
  - rice
    Golomb rice coder
  - range\_def
    Range coder with default table
  - range\_tab
    Range coder with custom table

- slicecrc
  -1 (default, automatic), 1 use crc with zero initial and final state, 2 use crc with non zero initial and final state

- qtable
  - default
    default, automatic
  - 8bit
    use 8bit default
  - greater8bit
    use >8bit default

- remap\_optimizer
  0 - 5, default 3, how much effort the encoder puts into optimizing the remap table.

## GIF

GIF image/animation encoder.

### Options

- gifflags *integer*
  Sets the flags used for GIF encoding.

  - offsetting
    Enables picture offsetting.

Default is enabled.

- transdiff
  Enables transparency detection between frames.

Default is enabled.

- gifimage *integer*
  Enables encoding one full GIF image per frame, rather than an animated GIF.

Default value is `0`.

- global\_palette *integer*
  Writes a palette to the global GIF header where feasible.

If disabled, every frame will always have a palette written, even if there
is a global palette supplied.

Default value is `1`.

## Hap

Vidvox Hap video encoder.

### Options

- format *integer*
  Specifies the Hap format to encode.

  - hap
  - hap\_alpha
  - hap\_q

Default value is `hap`.

- chunks *integer*
  Specifies the number of chunks to split frames into, between 1 and 64. This
  permits multithreaded decoding of large frames, potentially at the cost of
  data-rate. The encoder may modify this value to divide frames evenly.

Default value is *1*.

- compressor *integer*
  Specifies the second-stage compressor to use. If set to `none`,
  `chunks` will be limited to 1, as chunked uncompressed frames offer no
  benefit.

  - none
  - snappy

Default value is `snappy`.

## jpeg2000

The native jpeg 2000 encoder is lossy by default, the `-q:v`
option can be used to set the encoding quality. Lossless encoding
can be selected with `-pred 1`.

### Options

- format *integer*
  Can be set to either `j2k` or `jp2` (the default) that
  makes it possible to store non-rgb pix\_fmts.

- tile\_width *integer*
  Sets tile width. Range is 1 to 1073741824. Default is 256.

- tile\_height *integer*
  Sets tile height. Range is 1 to 1073741824. Default is 256.

- pred *integer*
  Allows setting the discrete wavelet transform (DWT) type
  - dwt97int (Lossy)
  - dwt53 (Lossless)
    Default is `dwt97int`

- sop *boolean*
  Enable this to add SOP marker at the start of each packet. Disabled by default.

- eph *boolean*
  Enable this to add EPH marker at the end of each packet header. Disabled by default.

- prog *integer*
  Sets the progression order to be used by the encoder.
  Possible values are:
  - lrcp
  - rlcp
  - rpcl
  - pcrl
  - cprl
    Set to `lrcp` by default.

- layer\_rates *string*
  By default, when this option is not used, compression is done using the quality metric.
  This option allows for compression using compression ratio. The compression ratio for each
  level could be specified. The compression ratio of a layer `l` species the what ratio of
  total file size is contained in the first `l` layers.

Example usage:

```text
ffmpeg -i input.bmp -c:v jpeg2000 -layer_rates "100,10,1" output.j2k
```

This would compress the image to contain 3 layers, where the data contained in the
first layer would be compressed by 1000 times, compressed by 100 in the first two layers,
and shall contain all data while using all 3 layers.

## librav1e

rav1e AV1 encoder wrapper.

Requires the presence of the rav1e headers and library during configuration.
You need to explicitly configure the build with `--enable-librav1e`.

### Options

- qmax
  Sets the maximum quantizer to use when using bitrate mode.

- qmin
  Sets the minimum quantizer to use when using bitrate mode.

- qp
  Uses quantizer mode to encode at the given quantizer (0-255).

- speed
  Selects the speed preset (0-10) to encode with.

- tiles
  Selects how many tiles to encode with.

- tile-rows
  Selects how many rows of tiles to encode with.

- tile-columns
  Selects how many columns of tiles to encode with.

- rav1e-params
  Set rav1e options using a list of *key*=*value* pairs separated
  by ":". See `rav1e --help` for a list of options.

For example to specify librav1e encoding options with `-rav1e-params`:

```text
ffmpeg -i input -c:v librav1e -b:v 500K -rav1e-params speed=5:low_latency=true output.mp4
```

## libaom-av1

libaom AV1 encoder wrapper.

Requires the presence of the libaom headers and library during
configuration.  You need to explicitly configure the build with
`--enable-libaom`.

### Options

The wrapper supports the following standard libavcodec options:

- b
  Set bitrate target in bits/second.  By default this will use
  variable-bitrate mode.  If `maxrate` and `minrate` are
  also set to the same value then it will use constant-bitrate mode,
  otherwise if `crf` is set as well then it will use
  constrained-quality mode.

- g keyint\_min
  Set key frame placement.  The GOP size sets the maximum distance between
  key frames; if zero the output stream will be intra-only.  The minimum
  distance is ignored unless it is the same as the GOP size, in which case
  key frames will always appear at a fixed interval.  Not set by default,
  so without this option the library has completely free choice about
  where to place key frames.

- qmin qmax
  Set minimum/maximum quantisation values.  Valid range is from 0 to 63
  (warning: this does not match the quantiser values actually used by AV1

- divide by four to map real quantiser values to this range).  Defaults
  to min/max (no constraint).

- minrate maxrate bufsize rc\_init\_occupancy
  Set rate control buffering parameters.  Not used if not set - defaults
  to unconstrained variable bitrate.

- threads
  Set the number of threads to use while encoding.  This may require the
  `tiles` or `row-mt` options to also be set to actually
  use the specified number of threads fully. Defaults to the number of
  hardware threads supported by the host machine.

- profile
  Set the encoding profile.  Defaults to using the profile which matches
  the bit depth and chroma subsampling of the input.

The wrapper also has some specific options:

- cpu-used
  Set the quality/encoding speed tradeoff.  Valid range is from 0 to 8,
  higher numbers indicating greater speed and lower quality.  The default
  value is 1, which will be slow and high quality.

- auto-alt-ref
  Enable use of alternate reference frames.  Defaults to the internal
  default of the library.

- arnr-max-frames (*frames*)
  Set altref noise reduction max frame count. Default is -1.

- arnr-strength (*strength*)
  Set altref noise reduction filter strength. Range is -1 to 6. Default is -1.

- aq-mode (*aq-mode*)
  Set adaptive quantization mode. Possible values:

  - none (*0*)
    Disabled.

  - variance (*1*)
    Variance-based.

  - complexity (*2*)
    Complexity-based.

  - cyclic (*3*)
    Cyclic refresh.

- tune (*tune*)
  Set the distortion metric the encoder is tuned with. Default is `psnr`.

  - psnr (*0*)

  - ssim (*1*)

- lag-in-frames
  Set the maximum number of frames which the encoder may keep in flight
  at any one time for lookahead purposes.  Defaults to the internal
  default of the library.

- error-resilience
  Enable error resilience features:
  - default
    Improve resilience against losses of whole frames.
    Not enabled by default.

- crf
  Set the quality/size tradeoff for constant-quality (no bitrate target)
  and constrained-quality (with maximum bitrate target) modes. Valid
  range is 0 to 63, higher numbers indicating lower quality and smaller
  output size.  Only used if set; by default only the bitrate target is
  used.

- static-thresh
  Set a change threshold on blocks below which they will be skipped by
  the encoder.  Defined in arbitrary units as a nonnegative integer,
  defaulting to zero (no blocks are skipped).

- drop-threshold
  Set a threshold for dropping frames when close to rate control bounds.
  Defined as a percentage of the target buffer - when the rate control
  buffer falls below this percentage, frames will be dropped until it
  has refilled above the threshold.  Defaults to zero (no frames are
  dropped).

- denoise-noise-level (*level*)
  Amount of noise to be removed for grain synthesis. Grain synthesis is disabled if
  this option is not set or set to 0.

- denoise-block-size (*pixels*)
  Block size used for denoising for grain synthesis. If not set, AV1 codec
  uses the default value of 32.

- undershoot-pct (*pct*)
  Set datarate undershoot (min) percentage of the target bitrate. Range is -1 to 100.
  Default is -1.

- overshoot-pct (*pct*)
  Set datarate overshoot (max) percentage of the target bitrate. Range is -1 to 1000.
  Default is -1.

- minsection-pct (*pct*)
  Minimum percentage variation of the GOP bitrate from the target bitrate. If minsection-pct
  is not set, the libaomenc wrapper computes it as follows: `(minrate * 100 / bitrate)`.
  Range is -1 to 100. Default is -1 (unset).

- maxsection-pct (*pct*)
  Maximum percentage variation of the GOP bitrate from the target bitrate. If maxsection-pct
  is not set, the libaomenc wrapper computes it as follows: `(maxrate * 100 / bitrate)`.
  Range is -1 to 5000. Default is -1 (unset).

- frame-parallel (*boolean*)
  Enable frame parallel decodability features. Default is true.

- tiles
  Set the number of tiles to encode the input video with, as columns x
  rows.  Larger numbers allow greater parallelism in both encoding and
  decoding, but may decrease coding efficiency.  Defaults to the minimum
  number of tiles required by the size of the input video (this is 1x1
  (that is, a single tile) for sizes up to and including 4K).

- tile-columns tile-rows
  Set the number of tiles as log2 of the number of tile rows and columns.
  Provided for compatibility with libvpx/VP9.

- row-mt (Requires libaom >= 1.0.0-759-g90a15f4f2)
  Enable row based multi-threading. Disabled by default.

- enable-cdef (*boolean*)
  Enable Constrained Directional Enhancement Filter. The libaom-av1
  encoder enables CDEF by default.

- enable-restoration (*boolean*)
  Enable Loop Restoration Filter. Default is true for libaom-av1.

- enable-global-motion (*boolean*)
  Enable the use of global motion for block prediction. Default is true.

- enable-intrabc (*boolean*)
  Enable block copy mode for intra block prediction. This mode is
  useful for screen content. Default is true.

- enable-rect-partitions (*boolean*) (Requires libaom >= v2.0.0)
  Enable rectangular partitions. Default is true.

- enable-1to4-partitions (*boolean*) (Requires libaom >= v2.0.0)
  Enable 1:4/4:1 partitions. Default is true.

- enable-ab-partitions (*boolean*) (Requires libaom >= v2.0.0)
  Enable AB shape partitions. Default is true.

- enable-angle-delta (*boolean*) (Requires libaom >= v2.0.0)
  Enable angle delta intra prediction. Default is true.

- enable-cfl-intra (*boolean*) (Requires libaom >= v2.0.0)
  Enable chroma predicted from luma intra prediction. Default is true.

- enable-filter-intra (*boolean*) (Requires libaom >= v2.0.0)
  Enable filter intra predictor. Default is true.

- enable-intra-edge-filter (*boolean*) (Requires libaom >= v2.0.0)
  Enable intra edge filter. Default is true.

- enable-smooth-intra (*boolean*) (Requires libaom >= v2.0.0)
  Enable smooth intra prediction mode. Default is true.

- enable-paeth-intra (*boolean*) (Requires libaom >= v2.0.0)
  Enable paeth predictor in intra prediction. Default is true.

- enable-palette (*boolean*) (Requires libaom >= v2.0.0)
  Enable palette prediction mode. Default is true.

- enable-flip-idtx (*boolean*) (Requires libaom >= v2.0.0)
  Enable extended transform type, including FLIPADST\_DCT, DCT\_FLIPADST,
  FLIPADST\_FLIPADST, ADST\_FLIPADST, FLIPADST\_ADST, IDTX, V\_DCT, H\_DCT,
  V\_ADST, H\_ADST, V\_FLIPADST, H\_FLIPADST. Default is true.

- enable-tx64 (*boolean*) (Requires libaom >= v2.0.0)
  Enable 64-pt transform. Default is true.

- reduced-tx-type-set (*boolean*) (Requires libaom >= v2.0.0)
  Use reduced set of transform types. Default is false.

- use-intra-dct-only (*boolean*) (Requires libaom >= v2.0.0)
  Use DCT only for INTRA modes. Default is false.

- use-inter-dct-only (*boolean*) (Requires libaom >= v2.0.0)
  Use DCT only for INTER modes. Default is false.

- use-intra-default-tx-only (*boolean*) (Requires libaom >= v2.0.0)
  Use Default-transform only for INTRA modes. Default is false.

- enable-ref-frame-mvs (*boolean*) (Requires libaom >= v2.0.0)
  Enable temporal mv prediction. Default is true.

- enable-reduced-reference-set (*boolean*) (Requires libaom >= v2.0.0)
  Use reduced set of single and compound references. Default is false.

- enable-obmc (*boolean*) (Requires libaom >= v2.0.0)
  Enable obmc. Default is true.

- enable-dual-filter (*boolean*) (Requires libaom >= v2.0.0)
  Enable dual filter. Default is true.

- enable-diff-wtd-comp (*boolean*) (Requires libaom >= v2.0.0)
  Enable difference-weighted compound. Default is true.

- enable-dist-wtd-comp (*boolean*) (Requires libaom >= v2.0.0)
  Enable distance-weighted compound. Default is true.

- enable-onesided-comp (*boolean*) (Requires libaom >= v2.0.0)
  Enable one sided compound. Default is true.

- enable-interinter-wedge (*boolean*) (Requires libaom >= v2.0.0)
  Enable interinter wedge compound. Default is true.

- enable-interintra-wedge (*boolean*) (Requires libaom >= v2.0.0)
  Enable interintra wedge compound. Default is true.

- enable-masked-comp (*boolean*) (Requires libaom >= v2.0.0)
  Enable masked compound. Default is true.

- enable-interintra-comp (*boolean*) (Requires libaom >= v2.0.0)
  Enable interintra compound. Default is true.

- enable-smooth-interintra (*boolean*) (Requires libaom >= v2.0.0)
  Enable smooth interintra mode. Default is true.

- qpfile *filename*
  Read per-frame QP offsets from *filename* and pass them to libaom as
  a region-of-interest map. libaom applies the map only in one-pass encoding
  with `usage` `realtime`, an effective `cpu-used` of at
  least 7, and `lag-in-frames` 0, the default for realtime usage;
  other settings are refused. Speeds above 8 can be selected through
  `aom-params` when supported by the linked libaom.

The file is plain text. Each record starts with a header line
`*frame* *type* *qp*`, where *frame* is the 0-based
input frame number, strictly increasing from record to record.
*type* is `I`, `P` or `B` in either case, and
*qp* is an integer from 0 to 63; both are checked but not used.
Frame numbers go up to 4294967295, and a file holds at most 1048576 records.
Zero or more lines of whitespace-separated integer offsets follow,
one line per row of 16x16 blocks and one value per block column; the grid
must match the video size rounded up to 16 pixels. Offsets are clipped to
the range -12 to 12. Lines holding only spaces or tabs and lines starting with
`#` are skipped; a line with a NUL byte is refused. A frame uses the last
record whose number is not greater than its own; a record without offset lines,
or no record yet, clears the map. libaom takes at most 8 distinct offsets per
frame; when a frame holds more, they are quantized to 8 evenly spaced values.
The offsets are deltas on libaom's 0 to 63 quantizer scale; libaom converts each
to a quantizer index delta, so an offset of 12 becomes 48. While a map is
enabled, libaom does not run its cyclic-refresh adaptive quantization
(`aq-mode` 3). Up to at least version 3.15.3, libaom checks each
distinct offset of a frame against the quantizer index of the previous one
instead of the frame's base index, so near the ends of the quantizer index
range an offset can be changed or dropped.

Requires at least libaom 3.13.0.

- aom-params
  Set libaom options using a list of *key*=*value* pairs separated
  by ":". For a list of supported options, see `aomenc --help` under the
  section "AV1 Specific Options".

For example to specify libaom encoding options with `-aom-params`:

```text
ffmpeg -i input -c:v libaom-av1 -b:v 500K -aom-params tune=psnr:enable-tpl-model=1 output.mp4
```

## liboapv

Advanced Professional Video codec encoder wrapper.

This encoder requires the presence of the liboapv headers and library
during configuration. You need to explicitly configure the build with
`--enable-liboapv`.

> **NOTE**
> Many liboapv encoder options are mapped to FFmpeg global codec options,
> while unique encoder options are provided through private options.

The apv project website is at <https://github.com/AcademySoftwareFoundation/openapv>.

### Options

The following options are supported by the liboapv wrapper.

> **NOTE**
> To get a more extensive documentation of the liboapv options, consult the
> liboapv documentation.

- preset
  Set the quality-speed tradeoff \[fastest, fast, medium, slow, placebo, default]

- qp
  Set the quantization parameter value for CQP rate control mode.

- oapv-params (*parse\_apv\_params*)
  Set liboapvenc options using a list of *key*=*value* pairs separated
  by ":". See the liboapv encoder user guide for a list of accepted parameters.

## libsvtav1

SVT-AV1 encoder wrapper.

Requires the presence of the SVT-AV1 headers and library during configuration.
You need to explicitly configure the build with `--enable-libsvtav1`.

### Options

- profile
  Set the encoding profile.
  - main
  - high
  - professional

- level
  Set the operating point level. For example: '4.0'

- hielevel
  Set the Hierarchical prediction levels.
  - 3level
  - 4level
    This is the default.

- tier
  Set the operating point tier.
  - main
    This is the default.
  - high

- qmax
  Set the maximum quantizer to use when using a bitrate mode.

- qmin
  Set the minimum quantizer to use when using a bitrate mode.

- crf
  Constant rate factor value used in crf rate control mode (0-63).

- qp
  Set the quantizer used in cqp rate control mode (0-63).

- sc\_detection
  Enable scene change detection.

- la\_depth
  Set number of frames to look ahead (0-120).

- preset
  Set the quality-speed tradeoff, in the range 0 to 13.  Higher values are
  faster but lower quality.

- tile\_rows
  Set log2 of the number of rows of tiles to use (0-6).

- tile\_columns
  Set log2 of the number of columns of tiles to use (0-4).

- qpfile *filename*
  Read per-frame QP offsets from *filename* and pass them to SVT-AV1 as
  region-of-interest map events. SVT-AV1 applies the maps only with CRF or
  constant-QP rate control, so the option is refused unless the effective
  rate-control mode is 0: a target bit rate set with `b` selects
  another mode unless `crf` or `qp` is also set above 0, and
  `rc` in `svtav1-params` overrides both. Internal scaling, a
  `superres-mode` or `resize-mode` other than 0 in
  `svtav1-params`, is refused too: SVT-AV1 would apply the map to the
  scaled frame with the layout of the full-size frame, moving the offsets to
  other superblocks. The first pass of a two-pass encode, the `pass1`
  flag or `pass=1` in `svtav1-params`, is refused as well:
  SVT-AV1 can encode that pass at a reduced size and would then read the map
  with the layout of the reduced frame.

The file is plain text. Each record starts with a header line
`*frame* *type* *qp*`, where *frame* is the 0-based
input frame number, strictly increasing from record to record.
*type* is `I`, `P` or `B` in either case, and
*qp* is an integer from 0 to 63; both are checked but not used.
Frame numbers go up to 4294967295, and a file holds at most 1048576 records.
Zero or more lines of whitespace-separated integer offsets follow,
one line per row of 16x16 blocks and one value per block column; the grid
must match the video size rounded up to 16 pixels. Offsets are clipped to
the range -12 to 12. Lines holding only spaces or tabs and lines starting with
`#` are skipped; a line with a NUL byte is refused. A frame uses the last
record whose number is not greater than its own. SVT-AV1 keeps each map
until the next event, so an event is sent only when the record a frame uses
differs from the one last sent, normally on the frame of the record; a
record without offset lines sends a neutral map. The offsets are AV1
quantizer index deltas, so the same offset changes the quality less than
with libaom-av1.

The ROI map contains one value per 64x64 cell: the offsets of up to
sixteen 16x16 blocks are averaged, and each frame's averages are mapped
to at most 8 segment values. A region smaller than a cell can disappear
through averaging. When SVT-AV1 uses 128x128 superblocks, a coded block
spanning multiple map cells selects the coarsest mapped offset among
those cells, subject to the library's quantizer-range adjustments.
The maps replace SVT-AV1's segmentation-based adaptive quantization
(`aq-mode=1`) for the rest of the encode: a neutral map ends the
offsets but does not bring that adaptive quantization back.

Requires at least SVT-AV1 1.6.0.

- svtav1-params
  Set SVT-AV1 options using a list of *key*=*value* pairs separated
  by ":". See the SVT-AV1 encoder user guide for a list of accepted parameters.

## libsvtjpegxs

SVT-JPEG-XS encoder wrapper.

Requires the presence of the SVT-JPEG-XS headers and library during configuration.
You need to explicitly configure the build with `--enable-libsvtjpegxs`.

### Options

- decomp\_v
  Set vertical decomposition level

- decomp\_h
  Set horizontal decomposition level

- quantization
  Set the quantization algorithm.
  - deadzone
  - uniform

- coding-signs
  Enable Signs handling strategy
  - disable
  - fast
  - full

- coding-sigf
  Enable Significance coding

- coding-vpred
  Enable Vertical Prediction coding
  - disable
  - no\_residuals
  - no\_coeffs

## libjxl

libjxl JPEG XL encoder wrapper.

Requires the presence of the libjxl headers and library during
configuration. You need to explicitly configure the build with
`--enable-libjxl`.

### Options

The libjxl wrapper supports the following options:

- distance
  Set the target Butteraugli distance. This is a quality setting: lower
  distance yields higher quality, with distance=1.0 roughly comparable to
  libjpeg Quality 90 for photographic content. Setting distance=0.0 yields
  true lossless encoding. Valid values range between 0.0 and 15.0, and sane
  values rarely exceed 5.0. Setting distance=0.1 usually attains
  transparency for most input. The default is 1.0.

- effort
  Set the encoding effort used. Higher effort values produce more consistent
  quality and usually produces a better quality/bpp curve, at the cost of
  more CPU time required. Valid values range from 1 to 9, and the default is 7.

- modular
  Force the encoder to use Modular mode instead of choosing automatically. The
  default is to use VarDCT for lossy encoding and Modular for lossless. VarDCT
  is generally superior to Modular for lossy encoding but does not support
  lossless encoding.

## libkvazaar

Kvazaar H.265/HEVC encoder.

Requires the presence of the libkvazaar headers and library during
configuration. You need to explicitly configure the build with
`--enable-libkvazaar`.

### Options

- b
  Set target video bitrate in bit/s and enable rate control.

- kvazaar-params
  Set kvazaar parameters as a list of *name*=*value* pairs separated
  by commas (,). See kvazaar documentation for a list of options.

## libopenh264

Cisco libopenh264 H.264/MPEG-4 AVC encoder wrapper.

This encoder requires the presence of the libopenh264 headers and
library during configuration. You need to explicitly configure the
build with `--enable-libopenh264`. The library is detected using
`pkg-config`.

For more information about the library see
<http://www.openh264.org>.

### Options

The following FFmpeg global options affect the configurations of the
libopenh264 encoder.

- b
  Set the bitrate (as a number of bits per second).

- g
  Set the GOP size.

- maxrate
  Set the max bitrate (as a number of bits per second).

- flags +global\_header
  Set global header in the bitstream.

- slices
  Set the number of slices, used in parallelized encoding. Default value
  is 0. This is only used when `slice_mode` is set to
  `fixed`.

- loopfilter
  Enable loop filter, if set to 1 (automatically enabled). To disable
  set a value of 0.

- profile
  Set profile restrictions. If set to the value of `main` enable
  CABAC (set the `SEncParamExt.iEntropyCodingModeFlag` flag to 1).

- max\_nal\_size
  Set maximum NAL size in bytes.

- allow\_skip\_frames
  Allow skipping frames to hit the target bitrate if set to 1.

## libtheora

libtheora Theora encoder wrapper.

Requires the presence of the libtheora headers and library during
configuration. You need to explicitly configure the build with
`--enable-libtheora`.

For more information about the libtheora project see
<http://www.theora.org/>.

### Options

The following global options are mapped to internal libtheora options
which affect the quality and the bitrate of the encoded stream.

- b
  Set the video bitrate in bit/s for CBR (Constant Bit Rate) mode.  In
  case VBR (Variable Bit Rate) mode is enabled this option is ignored.

- flags
  Used to enable constant quality mode (VBR) encoding through the
  `qscale` flag, and to enable the `pass1` and `pass2`
  modes.

- g
  Set the GOP size.

- global\_quality
  Set the global quality as an integer in lambda units.

Only relevant when VBR mode is enabled with `flags +qscale`. The
value is converted to QP units by dividing it by `FF_QP2LAMBDA`,
clipped in the \[0 - 10] range, and then multiplied by 6.3 to get a
value in the native libtheora range \[0-63]. A higher value corresponds
to a higher quality.

- q
  Enable VBR mode when set to a non-negative value, and set constant
  quality value as a double floating point value in QP units.

The value is clipped in the \[0-10] range, and then multiplied by 6.3
to get a value in the native libtheora range \[0-63].

This option is valid only using the `ffmpeg` command-line
tool. For library interface users, use `global_quality`.

### Examples

-

Set maximum constant quality (VBR) encoding with `ffmpeg`:

```text
ffmpeg -i INPUT -codec:v libtheora -q:v 10 OUTPUT.ogg
```

-

Use `ffmpeg` to convert a CBR 1000 kbps Theora video stream:

```text
ffmpeg -i INPUT -codec:v libtheora -b:v 1000k OUTPUT.ogg
```

## libvpx

VP8/VP9 format supported through libvpx.

Requires the presence of the libvpx headers and library during configuration.
You need to explicitly configure the build with `--enable-libvpx`.

### Options

The following options are supported by the libvpx wrapper. The
`vpxenc`-equivalent options or values are listed in parentheses
for easy migration.

To reduce the duplication of documentation, only the private options
and some others requiring special attention are documented here. For
the documentation of the undocumented generic options, see
codec-options.

To get more documentation of the libvpx options, invoke the command
`ffmpeg -h encoder=libvpx`, `ffmpeg -h encoder=libvpx-vp9` or
`vpxenc --help`. Further information is available in the libvpx API
documentation.

- b (*target-bitrate*)
  Set bitrate in bits/s. Note that FFmpeg's `b` option is
  expressed in bits/s, while `vpxenc`'s `target-bitrate` is in
  kilobits/s.

- g (*kf-max-dist*)

- keyint\_min (*kf-min-dist*)

- qmin (*min-q*)
  Minimum (Best Quality) Quantizer.

- qmax (*max-q*)
  Maximum (Worst Quality) Quantizer.
  Can be changed per-frame.

- bufsize (*buf-sz*, *buf-optimal-sz*)
  Set ratecontrol buffer size (in bits). Note `vpxenc`'s options are
  specified in milliseconds, the libvpx wrapper converts this value as follows:
  `buf-sz = bufsize * 1000 / bitrate`,
  `buf-optimal-sz = bufsize * 1000 / bitrate * 5 / 6`.

- rc\_init\_occupancy (*buf-initial-sz*)
  Set number of bits which should be loaded into the rc buffer before decoding
  starts. Note `vpxenc`'s option is specified in milliseconds, the libvpx
  wrapper converts this value as follows:
  `rc_init_occupancy * 1000 / bitrate`.

- undershoot-pct
  Set datarate undershoot (min) percentage of the target bitrate.

- overshoot-pct
  Set datarate overshoot (max) percentage of the target bitrate.

- skip\_threshold (*drop-frame*)

- qcomp (*bias-pct*)

- maxrate (*maxsection-pct*)
  Set GOP max bitrate in bits/s. Note `vpxenc`'s option is specified as a
  percentage of the target bitrate, the libvpx wrapper converts this value as
  follows: `(maxrate * 100 / bitrate)`.

- minrate (*minsection-pct*)
  Set GOP min bitrate in bits/s. Note `vpxenc`'s option is specified as a
  percentage of the target bitrate, the libvpx wrapper converts this value as
  follows: `(minrate * 100 / bitrate)`.

- minrate, maxrate, b *end-usage=cbr*
  `(minrate == maxrate == bitrate)`.

- crf (*end-usage=cq*, *cq-level*)

- tune (*tune*)
  - psnr (*psnr*)
  - ssim (*ssim*)

- quality, deadline (*deadline*)
  - best
    Use best quality deadline. Poorly named and quite slow, this option should be
    avoided as it may give worse quality output than good.
  - good
    Use good quality deadline. This is a good trade-off between speed and quality
    when used with the `cpu-used` option.
  - realtime
    Use realtime quality deadline.

- speed, cpu-used (*cpu-used*)
  Set quality/speed ratio modifier. Higher values speed up the encode at the cost
  of quality.

- nr (*noise-sensitivity*)

- static-thresh
  Set a change threshold on blocks below which they will be skipped by the
  encoder.

- slices (*token-parts*)
  Note that FFmpeg's `slices` option gives the total number of partitions,
  while `vpxenc`'s `token-parts` is given as
  `log2(partitions)`.

- max-intra-rate
  Set maximum I-frame bitrate as a percentage of the target bitrate. A value of 0
  means unlimited.

- force\_key\_frames
  `VPX_EFLAG_FORCE_KF`

- Alternate reference frame related
  - auto-alt-ref
    Enable use of alternate reference frames (2-pass only).
    Values greater than 1 enable multi-layer alternate reference frames (VP9 only).
  - arnr-maxframes
    Set altref noise reduction max frame count.
  - arnr-type
    Set altref noise reduction filter type: backward, forward, centered.
  - arnr-strength
    Set altref noise reduction filter strength.
  - rc-lookahead, lag-in-frames (*lag-in-frames*)
    Set number of frames to look ahead for frametype and ratecontrol.
  - min-gf-interval
    Set minimum golden/alternate reference frame interval (VP9 only).

- error-resilient
  Enable error resiliency features.

- sharpness *integer*
  Increase sharpness at the expense of lower PSNR.
  The valid range is \[0, 7].

- ts-parameters
  Sets the temporal scalability configuration using a :-separated list of
  key=value pairs. For example, to specify temporal scalability parameters
  with `ffmpeg`:

```text
ffmpeg -i INPUT -c:v libvpx -ts-parameters ts_number_layers=3:\
ts_target_bitrate=250,500,1000:ts_rate_decimator=4,2,1:\
ts_periodicity=4:ts_layer_id=0,2,1,2:ts_layering_mode=3 OUTPUT
```

Below is a brief explanation of each of the parameters, please
refer to `struct vpx_codec_enc_cfg` in `vpx/vpx_encoder.h` for more
details.

- ts\_number\_layers
  Number of temporal coding layers.

- ts\_target\_bitrate
  Target bitrate for each temporal layer (in kbps).
  (bitrate should be inclusive of the lower temporal layer).

- ts\_rate\_decimator
  Frame rate decimation factor for each temporal layer.

- ts\_periodicity
  Length of the sequence defining frame temporal layer membership.

- ts\_layer\_id
  Template defining the membership of frames to temporal layers.

- ts\_layering\_mode
  (optional) Selecting the temporal structure from a set of pre-defined temporal layering modes.
  Currently supports the following options.
  - 0
    No temporal layering flags are provided internally,
    relies on flags being passed in using `metadata` field in `AVFrame`
    with following keys.
    - vp8-flags
      Sets the flags passed into the encoder to indicate the referencing scheme for
      the current frame.
      Refer to function `vpx_codec_encode` in `vpx/vpx_encoder.h` for more
      details.
    - temporal\_id
      Explicitly sets the temporal id of the current frame to encode.
  - 2
    Two temporal layers. 0-1...
  - 3
    Three temporal layers. 0-2-1-2...; with single reference frame.
  - 4
    Same as option "3", except there is a dependency between
    the two temporal layer 2 frames within the temporal period.

- VP8-specific options
  - screen-content-mode
    Screen content mode, one of: 0 (off), 1 (screen), 2 (screen with more aggressive rate control).

- VP9-specific options
  - lossless
    Enable lossless mode.
  - tile-columns
    Set number of tile columns to use. Note this is given as
    `log2(tile_columns)`. For example, 8 tile columns would be requested by
    setting the `tile-columns` option to 3.
  - tile-rows
    Set number of tile rows to use. Note this is given as `log2(tile_rows)`.
    For example, 4 tile rows would be requested by setting the `tile-rows`
    option to 2.
  - frame-parallel
    Enable frame parallel decodability features.
  - aq-mode
    Set adaptive quantization mode (0: off (default), 1: variance 2: complexity, 3:
    cyclic refresh, 4: equator360).
  - colorspace *color-space*
    Set input color space. The VP9 bitstream supports signaling the following
    colorspaces:
    - `rgb` *sRGB*
    - `bt709` *bt709*
    - `unspecified` *unknown*
    - `bt470bg` *bt601*
    - `smpte170m` *smpte170*
    - `smpte240m` *smpte240*
    - `bt2020_ncl` *bt2020*
  - row-mt *boolean*
    Enable row based multi-threading.
  - tune-content
    Set content type: default (0), screen (1), film (2).
  - corpus-complexity
    Corpus VBR mode is a variant of standard VBR where the complexity distribution
    midpoint is passed in rather than calculated for a specific clip or chunk.

The valid range is \[0, 10000]. 0 (default) uses standard VBR.

- enable-tpl *boolean*
  Enable temporal dependency model.
- ref-frame-config
  Using per-frame metadata, set members of the structure `vpx_svc_ref_frame_config_t` in `vpx/vp8cx.h` to fine-control referencing schemes and frame buffer management.
  Use a :-separated list of key=value pairs.
  For example,

```text
av_dict_set(&av_frame->metadata, "ref-frame-config", \
"rfc_update_buffer_slot=7:rfc_lst_fb_idx=0:rfc_gld_fb_idx=1:rfc_alt_fb_idx=2:rfc_reference_last=0:rfc_reference_golden=0:rfc_reference_alt_ref=0");
```

```
- rfc_update_buffer_slot
```

Indicates the buffer slot number to update
\- rfc\_update\_last
Indicates whether to update the LAST frame
\- rfc\_update\_golden
Indicates whether to update GOLDEN frame
\- rfc\_update\_alt\_ref
Indicates whether to update ALT\_REF frame
\- rfc\_lst\_fb\_idx
LAST frame buffer index
\- rfc\_gld\_fb\_idx
GOLDEN frame buffer index
\- rfc\_alt\_fb\_idx
ALT\_REF frame buffer index
\- rfc\_reference\_last
Indicates whether to reference LAST frame
\- rfc\_reference\_golden
Indicates whether to reference GOLDEN frame
\- rfc\_reference\_alt\_ref
Indicates whether to reference ALT\_REF frame
\- rfc\_reference\_duration
Indicates frame duration

For more information about libvpx see:
<http://www.webmproject.org/>

## libvvenc

VVenC H.266/VVC encoder wrapper.

This encoder requires the presence of the libvvenc headers and library
during configuration. You need to explicitly configure the build with
`--enable-libvvenc`.

The VVenC project website is at
<https://github.com/fraunhoferhhi/vvenc>.

### Supported Pixel Formats

VVenC supports only 10-bit color spaces as input. But the internal (encoded)
bit depth can be set to 8-bit or 10-bit at runtime.

### Options

- b
  Sets target video bitrate.

- g
  Set the GOP size. Currently support for g=1 (Intra only) or default.

- preset
  Set the VVenC preset.

- levelidc
  Set level idc.

- tier
  Set vvc tier.

- qp
  Set constant quantization parameter.

- subopt *boolean*
  Set subjective (perceptually motivated) optimization. Default is 1 (on).

- bitdepth8 *boolean*
  Set 8bit coding mode instead of using 10bit. Default is 0 (off).

- period
  set (intra) refresh period in seconds.

- vvenc-params
  Set vvenc options using a list of *key*=*value* couples separated
  by ":". See `vvencapp --fullhelp` or `vvencFFapp --fullhelp` for a list of options.

For example, the options might be provided as:

```text
intraperiod=64:decodingrefreshtype=idr:poc0idr=1:internalbitdepth=8
```

For example the encoding options might be provided with `-vvenc-params`:

```text
ffmpeg -i input -c:v libvvenc -b 1M -vvenc-params intraperiod=64:decodingrefreshtype=idr:poc0idr=1:internalbitdepth=8 output.mp4
```

## libwebp

libwebp WebP Image encoder wrapper

libwebp is Google's official encoder for WebP images. It can encode in either
lossy or lossless mode. Lossy images are essentially a wrapper around a VP8
frame. Lossless images are a separate codec developed by Google.

### Pixel Format

Currently, libwebp only supports YUV420 for lossy and RGB for lossless due
to limitations of the format and libwebp. Alpha is supported for either mode.
Because of API limitations, if RGB is passed in when encoding lossy or YUV is
passed in for encoding lossless, the pixel format will automatically be
converted using functions from libwebp. This is not ideal and is done only for
convenience.

### Options

- -lossless *boolean*
  Enables/Disables use of lossless mode. Default is 0.

- -compression\_level *integer*
  For lossy, this is a quality/speed tradeoff. Higher values give better quality
  for a given size at the cost of increased encoding time. For lossless, this is
  a size/speed tradeoff. Higher values give smaller size at the cost of increased
  encoding time. More specifically, it controls the number of extra algorithms
  and compression tools used, and varies the combination of these tools. This
  maps to the *method* option in libwebp. The valid range is 0 to 6.
  Default is 4.

- -quality *float*
  For lossy encoding, this controls image quality. For lossless encoding, this
  controls the effort and time spent in compression.
  Range is 0 to 100. Default is 75.

- -preset *type*
  Configuration preset. This does some automatic settings based on the general
  type of the image.
  - none
    Do not use a preset.
  - default
    Use the encoder default.
  - picture
    Digital picture, like portrait, inner shot
  - photo
    Outdoor photograph, with natural lighting
  - drawing
    Hand or line drawing, with high-contrast details
  - icon
    Small-sized colorful images
  - text
    Text-like

## libastcenc

ARM ASTC Encoder wrapper.

This encoder requires the Arm ASTC Encoder (astc-encoder) library version
5.4 or newer, which provides high-quality GPU texture compression to the
ASTC format, installed as `astcenc/astcenc.h` next to a library that
`-lastcenc` finds. Pass `--enable-version3` together with
`--enable-libastcenc` to configure.

The encoder supports both LDR (8-bit RGBA/RGB) and HDR (float/half RGBA)
input. When float or half input is detected with an LDR profile, the
profile is automatically promoted to HDR RGB with LDR alpha
(`HDR_RGB_LDR_A`); an explicitly selected HDR profile is kept.

The raw bitstream can be packaged in the `.astc` container (16-byte
header + compressed blocks) or in the Khronos Texture 1.0 container
(`.ktx`). This implementation writes LDR 2D textures only through the
`.ktx` muxer: HDR ASTC and 3D block footprints are not supported by
the muxer and `.astc` must be used for them instead. The KTX 1.0
linear ASTC GL enums do not imply LDR either, so a linear `.ktx`
texture may still hold HDR endpoints; such a texture is decoded with HDR
precision by default.
The `.ktx` muxer records its row order in a `KTXorientation` key.

### Pixel Format

The encoder accepts the following pixel formats:

- `rgba` -- 8-bit packed RGBA (LDR).
- `rgb24` -- 8-bit packed RGB (LDR, opaque alpha synthesized).
- `rgbaf16` -- 16-bit floating-point RGBA (HDR).
- `rgbaf32` -- 32-bit floating-point RGBA (HDR).
- `gbrapf32` -- planar 32-bit floating-point GBR+Alpha (HDR).

swscale cannot convert *to* the packed floating-point formats
(`rgbaf16`, `rgbaf32`); to encode ordinary image formats as HDR,
produce a planar floating-point source instead, for example with
`-vf format=gbrapf32`. The packed formats are accepted when they are
supplied directly, such as from a decoder or a custom filter graph.

### Options

- block\_size *string*
  ASTC block size specified as *W*x*H*\[`x`*D*].
  When the third dimension is omitted it defaults to 1 (2D block).
  Valid 2D: 4x4, 5x4, 5x5, 6x5, 6x6, 8x5, 8x6, 8x8, 10x5, 10x6,
  10x8, 10x10, 12x10, 12x12.  Valid 3D: 3x3x3, 4x3x3, 4x4x3, 4x4x4,
  5x4x4, 5x5x4, 5x5x5, 6x5x5, 6x6x5, 6x6x6.
  Default is `8x8`.

- quality *float*
  Compression quality from 0 (fastest) to 100 (slowest, exhaustive search).
  Default is `60`.

- profile *int*
  Color profile. Possible values:
  - ldr
    Linear LDR.
  - ldr-srgb
    sRGB LDR (default).
  - hdr-ldr-a
    HDR RGB channels with LDR alpha channel.
  - hdr
    Full HDR.

When float/half input is detected with an LDR profile, the profile is
automatically promoted to `hdr-ldr-a`. Conversely, selecting an HDR
profile with 8-bit input is rejected.
This option overrides `AVCodecContext.profile`. When it is not set, the
profile is taken from `AVCodecContext.profile` (`AV_PROFILE_ASTC_*`),
where `AV_PROFILE_UNKNOWN` selects `ldr-srgb` as before.

- perceptual *boolean*
  Use the perceptual (PSNR-weighted) error metric instead of peak-SNR.
  Default is `0`.

- alpha\_weight *boolean*
  Enable per-texel alpha weighting. Default is `1`.

## libx264, libx264rgb

x264 H.264/MPEG-4 AVC encoder wrapper.

This encoder requires the presence of the libx264 headers and library
during configuration. You need to explicitly configure the build with
`--enable-libx264`.

libx264 supports an impressive number of features, including 8x8 and
4x4 adaptive spatial transform, adaptive B-frame placement, CAVLC/CABAC
entropy coding, interlacing (MBAFF), lossless mode, psy optimizations
for detail retention (adaptive quantization, psy-RD, psy-trellis).

Many libx264 encoder options are mapped to FFmpeg global codec
options, while unique encoder options are provided through private
options. Additionally the `x264opts` and `x264-params`
private options allows one to pass a list of key=value tuples as accepted
by the libx264 `x264_param_parse` function.

The x264 project website is at
<http://www.videolan.org/developers/x264.html>.

The libx264rgb encoder is the same as libx264, except it accepts packed RGB
pixel formats as input instead of YUV.

### Supported Pixel Formats

x264 supports 8- to 10-bit color spaces. The exact bit depth is controlled at
x264's configure time.

### Options

The following options are supported by the libx264 wrapper. The
`x264`-equivalent options or values are listed in parentheses
for easy migration.

To reduce the duplication of documentation, only the private options
and some others requiring special attention are documented here. For
the documentation of the undocumented generic options, see
codec-options.

To get a more accurate and extensive documentation of the libx264
options, invoke the command `x264 --fullhelp` or consult
the libx264 documentation.

In the list below, note that the `x264` option name is shown
in parentheses after the libavcodec corresponding name, in case there
is a direct mapping.

- b (*bitrate*)
  Set bitrate in bits/s. Note that FFmpeg's `b` option is
  expressed in bits/s, while `x264`'s `bitrate` is in
  kilobits/s.

- bf (*bframes*)
  Number of B-frames between I and P-frames

- g (*keyint*)
  Maximum GOP size

- qmin (*qpmin*)
  Minimum quantizer scale

- qmax (*qpmax*)
  Maximum quantizer scale

- qdiff (*qpstep*)
  Maximum difference between quantizer scales

- qblur (*qblur*)
  Quantizer curve blur

- qcomp (*qcomp*)
  Quantizer curve compression factor

- refs (*ref*)
  Number of reference frames each P-frame can use. The range is *0-16*.

- level (*level*)
  Set the `x264_param_t.i_level_idc` value in case the value is
  positive, it is ignored otherwise.

This value can be set using the `AVCodecContext` API (e.g. by
setting the `AVCodecContext` value directly), and is specified as
an integer mapped on a corresponding level (e.g. the value 31 maps
to H.264 level IDC "3.1", as defined in the `x264_levels`
table). It is ignored when set to a non positive value.

Alternatively it can be set as a private option, overriding the value
set in `AVCodecContext`, and in this case must be specified as
the level IDC identifier (e.g. "3.1"), as defined by H.264 Annex A.

- sc\_threshold (*scenecut*)
  Sets the threshold for the scene change detection.

- trellis (*trellis*)
  Performs Trellis quantization to increase efficiency. Enabled by default.

- nr (*nr*)
  Noise reduction

- me\_range (*merange*)
  Maximum range of the motion search in pixels.

- me\_method (*me*)
  Set motion estimation method. Possible values in the decreasing order
  of speed:

  - dia (*dia*)
  - epzs (*dia*)
    Diamond search with radius 1 (fastest). `epzs` is an alias for
    `dia`.
  - hex (*hex*)
    Hexagonal search with radius 2.
  - umh (*umh*)
    Uneven multi-hexagon search.
  - esa (*esa*)
    Exhaustive search.
  - tesa (*tesa*)
    Hadamard exhaustive search (slowest).

- forced-idr
  Normally, when forcing a I-frame type, the encoder can select any type
  of I-frame. This option forces it to choose an IDR-frame.

- subq (*subme*)
  Sub-pixel motion estimation method.

- b\_strategy (*b-adapt*)
  Adaptive B-frame placement decision algorithm. Use only on first-pass.

- keyint\_min (*min-keyint*)
  Minimum GOP size.

- coder
  Set entropy encoder. Possible values:

  - ac
    Enable CABAC.

  - vlc
    Enable CAVLC and disable CABAC. It generates the same effect as
    `x264`'s `--no-cabac` option.

- cmp
  Set full pixel motion estimation comparison algorithm. Possible values:

  - chroma
    Enable chroma in motion estimation.

  - sad
    Ignore chroma in motion estimation. It generates the same effect as
    `x264`'s `--no-chroma-me` option.

- threads (*threads*)
  Number of encoding threads.

- thread\_type
  Set multithreading technique. Possible values:

  - slice
    Slice-based multithreading. It generates the same effect as
    `x264`'s `--sliced-threads` option.
  - frame
    Frame-based multithreading.

- flags
  Set encoding flags. It can be used to disable closed GOP and enable
  open GOP by setting it to `-cgop`. The result is similar to
  the behavior of `x264`'s `--open-gop` option.

- rc\_init\_occupancy (*vbv-init*)
  Initial VBV buffer occupancy

- preset (*preset*)
  Set the encoding preset.

- tune (*tune*)
  Set tuning of the encoding params.

- profile (*profile*)
  Set profile restrictions.

- fastfirstpass
  Enable fast settings when encoding first pass, when set to 1. When set
  to 0, it has the same effect of `x264`'s
  `--slow-firstpass` option.

- crf (*crf*)
  Set the quality for constant quality mode.

- crf\_max (*crf-max*)
  In CRF mode, prevents VBV from lowering quality beyond this point.

- qp (*qp*)
  Set constant quantization rate control method parameter.

- aq-mode (*aq-mode*)
  Set AQ method. Possible values:

  - none (*0*)
    Disabled.

  - variance (*1*)
    Variance AQ (complexity mask).

  - autovariance (*2*)
    Auto-variance AQ (experimental).

- aq-strength (*aq-strength*)
  Set AQ strength, reduce blocking and blurring in flat and textured areas.

- psy
  Use psychovisual optimizations when set to 1. When set to 0, it has the
  same effect as `x264`'s `--no-psy` option.

- psy-rd (*psy-rd*)
  Set strength of psychovisual optimization, in
  *psy-rd*:*psy-trellis* format.

- rc-lookahead (*rc-lookahead*)
  Set number of frames to look ahead for frametype and ratecontrol.

- weightb
  Enable weighted prediction for B-frames when set to 1. When set to 0,
  it has the same effect as `x264`'s `--no-weightb` option.

- weightp (*weightp*)
  Set weighted prediction method for P-frames. Possible values:

  - none (*0*)
    Disabled
  - simple (*1*)
    Enable only weighted refs
  - smart (*2*)
    Enable both weighted refs and duplicates

- ssim (*ssim*)
  Enable calculation and printing SSIM stats after the encoding.

- intra-refresh (*intra-refresh*)
  Enable the use of Periodic Intra Refresh instead of IDR frames when set
  to 1.

- avcintra-class (*class*)
  Configure the encoder to generate AVC-Intra.
  Valid values are 50, 100 and 200

- bluray-compat (*bluray-compat*)
  Configure the encoder to be compatible with the bluray standard.
  It is a shorthand for setting "bluray-compat=1 force-cfr=1".

- b-bias (*b-bias*)
  Set the influence on how often B-frames are used.

- b-pyramid (*b-pyramid*)
  Set method for keeping of some B-frames as references. Possible values:

  - none (*none*)
    Disabled.
  - strict (*strict*)
    Strictly hierarchical pyramid.
  - normal (*normal*)
    Non-strict (not Blu-ray compatible).

- mixed-refs
  Enable the use of one reference per partition, as opposed to one
  reference per macroblock when set to 1. When set to 0, it has the
  same effect as `x264`'s `--no-mixed-refs` option.

- 8x8dct
  Enable adaptive spatial transform (high profile 8x8 transform)
  when set to 1. When set to 0, it has the same effect as
  `x264`'s `--no-8x8dct` option.

- fast-pskip
  Enable early SKIP detection on P-frames when set to 1. When set
  to 0, it has the same effect as `x264`'s
  `--no-fast-pskip` option.

- aud (*aud*)
  Enable use of access unit delimiters when set to 1.

- mbtree
  Enable use macroblock tree ratecontrol when set to 1. When set
  to 0, it has the same effect as `x264`'s
  `--no-mbtree` option.

- deblock (*deblock*)
  Set loop filter parameters, in *alpha*:*beta* form.

- cplxblur (*cplxblur*)
  Set fluctuations reduction in QP (before curve compression).

- partitions (*partitions*)
  Set partitions to consider as a comma-separated list of values.
  Possible values in the list:

  - p8x8
    8x8 P-frame partition.
  - p4x4
    4x4 P-frame partition.
  - b8x8
    4x4 B-frame partition.
  - i8x8
    8x8 I-frame partition.
  - i4x4
    4x4 I-frame partition.
    (Enabling `p4x4` requires `p8x8` to be enabled. Enabling
    `i8x8` requires adaptive spatial transform (`8x8dct`
    option) to be enabled.)
  - none (*none*)
    Do not consider any partitions.
  - all (*all*)
    Consider every partition.

- direct-pred (*direct*)
  Set direct MV prediction mode. Possible values:

  - none (*none*)
    Disable MV prediction.
  - spatial (*spatial*)
    Enable spatial predicting.
  - temporal (*temporal*)
    Enable temporal predicting.
  - auto (*auto*)
    Automatically decided.

- slice-max-size (*slice-max-size*)
  Set the limit of the size of each slice in bytes. If not specified
  but RTP payload size (`ps`) is specified, that is used.

- stats (*stats*)
  Set the file name for multi-pass stats.

- nal-hrd (*nal-hrd*)
  Set signal HRD information (requires `vbv-bufsize` to be set).
  Possible values:

  - none (*none*)
    Disable HRD information signaling.
  - vbr (*vbr*)
    Variable bit rate.
  - cbr (*cbr*)
    Constant bit rate (not allowed in MP4 container).

- qpfile *filename*
  Read per-frame macroblock QP offsets from *filename* and pass them to
  x264 as quantizer offsets. x264 applies the offsets through adaptive
  quantization; the option is refused when x264 runs without adaptive
  quantization, that is with constant QP, or with `aq-mode` 0 or
  `aq-strength` 0 while `mbtree` is off; it is also refused
  with interlaced or fake-interlaced encoding.

The file is plain text. Each record starts with a header line
`*frame* *type* *qp*`, where *frame* is the 0-based
input frame number, strictly increasing from record to record.
*type* is `I`, `P` or `B` in either case, and
*qp* is an integer from 0 to 63; both are checked but not used.
Frame numbers go up to 4294967295, and a file holds at most 1048576 records.
Zero or more lines of whitespace-separated integer offsets follow, one
line per row of 16x16 macroblocks and one value per macroblock column; the
grid must match the video size rounded up to 16 pixels. Offsets are clipped
to the range -12 to 12. Lines holding only spaces or tabs and lines starting
with `#` are skipped; a line with a NUL byte is refused. A frame uses
the last record whose number is not greater than its own; a record without
offset lines ends the offsets.

On a frame that also carries region-of-interest side data
(`AV_FRAME_DATA_REGIONS_OF_INTEREST`, for example from the
`addroi` filter), the offsets are added to the per-macroblock
quantizer offsets that the encoder builds from that side data. A record
without offset lines leaves those region offsets unchanged.

This is not the format of the x264 command-line `--qpfile`
option, which sets frame types and QPs; the type `K` of that format
is refused here. In two-pass encoding, give both passes the same file:
x264 leaves the result undefined when the offsets differ between passes.

- x264opts *opts*
- x264-params *opts*
  Override the x264 configuration using a :-separated list of key=value
  options.

The argument for both options is a list of *key*=*value*
couples separated by ":". With `x264opts` the value can be
omitted, and the value `1` is assumed in that case.

For *filter* and *psy-rd* options values that use ":" as a
separator themselves, use "," instead. They accept it as well since
long ago but this is kept undocumented for some reason.

For example, the options might be provided as:

```text
level=30:bframes=0:weightp=0:cabac=0:ref=1:vbv-maxrate=768:vbv-bufsize=2000:analyse=all:me=umh:no-fast-pskip=1:subq=6:8x8dct=0:trellis=0
```

For example to specify libx264 encoding options with `ffmpeg`:

```text
ffmpeg -i foo.mpg -c:v libx264 -x264opts keyint=123:min-keyint=20 -an out.mkv
```

To get the complete list of the libx264 options, invoke the command
`x264 --fullhelp` or consult the libx264 documentation.

- a53cc *boolean*
  Import closed captions (which must be ATSC compatible format) into output.
  Only the mpeg2 and h264 decoders provide these. Default is 1 (on).

- udu\_sei *boolean*
  Import user data unregistered SEI if available into output. Default is 0 (off).

- mb\_info *boolean*
  Set mb\_info data through AVFrameSideData, only useful when used from the
  API. Default is 0 (off).

Encoding ffpresets for common usages are provided so they can be used with the
general presets system (e.g. passing the `pre` option).

## libx265

x265 H.265/HEVC encoder wrapper.

This encoder requires the presence of the libx265 headers and library
during configuration. You need to explicitly configure the build with
`--enable-libx265`.

### Options

- b
  Sets target video bitrate.

- bf

- g
  Set the GOP size.

- keyint\_min
  Minimum GOP size.

- refs
  Number of reference frames each P-frame can use. The range is from *1-16*.

- preset
  Set the x265 preset.

- tune
  Set the x265 tune parameter.

- profile
  Set profile restrictions.

- crf
  Set the quality for constant quality mode.

- qp
  Set constant quantization rate control method parameter.

- qmin
  Minimum quantizer scale.

- qmax
  Maximum quantizer scale.

- qdiff
  Maximum difference between quantizer scales.

- qblur
  Quantizer curve blur

- qcomp
  Quantizer curve compression factor

- i\_qfactor

- b\_qfactor

- forced-idr
  Normally, when forcing a I-frame type, the encoder can select any type
  of I-frame. This option forces it to choose an IDR-frame.

- x265-stats
  Specify the file name for 2-pass stats. This is set automatically when using
  the `-passlogfile` option.

- udu\_sei *boolean*
  Import user data unregistered SEI if available into output. Default is 0 (off).

- x265-params
  Set x265 options using a list of *key*=*value* couples separated
  by ":". See `x265 --help` for a list of options.

For example to specify libx265 encoding options with `-x265-params`:

```text
ffmpeg -i input -c:v libx265 -x265-params crf=26:psy-rd=1 output.mp4
```

## libxavs2

xavs2 AVS2-P2/IEEE1857.4 encoder wrapper.

This encoder requires the presence of the libxavs2 headers and library
during configuration. You need to explicitly configure the build with
`--enable-libxavs2`.

## The following standard libavcodec options are used:

## `b` / `bit_rate`

## `g` / `gop_size`

`bf` / `max_b_frames`

The encoder also has its own specific options:

### Options

- lcu\_row\_threads
  Set the number of parallel threads for rows from 1 to 8 (default 5).

- initial\_qp
  Set the xavs2 quantization parameter from 1 to 63 (default 34). This is
  used to set the initial qp for the first frame.

- qp
  Set the xavs2 quantization parameter from 1 to 63 (default 34). This is
  used to set the qp value under constant-QP mode.

- max\_qp
  Set the max qp for rate control from 1 to 63 (default 55).

- min\_qp
  Set the min qp for rate control from 1 to 63 (default 20).

- speed\_level
  Set the Speed level from 0 to 9 (default 0). Higher is better but slower.

- log\_level
  Set the log level from -1 to 3 (default 0). -1: none, 0: error,
  1: warning, 2: info, 3: debug.

- xavs2-params
  Set xavs2 options using a list of *key*=*value* couples separated
  by ":".

For example to specify libxavs2 encoding options with `-xavs2-params`:

```text
ffmpeg -i input -c:v libxavs2 -xavs2-params RdoqLevel=0 output.avs2
```

## libxeve

eXtra-fast Essential Video Encoder (XEVE) MPEG-5 EVC encoder wrapper.
The xeve-equivalent options or values are listed in parentheses for easy migration.

This encoder requires the presence of the libxeve headers and library
during configuration. You need to explicitly configure the build with
`--enable-libxeve`.

> **NOTE**
> Many libxeve encoder options are mapped to FFmpeg global codec options,
> while unique encoder options are provided through private options.
> Additionally the xeve-params private options allows one to pass a list
> of key=value tuples as accepted by the libxeve `parse_xeve_params` function.

The xeve project website is at <https://github.com/mpeg5/xeve>.

### Options

The following options are supported by the libxeve wrapper.
The xeve-equivalent options or values are listed in parentheses for easy migration.

> **NOTE**
> To reduce the duplication of documentation, only the private options
> and some others requiring special attention are documented here. For
> the documentation of the undocumented generic options, see
> codec-options.

> **NOTE**
> To get a more accurate and extensive documentation of the libxeve options,
> invoke the command  `xeve_app --help` or consult the libxeve documentation.

- b (*bitrate*)
  Set target video bitrate in bits/s.
  Note that FFmpeg's b option is expressed in bits/s, while xeve's bitrate is in kilobits/s.

- bf (*bframes*)
  Set the maximum number of B frames (1,3,7,15).

- g (*keyint*)
  Set the GOP size (I-picture period).

- preset (*preset*)
  Set the xeve preset.
  Set the encoder preset value to determine encoding speed \[fast, medium, slow, placebo]

- tune (*tune*)
  Set the encoder tune parameter \[psnr, zerolatency]

- profile (*profile*)
  Set the encoder profile \[0: baseline; 1: main]

- crf (*crf*)
  Set the quality for constant quality mode.
  Constant rate factor <10..49> \[default: 32]

- qp (*qp*)
  Set constant quantization rate control method parameter.
  Quantization parameter qp <0..51> \[default: 32]

- threads (*threads*)
  Force to use a specific number of threads

## libxvid

Xvid MPEG-4 Part 2 encoder wrapper.

This encoder requires the presence of the libxvidcore headers and library
during configuration. You need to explicitly configure the build with
`--enable-libxvid --enable-gpl`.

The native `mpeg4` encoder supports the MPEG-4 Part 2 format, so
users can encode to this format without this library.

### Options

The following options are supported by the libxvid wrapper. Some of
the following options are listed but are not documented, and
correspond to shared codec options. See codec-options for their documentation. The other shared options
which are not listed have no effect for the libxvid encoder.

- b

- g

- qmin

- qmax

- mpeg\_quant

- threads

- bf

- b\_qfactor

- b\_qoffset

- flags
  Set specific encoding flags. Possible values:

  - mv4
    Use four motion vector by macroblock.

  - aic
    Enable high quality AC prediction.

  - gray
    Only encode grayscale.

  - qpel
    Enable quarter-pixel motion compensation.

  - cgop
    Enable closed GOP.

  - global\_header
    Place global headers in extradata instead of every keyframe.

- gmc
  Enable the use of global motion compensation (GMC).  Default is 0
  (disabled).

- me\_quality
  Set motion estimation quality level. Possible values in decreasing order of
  speed and increasing order of quality:

  - 0
    Use no motion estimation (default).

  - 1, 2
    Enable advanced diamond zonal search for 16x16 blocks and half-pixel
    refinement for 16x16 blocks.

  - 3, 4
    Enable all of the things described above, plus advanced diamond zonal
    search for 8x8 blocks and half-pixel refinement for 8x8 blocks, also
    enable motion estimation on chroma planes for P and B-frames.

  - 5, 6
    Enable all of the things described above, plus extended 16x16 and 8x8
    blocks search.

- mbd
  Set macroblock decision algorithm. Possible values in the increasing
  order of quality:

  - simple
    Use macroblock comparing function algorithm (default).

  - bits
    Enable rate distortion-based half pixel and quarter pixel refinement for
    16x16 blocks.

  - rd
    Enable all of the things described above, plus rate distortion-based
    half pixel and quarter pixel refinement for 8x8 blocks, and rate
    distortion-based search using square pattern.

- lumi\_aq
  Enable lumi masking adaptive quantization when set to 1. Default is 0
  (disabled).

- variance\_aq
  Enable variance adaptive quantization when set to 1. Default is 0
  (disabled).

When combined with `lumi_aq`, the resulting quality will not
be better than any of the two specified individually. In other
words, the resulting quality will be the worse one of the two
effects.

- trellis
  Set rate-distortion optimal quantization.

- ssim
  Set structural similarity (SSIM) displaying method. Possible values:

  - off
    Disable displaying of SSIM information.

  - avg
    Output average SSIM at the end of encoding to stdout. The format of
    showing the average SSIM is:

```text
Average SSIM: %f
```

For users who are not familiar with C, %f means a float number, or
a decimal (e.g. 0.939232).

- frame
  Output both per-frame SSIM data during encoding and average SSIM at
  the end of encoding to stdout. The format of per-frame information
  is:

```text
       SSIM: avg: %1.3f min: %1.3f max: %1.3f
```

For users who are not familiar with C, %1.3f means a float number
rounded to 3 digits after the dot (e.g. 0.932).

- ssim\_acc
  Set SSIM accuracy. Valid options are integers within the range of
  0-4, while 0 gives the most accurate result and 4 computes the
  fastest.

## MediaCodec

MediaCodec encoder wrapper enables hardware-accelerated video encoding on
Android device. It supports H.264, H.265 (HEVC), VP8, VP9, MPEG-4, and AV1
encoding (whether works or not is device dependent).

Android provides two sets of APIs: Java MediaCodec and NDK MediaCodec. The
MediaCodec encoder wrapper supports both. Note that the NDK MediaCodec API
operates without requiring JVM, but may fail to function outside the JVM
environment due to dependencies on system framework services, particularly
after Android 15.

- ndk\_codec *boolean*
  Use the NDK-based MediaCodec API instead of the Java API. Enabled by default
  if `av_jni_get_java_vm()` return NULL.

- ndk\_async *boolean*
  Use NDK MediaCodec in async mode. Async mode has less overhead than poll in a
  loop in sync mode. The drawback of async mode is AV\_CODEC\_FLAG\_GLOBAL\_HEADER
  doesn't work (use extract\_extradata bsf when necessary). It doesn't work and
  will be disabled automatically on devices below Android 8.0.

- codec\_name *string*
  A codec type can have multiple implementations on a single device, this option
  specify which backend to use (via MediaCodec createCodecByName API). It's NULL
  by default, and encoder is created by createEncoderByType.

- bitrate\_mode *integer*

Possible values:

- cq
  Constant quality mode

- vbr
  Variable bitrate mode

- cbr
  Constant bitrate mode

- cbr\_fd
  Constant bitrate mode with frame drops

- pts\_as\_dts *boolean*
  Use PTS as DTS when `reorder_delay` is `auto`. It is enabled
  automatically if B frame is 0.

- reorder\_delay *integer*
  Reorder delay in frames used to generate DTS, since MediaCodec API doesn't
  provide decoding timestamp. A value below the real reorder depth makes DTS
  non-monotonic, a larger value lowers every DTS by the excess frames.

  - auto
    Use the number of B frames, or 0 when `pts_as_dts` is enabled. This is
    the default.
  - skip
    For codecs that support reordering, leave DTS unset. For codecs without
    reordering, including AV1, DTS equals PTS regardless of this option.

- operating\_rate *integer*
  The desired operating rate that the codec will need to operate at, zero for
  unspecified. This is used for cases like high-speed/slow-motion video capture,
  where the video encoder format contains the target playback rate (e.g. 30fps),
  but the component must be able to handle the high operating capture rate (e.g.
  240fps). This rate will be used by codec for resource planning and setting the
  operating points.

- qp\_i\_min *integer*
  Minimum quantization parameter for I frame.

- qp\_p\_min *integer*
  Minimum quantization parameter for P frame.

- qp\_b\_min *integer*
  Minimum quantization parameter for B frame.

- qp\_i\_max *integer*
  Maximum quantization parameter for I frame.

- qp\_p\_max *integer*
  Maximum quantization parameter for P frame.

- qp\_b\_max *integer*
  Maximum quantization parameter for B frame.

## MediaFoundation

The following wrappers for encoders in the MediaFoundation framework are
available:

- h264\_mf
- hevc\_mf
- av1\_mf

These support both software and hardware encoding.

Video encoders can take input in either of nv12 or yuv420p form
(some encoders support both, some support only either - in practice,
nv12 is the safer choice, especially among HW encoders).

Hardware-accelerated encoding requires D3D11, including hardware
scaling capabilities through the scale\_d3d11 filter.

To list all available options for the MediaFoundation encoders, use:
`ffmpeg -h encoder=<encoder>` e.g. `ffmpeg -h encoder=h264_mf`

### Options

- rate\_control
  Select rate control mode. Available modes:

  - default
    Default mode
  - cbr
    CBR mode
  - pc\_vbr
    Peak constrained VBR mode
  - u\_vbr
    Unconstrained VBR mode
  - quality
    Quality mode
  - ld\_vbr
    Low delay VBR mode (requires Windows 8+)
  - g\_vbr
    Global VBR mode (requires Windows 8+)
  - gld\_vbr
    Global low delay VBR mode (requires Windows 8+)

- scenario
  Select usage scenario. Available scenarios:

  - default
    Default scenario
  - display\_remoting
    Display remoting scenario
  - video\_conference
    Video conference scenario
  - archive
    Archive scenario
  - live\_streaming
    Live streaming scenario
  - camera\_record
    Camera record scenario
  - display\_remoting\_with\_feature\_map
    Display remoting with feature map scenario

- quality
  Set encoding quality (0-100). -1 means default quality.

- hw\_encoding
  Force hardware encoding (0-1). Default is 0 (disabled).

### Examples

Hardware encoding:

```text
ffmpeg -i input.mp4 -c:v h264_mf -hw_encoding 1 output.mp4
```

Hardware-accelerated decoding with hardware encoding:

```text
ffmpeg -hwaccel d3d11va -i input.mp4 -c:v h264_mf -hw_encoding 1 output.mp4
```

Hardware-accelerated decoding, HW scaling and encoding with quality setting:

```text
ffmpeg -hwaccel d3d11va -hwaccel_output_format d3d11 -i input.mp4 -vf scale_d3d11=1920:1080 -c:v hevc_mf -hw_encoding 1 -quality 80 output.mp4
```

## Microsoft RLE

Microsoft RLE aka MSRLE encoder.
Only 8-bit palette mode supported.
Compatible with Windows 3.1 and Windows 95.

### Options

- g *integer*
  Keyframe interval.
  A keyframe is inserted at least every `-g` frames, sometimes sooner.

## mpeg2

MPEG-2 video encoder.

### Options

- profile
  Select the mpeg2 profile to encode:

  - 422
  - high
  - ss
    Spatially Scalable
  - snr
    SNR Scalable
  - main
  - simple

- level
  Select the mpeg2 level to encode:

  - high
  - high1440
  - main
  - low

- seq\_end *boolean*
  Write a sequence end code after the last picture. Disabled by default.
  Cannot be combined with `flags +low_delay` or frame skipping
  (`skip_threshold` or `skip_factor`).

- seq\_disp\_ext *integer*
  Specifies if the encoder should write a sequence\_display\_extension to the
  output.
  - -1
  - auto
    Decide automatically to write it or not (this is the default) by checking if
    the data to be written is different from the default or unspecified values.
  - 0
  - never
    Never write it.
  - 1
  - always
    Always write it.

- video\_format *integer*
  Specifies the video\_format written into the sequence display extension
  indicating the source of the video pictures. The default is `unspecified`,
  can be `component`, `pal`, `ntsc`, `secam` or `mac`.
  For maximum compatibility, use `component`.

- a53cc *boolean*
  Import closed captions (which must be ATSC compatible format) into output.
  Default is 1 (on).

## NVENC encoders

The `h264_nvenc`, `hevc_nvenc` and `av1_nvenc` encoders use
NVIDIA NVENC hardware to encode H.264, HEVC and AV1 video, respectively.
Building them requires the `ffnvcodec` headers provided by
[nv-codec-headers](https://code.ffmpeg.org/FFmpeg/nv-codec-headers).
They are autodetected by configure; they can also be enabled explicitly
with `--enable-ffnvcodec` and `--enable-nvenc`.

Available options and values depend on the SDK version exposed by the headers
at build time. Feature checks in `libavcodec/nvenc.h` distinguish SDK
versions 12.0, 12.1, 12.2, 13.0 and 13.1. Runtime support also depends on the
GPU and driver. Use `ffmpeg -h encoder=hevc_nvenc`, or substitute
`h264_nvenc` or `av1_nvenc`, to list the options, devices and pixel
formats available in a particular build.

### Hardware input and devices

These encoders accept system-memory frames and CUDA hardware frames
(`AV_PIX_FMT_CUDA`). Builds using SDK 13.1 or newer also accept CUDA array
frames (`AV_PIX_FMT_CUARRAY`). Builds with `d3d11va` support accept
D3D11 hardware frames (`AV_PIX_FMT_D3D11`). The input pixel format and
encoding features must be supported by the selected GPU.

For CUDA decoding followed by encoding, use the input options
`-hwaccel cuda -hwaccel_output_format cuda` to keep decoded frames on
the device. A hardware device can also be created with `-init_hw_device`
and supplied to the encoder, directly or through its hardware frames context.
For system-memory input without a supplied hardware device, the encoder
option `gpu` selects the device. See its entry under
nvenc\_other\_options below.

### Generic options

Several generic encoding options are mapped to NVENC settings. The bitrate
options `b`, `maxrate` and `bufsize` set the average
bitrate, the maximum bitrate and the VBV buffer size; the NVENC default for
`b` is `2M`. `g` sets the GOP length, with 0 requesting
intra-only encoding. `bf` sets the number of B-frames between
non-B-frames. `refs` sets the number of reference frames in each
reference list. `g` and `bf` default to `-1` and
`refs` defaults to 0; these defaults leave the values of the preset
unchanged.

The generic `qmin` and `qmax` options are honoured in VBR mode
with a warning; API users should set the encoder options of the same names
listed below instead.

Only applications calling the libavcodec API can change
`AVCodecContext.bit_rate`, `AVCodecContext.rc_max_rate` and
`AVCodecContext.rc_buffer_size` during encoding. The encoder checks
these fields before encoding each frame. When dynamic bitrate changes are
supported and rate control is not `constqp`, changed positive values
trigger reconfiguration, reset the encoder and force an IDR.
A change to the display aspect ratio also triggers reconfiguration.

### Common options

The following option names are shared by all three encoders. Differences in
values and build requirements are noted below. Boolean options accept 0
(disabled) and 1 (enabled), unless otherwise stated.

#### Presets and tuning

- preset *integer*
  Select the encoding preset using a named value from the table (recommended)
  or its integer. The range is `0` to `9`; the default is
  `p4` (6).

  - slow
    Deprecated alias for high quality with two passes (0).
  - medium
    Deprecated alias for high quality with one pass (1).
  - fast
    Deprecated alias for high performance with one pass (2).
  - p1
    Fastest, lowest quality (3).
  - p2
    Faster, lower quality (4).
  - p3
    Fast, low quality (5).
  - p4
    Medium (6); the default.
  - p5
    Slow, good quality (7).
  - p6
    Slower, better quality (8).
  - p7
    Slowest, best quality (9).

Use `p1` through `p7` with `tune` and `multipass`
instead of the deprecated aliases.

- tune *integer*
  Select encoding tuning using a named value from the table (recommended)
  or its integer. The default is `hq` (1).

H.264 accepts `1` to `4`; HEVC and AV1 also expose `uhq` when
built with the required SDK.

- hq
  High quality (1).
- ll
  Low latency (2).
- ull
  Ultra low latency (3).
- lossless
  Lossless (4).
- uhq
  Ultra high quality (5).

HEVC requires SDK 12.2 or newer; AV1 requires SDK 13.0 or newer. Not available
for H.264.

#### Rate control

- rc *integer*
  Override preset rate control using a named value from the table
  (recommended) or its integer. The range is `-1` to `INT_MAX`;
  the default is `-1` (no explicit override).

  - constqp
    Constant QP (0).
  - vbr
    Variable bitrate (1).
  - cbr
    Constant bitrate (2).

- multipass *integer*
  Select multipass encoding using a named value from the table (recommended)
  or its integer. The range is `0` to `2`; the default is
  `disabled` (0).

  - disabled
    Single pass (0).
  - qres
    Two passes, with the first pass at quarter resolution (1).
  - fullres
    Two passes, with the first pass at full resolution (2).

- cq *float*
  Set the target quality for constant quality mode in VBR rate control.
  The default is 0 (automatic).

The range is `0` to `51` for H.264 and HEVC, or `0` to
`63` for AV1.

- qp *integer*
  Set the constant quantization parameter. The default is `-1` (unset).

The range is `-1` to `51` for H.264 and HEVC, or `-1` to
`255` for AV1.

- init\_qpP *integer*
- init\_qpB *integer*
- init\_qpI *integer*
  Set the initial QP for P-, B- and I-frames, respectively. Each defaults to
  `-1` (unset).

The range is `-1` to `51` for H.264 and HEVC, or `-1` to
`255` for AV1.

- qmin *integer*
- qmax *integer*
  Set the minimum and maximum QP used for rate control. Each defaults to
  `-1` (unset).

The range is `-1` to `51` for H.264 and HEVC, or `-1` to
`255` for AV1.

- qp\_cb\_offset *integer*

- qp\_cr\_offset *integer*
  Set the chroma QP offsets for the Cb and Cr channels, respectively. Each
  accepts `-12` to `12` and defaults to 0.

- strict\_gop *boolean*
  Minimize GOP-to-GOP rate fluctuations. The default is 0.

- ldkfs *integer*
  Set the low-delay keyframe scale, which specifies the scene-change frame
  size increase allowed with a single-frame VBV buffer and CBR. The range is
  `0` to `255` and the default is 0.

- cbr\_padding *boolean*
  Pad the bitstream to prevent the bitrate falling below the target in CBR
  mode. The default is 0.

#### Lookahead, adaptive quantization and B-frames

- rc-lookahead *integer*
  Set the number of frames to look ahead for rate control. The range is `0`
  to `INT_MAX` and the default is 0.

- lookahead\_level *integer*
  Set the lookahead level using a named value from the table (recommended)
  or its integer. Higher levels may improve quality at the expense of
  performance. Requires SDK 12.2 or newer. The range is `-1` to
  `15`; the default is `-1` (no override).

  - 0
  - 1
  - 2
  - 3
    Select the corresponding lookahead level.
  - auto
    Automatic selection (15).

- no-scenecut *boolean*
  Disable adaptive I-frame insertion at scene cuts when lookahead is enabled.
  The default is 0.

- b\_adapt *boolean*
  Enable adaptive B-frame decisions when lookahead is enabled. The default is 1.

- spatial-aq *boolean*
  Enable spatial adaptive quantization. The default is 0.

- temporal-aq *boolean*
  Enable temporal adaptive quantization. The default is 0.

- aq-strength *integer*
  Set spatial adaptive quantization strength when `spatial-aq` is
  enabled, from `1` (low) to `15` (aggressive). The default is 8.

- b\_ref\_mode *integer*
  Select the use of B-frames as references using a named value from the table
  (recommended) or its integer. The default is `-1` (no override).

H.264 and HEVC accept `-1` to `2`. AV1 accepts `-1` to
`4` with SDK 13.1 or newer, or `-1` to `2` with older headers.

- disabled
  Do not use B-frames as references (0).
- each
  Use each B-frame as a reference (1).
- middle
  For H.264 and HEVC, use only half the B-frames as references (2).

For AV1, use every other B-frame as an Altref2 reference (2), except the last
in the Altref interval.

- hierarchical
  Use B-frames as references hierarchically (4).

AV1 only; requires SDK 13.1 or newer.

- weighted\_pred *integer*
  Enable weighted prediction with 1, or disable it with 0 (the default).

This is a boolean option for AV1.

- tf\_level *integer*
  Set temporal filtering strength. The range is `-1` to `INT_MAX`; the
  default is `-1` (no override).

Requires SDK 12.2 or newer for HEVC, or SDK 13.0 or newer for H.264 and AV1.

- 0
- 4
  Select the corresponding temporal filtering strength.

#### SEI and side data

- extra\_sei *boolean*
  Pass extra frame side data. The default is 1.

H.264 and HEVC use SEI payloads; AV1 uses metadata OBUs. This gates the
payload array used for `a53cc`, HEVC and AV1 `s12m_tc`, and
H.264 and HEVC `udu_sei`.

- a53cc *boolean*
  Use `AV_FRAME_DATA_A53_CC` side data for A53 closed captions when
  available. Requires `extra_sei`. The default is 1.

H.264 and HEVC carry it in ITU-T T.35 registered user-data SEI;
AV1 uses an ITU-T T.35 metadata OBU.

- s12m\_tc *boolean*
  Use `AV_FRAME_DATA_S12M_TIMECODE` side data when available.
  The default is 1.

H.264 uses picture timing and requires SDK 12.2 or newer; HEVC uses timecode
SEI; AV1 uses timecode metadata OBUs. The HEVC and AV1 paths require
`extra_sei`; the H.264 path is independent of it.

With SDK 13.0 or newer, HEVC and AV1 also support mastering-display and
content-light-level metadata. The corresponding
`AV_FRAME_DATA_MASTERING_DISPLAY_METADATA` and
`AV_FRAME_DATA_CONTENT_LIGHT_LEVEL` entries in
`AVCodecContext.decoded_side_data` enable output at initialization.
Frame side data supplies per-frame values, falling back to those stream
values when absent. This path is independent of `extra_sei`.

<a id="nvencotheroptions"></a>

#### Other common options

- level *integer*
  Set the encoding level restriction using a named value (recommended) or
  its integer. The tables below list the values, numeric ranges and default
  integers for each codec. The default is `auto` (0 for H.264 and HEVC,
  24 for AV1).

- gpu *integer*
  Select the NVENC-capable GPU for system-memory input without a supplied
  hardware device using a named value from the table (recommended) or its
  integer. Device indices start at 0. The range is `-2` to
  `INT_MAX` and the default is `any` (-1).

  - list
    List the available devices (-2).
  - any
    Use the first available device (-1).

- surfaces *integer*
  Set the number of concurrent surfaces, from `0` to `64`. The default
  is 0 (automatic).

- delay *integer*
  Delay frame output by the specified number of frames, from `0` to
  `INT_MAX`. The default is `INT_MAX`; the actual delay is limited
  by the number of surfaces.

- rgb\_mode *integer*
  Select how packed RGB input is handled using a named value from the table
  (recommended) or its integer. The range is `0` to `INT_MAX`;
  the default is `yuv420` (1).

  - disabled
    Reject packed RGB input (0).
  - yuv420
    Convert to YUV 4:2:0 (1).
  - yuv444
    Convert to YUV 4:4:4 (2).

- highbitdepth *boolean*
  Enable 10-bit encoding for 8-bit input. The default is 0.

For H.264 this requires SDK 13.0 or newer.

- forced-idr *boolean*
  When forcing keyframes, force IDR frames. The range is `-1` to `1` and
  the default is 0. A value of `-1` leaves the picture-type decision to
  the encoder.

- zerolatency *boolean*
  Request zero-latency operation with no reordering delay. The default is 0.

- nonref\_p *boolean*
  Enable automatic insertion of non-reference P-frames. The default is 0.

- dpb\_size *integer*
  Set the decoded picture buffer size, from `0` to `INT_MAX`. The
  default is 0 (automatic).

- intra-refresh *boolean*
  Use periodic intra refresh instead of IDR frames. The default is 0.

### H.264 and HEVC options

The following options are available for `h264_nvenc` and
`hevc_nvenc` only.

- aud *boolean*
  Use access unit delimiters. The default is 0.

- bluray-compat *boolean*
  Enable Blu-ray compatibility workarounds. The default is 0.

- udu\_sei *boolean*
  Pass `AV_FRAME_DATA_SEI_UNREGISTERED` frame side data as unregistered
  user-data SEI. Requires `extra_sei`. The default is 0.

- single-slice-intra-refresh *boolean*
  Use single-slice intra refresh. This also enables `intra-refresh`.
  The default is 0.

- max\_slice\_size *integer*
  Set the maximum encoded slice size in bytes, from `0` to `INT_MAX`.
  The default is 0 (no override).

- constrained-encoding *boolean*
  Enable constrained-frame encoding, making each slice in a constrained
  picture independent of the other slices. The default is 0.

- reorder\_delay *integer*
  Set the reorder delay in frames used to generate DTS, since NVENC does not
  report decoding timestamps. This only affects the generated timestamps; the
  number of B-frames is set by `bf`. A value below the real reorder
  depth makes DTS non-monotonic, and a larger value lowers every DTS by the
  excess frames. The range is from `-2` to `16`. The default is
  `auto`.

  - auto
    Use the number of B-frames between two non-B-frames that the encoder is
    configured with, which comes from `bf` or else from the preset. The
    value is doubled when encoding MV-HEVC and limited to `16`.
  - skip
    Leave DTS unset.

### HEVC and AV1 options

The following option is available for `hevc_nvenc` and
`av1_nvenc` only.

- split\_encode\_mode *integer*
  Set split-frame encoding mode using a named value from the table
  (recommended) or its integer. Requires SDK 12.1 or newer. The range is
  `0` to `15` and the default is `auto` (0).

  - auto
    Enable or disable it according to the preset and tuning (0).
  - forced
    Enable it with the number of horizontal strips selected by the driver (1).
  - 2
    Force two horizontal strips when more than one NVENC engine is available (2).
  - 3
    Force three horizontal strips when more than two NVENC engines are
    available (3).
  - 4
    Force four horizontal strips when more than three NVENC engines are
    available (4). Requires SDK 13.0 or newer.
  - disabled
    Disable split encoding (15).

### H.264 options

- profile *integer*
  Set the H.264 profile using a named value from the table (recommended)
  or its integer. The default is `high` (2).

  - baseline
    baseline profile (0).
  - main
    main profile (1).
  - high
    high profile (2).
  - high10
    high10 profile (3).
  - high422
    high422 profile (4).
  - high444p
    high444p profile (5).

The `high10` and `high422` values require SDK 13.0 or newer.
With headers older than SDK 13.0, `high444p` has integer value 3
instead of 5.

- level *integer*
  Set the H.264 level restriction using a named value from the table
  (recommended) or its integer. The range is `0` to `62`; the
  default is `auto` (0).

  - auto
    Automatic selection (0).
  - 1b
    Level 1b (9).
  - 1.0b
    Level 1.0b (9).
  - 1
    Level 1 (10).
  - 1.0
    Level 1.0 (10).
  - 1.1
    Level 1.1 (11).
  - 1.2
    Level 1.2 (12).
  - 1.3
    Level 1.3 (13).
  - 2
    Level 2 (20).
  - 2.0
    Level 2.0 (20).
  - 2.1
    Level 2.1 (21).
  - 2.2
    Level 2.2 (22).
  - 3
    Level 3 (30).
  - 3.0
    Level 3.0 (30).
  - 3.1
    Level 3.1 (31).
  - 3.2
    Level 3.2 (32).
  - 4
    Level 4 (40).
  - 4.0
    Level 4.0 (40).
  - 4.1
    Level 4.1 (41).
  - 4.2
    Level 4.2 (42).
  - 5
    Level 5 (50).
  - 5.0
    Level 5.0 (50).
  - 5.1
    Level 5.1 (51).
  - 5.2
    Level 5.2 (52).
  - 6.0
    Level 6.0 (60).
  - 6.1
    Level 6.1 (61).
  - 6.2
    Level 6.2 (62).

- coder *integer*
  Set the entropy coder using a named value from the table (recommended)
  or its integer. The range is `-1` to `2`; the default is
  `default` (-1).

  - default
    Leave the preset entropy coding mode unchanged (-1).
  - auto
    Automatic selection (0).
  - cabac
  - ac
    CABAC (1).
  - cavlc
  - vlc
    CAVLC (2).

### HEVC options

- profile *integer*
  Set the HEVC profile using a named value from the table (recommended)
  or its integer. The default is `main` (0).

  - main
    main profile (0).
  - main10
    main10 profile (1).
  - rext
    rext profile (2).
  - mv
    mv profile (3).

The `mv` value requires SDK 13.0 or newer.

- level *integer*
  Set the HEVC level restriction using a named value from the table
  (recommended) or its integer. The range is `0` to `186`; the
  default is `auto` (0).

  - auto
    Automatic selection (0).
  - 1
    Level 1 (30).
  - 1.0
    Level 1.0 (30).
  - 2
    Level 2 (60).
  - 2.0
    Level 2.0 (60).
  - 2.1
    Level 2.1 (63).
  - 3
    Level 3 (90).
  - 3.0
    Level 3.0 (90).
  - 3.1
    Level 3.1 (93).
  - 4
    Level 4 (120).
  - 4.0
    Level 4.0 (120).
  - 4.1
    Level 4.1 (123).
  - 5
    Level 5 (150).
  - 5.0
    Level 5.0 (150).
  - 5.1
    Level 5.1 (153).
  - 5.2
    Level 5.2 (156).
  - 6
    Level 6 (180).
  - 6.0
    Level 6.0 (180).
  - 6.1
    Level 6.1 (183).
  - 6.2
    Level 6.2 (186).

- tier *integer*
  Set the HEVC encoding tier using a named value from the table (recommended)
  or its integer. The range is `0` to `1`; the default is
  `main` (0).

  - main
    Main tier (0).
  - high
    High tier (1).

- unidir\_b *boolean*
  Enable unidirectional B-frames. Requires SDK 12.2 or newer. The default is 0.

### AV1 options

- level *integer*
  Set the AV1 level restriction using a named value from the table
  (recommended) or its integer. The range is `0` to `24`; the
  default is `auto` (24).

  - 2
    Level 2 (0).
  - 2.0
    Level 2.0 (0).
  - 2.1
    Level 2.1 (1).
  - 2.2
    Level 2.2 (2).
  - 2.3
    Level 2.3 (3).
  - 3
    Level 3 (4).
  - 3.0
    Level 3.0 (4).
  - 3.1
    Level 3.1 (5).
  - 3.2
    Level 3.2 (6).
  - 3.3
    Level 3.3 (7).
  - 4
    Level 4 (8).
  - 4.0
    Level 4.0 (8).
  - 4.1
    Level 4.1 (9).
  - 4.2
    Level 4.2 (10).
  - 4.3
    Level 4.3 (11).
  - 5
    Level 5 (12).
  - 5.0
    Level 5.0 (12).
  - 5.1
    Level 5.1 (13).
  - 5.2
    Level 5.2 (14).
  - 5.3
    Level 5.3 (15).
  - 6
    Level 6 (16).
  - 6.0
    Level 6.0 (16).
  - 6.1
    Level 6.1 (17).
  - 6.2
    Level 6.2 (18).
  - 6.3
    Level 6.3 (19).
  - 7
    Level 7 (20).
  - 7.0
    Level 7.0 (20).
  - 7.1
    Level 7.1 (21).
  - 7.2
    Level 7.2 (22).
  - 7.3
    Level 7.3 (23).
  - auto
    Automatic selection (24).

- tier *integer*
  Set the AV1 encoding tier, from `0` to `1`. The default is 0.

  - 0
    Tier 0.
  - 1
    Tier 1.

- tile-rows *integer*

- tile-columns *integer*
  Set the number of tile rows and columns, respectively. Each accepts
  `-1` to `64` and defaults to `-1` (no override).

- timing-info *boolean*
  Include timing information in sequence and frame headers. The default is 0.

## png

PNG image encoder.

### Options

- compression\_level
  Sets the compression level, from 0 to 9(default)

### Private options

- dpi *integer*
  Set physical density of pixels, in dots per inch, unset by default
- dpm *integer*
  Set physical density of pixels, in dots per meter, unset by default
- pred *method*
  Set prediction method (none, sub, up, avg, paeth, mixed), default is paeth

## ProRes

Apple ProRes encoder.

FFmpeg contains 2 ProRes encoders, the prores-aw and prores-ks encoder.
The used encoder can be chosen with the `-vcodec` option.

### Private Options for prores-ks

- profile *integer*
  Select the ProRes profile to encode
  - proxy
  - lt
  - standard
  - hq
  - 4444
  - 4444xq

- quant\_mat *integer*
  Select quantization matrix.
  - auto
  - default
  - proxy
  - lt
  - standard
  - hq
    If set to *auto*, the matrix matching the profile will be picked.
    If not set, the matrix providing the highest quality, *default*, will be
    picked.

- bits\_per\_mb *integer*
  How many bits to allot for coding one macroblock. Different profiles use
  between 200 and 2400 bits per macroblock, the maximum is 8000.

- mbs\_per\_slice *integer*
  Number of macroblocks in each slice (1-8); the default value (8)
  should be good in almost all situations.

- vendor *string*
  Override the 4-byte vendor ID.
  A custom vendor ID like *apl0* would claim the stream was produced by
  the Apple encoder.

- alpha\_bits *integer*
  Specify number of bits for alpha component.
  Possible values are *0*, *8* and *16*.
  Use *0* to disable alpha plane coding.

### Speed considerations

In the default mode of operation the encoder has to honor frame constraints
(i.e. not produce frames with size bigger than requested) while still making
output picture as good as possible.
A frame containing a lot of small details is harder to compress and the encoder
would spend more time searching for appropriate quantizers for each slice.

Setting a higher `bits_per_mb` limit will improve the speed.

For the fastest encoding speed set the `qscale` parameter (4 is the
recommended value) and do not set a size constraint.

## QSV Encoders

The family of Intel QuickSync Video encoders (MPEG-2, H.264, HEVC, JPEG/MJPEG,
VP9, AV1)

### Ratecontrol Method

## The ratecontrol method is selected as follows:

When `global_quality` is specified, a quality-based mode is used.
Specifically this means either
------------------------------

*CQP* - constant quantizer scale, when the `qscale` codec flag is
also set (the `-qscale` ffmpeg option).

-

*LA\_ICQ* - intelligent constant quality with lookahead, when the
`look_ahead` option is also set.

-

*ICQ* -- intelligent constant quality otherwise. For the ICQ modes, global
quality range is 1 to 51, with 1 being the best quality.

-

Otherwise when the desired average bitrate is specified with the `b`
option, a bitrate-based mode is used.
-------------------------------------

*LA* - VBR with lookahead, when the `look_ahead` option is specified.

-

*VCM* - video conferencing mode, when the `vcm` option is set.

-

*CBR* - constant bitrate, when `maxrate` is specified and equal to
the average bitrate.

-

*VBR* - variable bitrate, when `maxrate` is specified, but is higher
than the average bitrate.

-

*AVBR* - average VBR mode, when `maxrate` is not specified, both
`avbr_accuracy` and `avbr_convergence` are set to non-zero. This
mode is available for H264 and HEVC on Windows.

-

Otherwise the default ratecontrol method *CQP* is used.

Note that depending on your system, a different mode than the one you specified
may be selected by the encoder. Set the verbosity level to *verbose* or
higher to see the actual settings used by the QSV runtime.

### Global Options -> MSDK Options

Additional libavcodec global options are mapped to MSDK options as follows:

-

`g/gop_size` -> `GopPicSize`

-

`bf/max_b_frames`+1 -> `GopRefDist`

-

`rc_init_occupancy/rc_initial_buffer_occupancy` ->
`InitialDelayInKB`

-

`slices` -> `NumSlice`

-

`refs` -> `NumRefFrame`

-

`b_strategy/b_frame_strategy` -> `BRefType`

-

`cgop/CLOSED_GOP` codec flag -> `GopOptFlag`

-

For the *CQP* mode, the `i_qfactor/i_qoffset` and
`b_qfactor/b_qoffset` set the difference between *QPP* and *QPI*,
and *QPP* and *QPB* respectively.

-

Setting the `coder` option to the value *vlc* will make the H.264
encoder use CAVLC instead of CABAC.

### Common Options

Following options are used by all qsv encoders.

- *async\_depth*
  Specifies how many asynchronous operations an application performs
  before the application explicitly synchronizes the result. If zero,
  the value is not specified.

- *preset*
  This option itemizes a range of choices from veryfast (best speed) to veryslow
  (best quality).
  - veryfast
  - faster
  - fast
  - medium
  - slow
  - slower
  - veryslow

- *forced\_idr*
  Forcing I frames as IDR frames.

- *low\_power*
  For encoders set this flag to ON to reduce power consumption and GPU usage.

### Runtime Options

Following options can be used during qsv encoding.

- *global\_quality*

- *i\_quant\_factor*

- *i\_quant\_offset*

- *b\_quant\_factor*

- *b\_quant\_offset*
  Supported in h264\_qsv and hevc\_qsv.
  Change these value to reset qsv codec's qp configuration.

- *max\_frame\_size*
  Supported in h264\_qsv and hevc\_qsv.
  Change this value to reset qsv codec's MaxFrameSize configuration.

- *gop\_size*
  Change this value to reset qsv codec's gop configuration.

- *int\_ref\_type*

- *int\_ref\_cycle\_size*

- *int\_ref\_qp\_delta*

- *int\_ref\_cycle\_dist*
  Supported in h264\_qsv and hevc\_qsv.
  Change these value to reset qsv codec's Intra Refresh configuration.

- *qmax*

- *qmin*

- *max\_qp\_i*

- *min\_qp\_i*

- *max\_qp\_p*

- *min\_qp\_p*

- *max\_qp\_b*

- *min\_qp\_b*
  Supported in h264\_qsv.
  Change these value to reset qsv codec's max/min qp configuration.

- *low\_delay\_brc*
  Supported in h264\_qsv, hevc\_qsv and av1\_qsv.
  Change this value to reset qsv codec's low\_delay\_brc configuration.

- *framerate*
  Change this value to reset qsv codec's framerate configuration.

- *bit\_rate*

- *rc\_buffer\_size*

- *rc\_initial\_buffer\_occupancy*

- *rc\_max\_rate*
  Change these value to reset qsv codec's bitrate control configuration.

- *pic\_timing\_sei*
  Supported in h264\_qsv and hevc\_qsv.
  Change this value to reset qsv codec's pic\_timing\_sei configuration.

- *qsv\_params*
  Set QSV encoder parameters as a colon-separated list of key-value pairs.

The `qsv_params` should be formatted as `key1=value1:key2=value2:...`.

These parameters are passed directly to the underlying Intel Quick Sync Video (QSV) encoder using the MFXSetParameter function.

Example:

```text
ffmpeg -i input.mp4 -c:v h264_qsv -qsv_params "CodingOption1=1:CodingOption2=2" output.mp4
```

This option allows fine-grained control over various encoder-specific settings provided by the QSV encoder.

### H264 options

These options are used by h264\_qsv

- *extbrc*
  Extended bitrate control.

- *recovery\_point\_sei*
  Set this flag to insert the recovery point SEI message at the beginning of every
  intra refresh cycle.

- *rdo*
  Enable rate distortion optimization.

- *max\_frame\_size*
  Maximum encoded frame size in bytes.

- *max\_frame\_size\_i*
  Maximum encoded frame size for I frames in bytes. If this value is set as larger
  than zero, then for I frames the value set by max\_frame\_size is ignored.

- *max\_frame\_size\_p*
  Maximum encoded frame size for P frames in bytes. If this value is set as larger
  than zero, then for P frames the value set by max\_frame\_size is ignored.

- *max\_slice\_size*
  Maximum encoded slice size in bytes.

- *bitrate\_limit*
  Toggle bitrate limitations.
  Modifies bitrate to be in the range imposed by the QSV encoder. Setting this
  flag off may lead to violation of HRD conformance. Mind that specifying bitrate
  below the QSV encoder range might significantly affect quality. If on this
  option takes effect in non CQP modes: if bitrate is not in the range imposed
  by the QSV encoder, it will be changed to be in the range.

- *mbbrc*
  Setting this flag enables macroblock level bitrate control that generally
  improves subjective visual quality. Enabling this flag may have negative impact
  on performance and objective visual quality metric.

- *low\_delay\_brc*
  Setting this flag turns on or off LowDelayBRC feature in qsv plugin, which provides
  more accurate bitrate control to minimize the variance of bitstream size frame
  by frame. Value: -1-default 0-off 1-on

- *adaptive\_i*
  This flag controls insertion of I frames by the QSV encoder. Turn ON this flag
  to allow changing of frame type from P and B to I.

- *adaptive\_b*
  This flag controls changing of frame type from B to P.

- *p\_strategy*
  Enable P-pyramid: 0-default 1-simple 2-pyramid(bf need to be set to 0).

- *b\_strategy*
  This option controls usage of B frames as reference.

- *dblk\_idc*
  This option disable deblocking. It has value in range 0\~2.

- *cavlc*
  If set, CAVLC is used; if unset, CABAC is used for encoding.

- *vcm*
  Video conferencing mode, please see ratecontrol method.

- *idr\_interval*
  Distance (in I-frames) between IDR frames.

- *pic\_timing\_sei*
  Insert picture timing SEI with pic\_struct\_syntax element.

- *single\_sei\_nal\_unit*
  Put all the SEI messages into one NALU.

- *max\_dec\_frame\_buffering*
  Maximum number of frames buffered in the DPB.

- *look\_ahead*
  Use VBR algorithm with look ahead.

- *look\_ahead\_depth*
  Depth of look ahead in number frames.

- *look\_ahead\_downsampling*
  Downscaling factor for the frames saved for the lookahead analysis.
  - unknown
  - auto
  - off
  - 2x
  - 4x

- *int\_ref\_type*
  Specifies intra refresh type. The major goal of intra refresh is improvement of
  error resilience without significant impact on encoded bitstream size caused by
  I frames. The SDK encoder achieves this by encoding part of each frame in
  refresh cycle using intra MBs. *none* means no refresh. *vertical* means
  vertical refresh, by column of MBs. *horizontal* means horizontal refresh,
  by rows of MBs. *slice* means horizontal refresh by slices without
  overlapping. In case of *slice*, in\_ref\_cycle\_size is ignored. To enable
  intra refresh, B frame should be set to 0.

- *int\_ref\_cycle\_size*
  Specifies number of pictures within refresh cycle starting from 2. 0 and 1 are
  invalid values.

- *int\_ref\_qp\_delta*
  Specifies QP difference for inserted intra MBs. This is signed value in
  \[-51, 51] range if target encoding bit-depth for luma samples is 8 and this
  range is \[-63, 63] for 10 bit-depth or \[-75, 75] for 12 bit-depth respectively.

- *int\_ref\_cycle\_dist*
  Distance between the beginnings of the intra-refresh cycles in frames.

- *profile*
  - unknown
  - baseline
  - main
  - high

- *a53cc*
  Use A53 Closed Captions (if available).

- *aud*
  Insert the Access Unit Delimiter NAL.

- *mfmode*
  Multi-Frame Mode.
  - off
  - auto

- *repeat\_pps*
  Repeat pps for every frame.

- *max\_qp\_i*
  Maximum video quantizer scale for I frame.

- *min\_qp\_i*
  Minimum video quantizer scale for I frame.

- *max\_qp\_p*
  Maximum video quantizer scale for P frame.

- *min\_qp\_p*
  Minimum video quantizer scale for P frame.

- *max\_qp\_b*
  Maximum video quantizer scale for B frame.

- *min\_qp\_b*
  Minimum video quantizer scale for B frame.

- *scenario*
  Provides a hint to encoder about the scenario for the encoding session.
  - unknown
  - displayremoting
  - videoconference
  - archive
  - livestreaming
  - cameracapture
  - videosurveillance
  - gamestreaming
  - remotegaming

- *avbr\_accuracy*
  Accuracy of the AVBR ratecontrol (unit of tenth of percent).

- *avbr\_convergence*
  Convergence of the AVBR ratecontrol (unit of 100 frames)

The parameters *avbr\_accuracy* and *avbr\_convergence* are for the
average variable bitrate control (AVBR) algorithm.
The algorithm focuses on overall encoding quality while meeting the specified
bitrate, *target\_bitrate*, within the accuracy range *avbr\_accuracy*,
after a *avbr\_Convergence* period. This method does not follow HRD and the
instant bitrate is not capped or padded.

- *skip\_frame*
  Use per-frame metadata "qsv\_skip\_frame" to skip frame when encoding. This option
  defines the usage of this metadata.
  - no\_skip
    Frame skipping is disabled.
  - insert\_dummy
    Encoder inserts into bitstream frame where all macroblocks are encoded as
    skipped.
  - insert\_nothing
    Similar to insert\_dummy, but encoder inserts nothing into bitstream. The skipped
    frames are still used in brc. For example, gop still include skipped frames, and
    the frames after skipped frames will be larger in size.
  - brc\_only
    skip\_frame metadata indicates the number of missed frames before the current
    frame.

### HEVC Options

These options are used by hevc\_qsv

- *extbrc*
  Extended bitrate control.

- *recovery\_point\_sei*
  Set this flag to insert the recovery point SEI message at the beginning of every
  intra refresh cycle.

- *rdo*
  Enable rate distortion optimization.

- *max\_frame\_size*
  Maximum encoded frame size in bytes.

- *max\_frame\_size\_i*
  Maximum encoded frame size for I frames in bytes. If this value is set as larger
  than zero, then for I frames the value set by max\_frame\_size is ignored.

- *max\_frame\_size\_p*
  Maximum encoded frame size for P frames in bytes. If this value is set as larger
  than zero, then for P frames the value set by max\_frame\_size is ignored.

- *max\_slice\_size*
  Maximum encoded slice size in bytes.

- *mbbrc*
  Setting this flag enables macroblock level bitrate control that generally
  improves subjective visual quality. Enabling this flag may have negative impact
  on performance and objective visual quality metric.

- *low\_delay\_brc*
  Setting this flag turns on or off LowDelayBRC feature in qsv plugin, which provides
  more accurate bitrate control to minimize the variance of bitstream size frame
  by frame. Value: -1-default 0-off 1-on

- *adaptive\_i*
  This flag controls insertion of I frames by the QSV encoder. Turn ON this flag
  to allow changing of frame type from P and B to I.

- *adaptive\_b*
  This flag controls changing of frame type from B to P.

- *p\_strategy*
  Enable P-pyramid: 0-default 1-simple 2-pyramid(bf need to be set to 0).

- *b\_strategy*
  This option controls usage of B frames as reference.

- *dblk\_idc*
  This option disable deblocking. It has value in range 0\~2.

- *idr\_interval*
  Distance (in I-frames) between IDR frames.
  - begin\_only
    Output an IDR-frame only at the beginning of the stream.

- *load\_plugin*
  A user plugin to load in an internal session.
  - none
  - hevc\_sw
  - hevc\_hw

- *load\_plugins*
  A :-separate list of hexadecimal plugin UIDs to load in
  an internal session.

- *look\_ahead\_depth*
  Depth of look ahead in number frames, available when extbrc option is enabled.

- *profile*
  Set the encoding profile (scc requires libmfx >= 1.32).

  - unknown
  - main
  - main10
  - mainsp
  - rext
  - scc

- *tier*
  Set the encoding tier (only level >= 4 can support high tier).
  This option only takes effect when the level option is specified.

  - main
  - high

- *gpb*
  1: GPB (generalized P/B frame)

0: regular P frame.

- *tile\_cols*
  Number of columns for tiled encoding.

- *tile\_rows*
  Number of rows for tiled encoding.

- *aud*
  Insert the Access Unit Delimiter NAL.

- *pic\_timing\_sei*
  Insert picture timing SEI with pic\_struct\_syntax element.

- *transform\_skip*
  Turn this option ON to enable transformskip. It is supported on platform equal
  or newer than ICL.

- *int\_ref\_type*
  Specifies intra refresh type. The major goal of intra refresh is improvement of
  error resilience without significant impact on encoded bitstream size caused by
  I frames. The SDK encoder achieves this by encoding part of each frame in
  refresh cycle using intra MBs. *none* means no refresh. *vertical* means
  vertical refresh, by column of MBs. *horizontal* means horizontal refresh,
  by rows of MBs. *slice* means horizontal refresh by slices without
  overlapping. In case of *slice*, in\_ref\_cycle\_size is ignored. To enable
  intra refresh, B frame should be set to 0.

- *int\_ref\_cycle\_size*
  Specifies number of pictures within refresh cycle starting from 2. 0 and 1 are
  invalid values.

- *int\_ref\_qp\_delta*
  Specifies QP difference for inserted intra MBs. This is signed value in
  \[-51, 51] range if target encoding bit-depth for luma samples is 8 and this
  range is \[-63, 63] for 10 bit-depth or \[-75, 75] for 12 bit-depth respectively.

- *int\_ref\_cycle\_dist*
  Distance between the beginnings of the intra-refresh cycles in frames.

- *max\_qp\_i*
  Maximum video quantizer scale for I frame.

- *min\_qp\_i*
  Minimum video quantizer scale for I frame.

- *max\_qp\_p*
  Maximum video quantizer scale for P frame.

- *min\_qp\_p*
  Minimum video quantizer scale for P frame.

- *max\_qp\_b*
  Maximum video quantizer scale for B frame.

- *min\_qp\_b*
  Minimum video quantizer scale for B frame.

- *scenario*
  Provides a hint to encoder about the scenario for the encoding session.
  - unknown
  - displayremoting
  - videoconference
  - archive
  - livestreaming
  - cameracapture
  - videosurveillance
  - gamestreaming
  - remotegaming

- *avbr\_accuracy*
  Accuracy of the AVBR ratecontrol (unit of tenth of percent).

- *avbr\_convergence*
  Convergence of the AVBR ratecontrol (unit of 100 frames)

The parameters *avbr\_accuracy* and *avbr\_convergence* are for the
average variable bitrate control (AVBR) algorithm.
The algorithm focuses on overall encoding quality while meeting the specified
bitrate, *target\_bitrate*, within the accuracy range *avbr\_accuracy*,
after a *avbr\_Convergence* period. This method does not follow HRD and the
instant bitrate is not capped or padded.

- *skip\_frame*
  Use per-frame metadata "qsv\_skip\_frame" to skip frame when encoding. This option
  defines the usage of this metadata.
  - no\_skip
    Frame skipping is disabled.
  - insert\_dummy
    Encoder inserts into bitstream frame where all macroblocks are encoded as
    skipped.
  - insert\_nothing
    Similar to insert\_dummy, but encoder inserts nothing into bitstream. The skipped
    frames are still used in brc. For example, gop still include skipped frames, and
    the frames after skipped frames will be larger in size.
  - brc\_only
    skip\_frame metadata indicates the number of missed frames before the current
    frame.

### MPEG2 Options

These options are used by mpeg2\_qsv

- *profile*
  - unknown
  - simple
  - main
  - high

### VP9 Options

These options are used by vp9\_qsv

- *profile*
  - unknown
  - profile0
  - profile1
  - profile2
  - profile3

- *tile\_cols*
  Number of columns for tiled encoding (requires libmfx >= 1.29).

- *tile\_rows*
  Number of rows for tiled encoding (requires libmfx  >= 1.29).

### AV1 Options

These options are used by av1\_qsv (requires libvpl).

- *profile*
  - unknown
  - main

- *tile\_cols*
  Number of columns for tiled encoding.

- *tile\_rows*
  Number of rows for tiled encoding.

- *adaptive\_i*
  This flag controls insertion of I frames by the QSV encoder. Turn ON this flag
  to allow changing of frame type from P and B to I.

- *adaptive\_b*
  This flag controls changing of frame type from B to P.

- *b\_strategy*
  This option controls usage of B frames as reference.

- *extbrc*
  Extended bitrate control.

- *look\_ahead\_depth*
  Depth of look ahead in number frames, available when extbrc option is enabled.

- *low\_delay\_brc*
  Setting this flag turns on or off LowDelayBRC feature in qsv plugin, which provides
  more accurate bitrate control to minimize the variance of bitstream size frame
  by frame. Value: -1-default 0-off 1-on

- *max\_frame\_size*
  Set the allowed max size in bytes for each frame. If the frame size exceeds
  the limitation, encoder will adjust the QP value to control the frame size.
  Invalid in CQP rate control mode.

- *max\_frame\_size\_i*
  Maximum encoded frame size for I frames in bytes. If this value is set as larger
  than zero, then for I frames the value set by max\_frame\_size is ignored.

- *max\_frame\_size\_p*
  Maximum encoded frame size for P frames in bytes. If this value is set as larger
  than zero, then for P frames the value set by max\_frame\_size is ignored.

## snow

### Options

- iterative\_dia\_size
  dia size for the iterative motion estimation

## VAAPI encoders

Wrappers for hardware encoders accessible via VAAPI.

These encoders only accept input in VAAPI hardware surfaces.  If you have input
in software frames, use the `hwupload` filter to upload them to the GPU.

## The following standard libavcodec options are used:

## `g` / `gop_size`

## `bf` / `max_b_frames`

`profile`

If not set, this will be determined automatically from the format of the input
frames and the profiles supported by the driver.
------------------------------------------------

## `level`

## `b` / `bit_rate`

## `maxrate` / `rc_max_rate`

## `bufsize` / `rc_buffer_size`

## `rc_init_occupancy` / `rc_initial_buffer_occupancy`

`compression_level`

## Speed / quality tradeoff: higher values are faster / worse quality.

`q` / `global_quality`

## Size / quality tradeoff: higher values are smaller / worse quality.

## `qmin`

## `qmax`

## `i_qfactor` / `i_quant_factor`

## `i_qoffset` / `i_quant_offset`

## `b_qfactor` / `b_quant_factor`

## `b_qoffset` / `b_quant_offset`

`slices`

All encoders support the following options:

- low\_power
  Some drivers/platforms offer a second encoder for some codecs intended to use
  less power than the default encoder; setting this option will attempt to use
  that encoder.  Note that it may support a reduced feature set, so some other
  options may not be available in this mode.

- idr\_interval
  Set the number of normal intra frames between full-refresh (IDR) frames in
  open-GOP mode.  The intra frames are still IRAPs, but will not include global
  headers and may have non-decodable leading pictures.

- b\_depth
  Set the B-frame reference depth.  When set to one (the default), all B-frames
  will refer only to P- or I-frames.  When set to greater values multiple layers
  of B-frames will be present, frames in each layer only referring to frames in
  higher layers.

- async\_depth
  Maximum processing parallelism. Increase this to improve single channel
  performance. This option doesn't work if driver doesn't implement vaSyncBuffer
  function. Please make sure there are enough hw\_frames allocated if a large
  number of async\_depth is used.

- max\_frame\_size
  Set the allowed max size in bytes for each frame. If the frame size exceeds
  the limitation, encoder will adjust the QP value to control the frame size.
  Invalid in CQP rate control mode.

- rc\_mode
  Set the rate control mode to use.  A given driver may only support a subset of
  modes.

Possible modes:

- auto
  Choose the mode automatically based on driver support and the other options.
  This is the default.

- CQP
  Constant-quality.

- CBR
  Constant-bitrate.

- VBR
  Variable-bitrate.

- ICQ
  Intelligent constant-quality.

- QVBR
  Quality-defined variable-bitrate.

- AVBR
  Average variable bitrate.

- blbrc
  Enable block level rate control, which assigns different bitrate block by block.
  Invalid for CQP mode.

Each encoder also has its own specific options:

- av1\_vaapi
  `profile` sets the value of *seq\_profile*.
  `tier` sets the value of *seq\_tier*.
  `level` sets the value of *seq\_level\_idx*.

  - tiles
    Set the number of tiles to encode the input video with, as columns x rows.
    (default is auto, which means use minimal tile column/row number).
  - tile\_groups
    Set tile groups number. All the tiles will be distributed as evenly as possible to
    each tile group. (default is 1).

- h264\_vaapi
  `profile` sets the value of *profile\_idc* and the *constraint\_set*\_flag\*s.
  `level` sets the value of *level\_idc*.

  - coder
    Set entropy encoder (default is *cabac*).  Possible values:

    - ac

    - cabac
      Use CABAC.

    - vlc

    - cavlc
      Use CAVLC.

  - aud
    Include access unit delimiters in the stream (not included by default).

  - sei
    Set SEI message types to include.
    Some combination of the following values:
    - identifier
      Include a *user\_data\_unregistered* message containing information about
      the encoder.
    - timing
      Include picture timing parameters (*buffering\_period* and
      *pic\_timing* messages).
    - recovery\_point
      Include recovery points where appropriate (*recovery\_point* messages).

- hevc\_vaapi
  `profile` and `level` set the values of
  *general\_profile\_idc* and *general\_level\_idc* respectively.

  - aud
    Include access unit delimiters in the stream (not included by default).

  - tier
    Set *general\_tier\_flag*.  This may affect the level chosen for the stream
    if it is not explicitly specified.

  - sei
    Set SEI message types to include.
    Some combination of the following values:
    - hdr
      Include HDR metadata if the input frames have it
      (*mastering\_display\_colour\_volume* and *content\_light\_level*
      messages).

  - tiles
    Set the number of tiles to encode the input video with, as columns x rows.
    Larger numbers allow greater parallelism in both encoding and decoding, but
    may decrease coding efficiency.

- mjpeg\_vaapi
  Only baseline DCT encoding is supported.  The encoder always uses the standard
  quantisation and huffman tables - `global_quality` scales the standard
  quantisation table (range 1-100).

For YUV, 4:2:0, 4:2:2 and 4:4:4 subsampling modes are supported.  RGB is also
supported, and will create an RGB JPEG.

- jfif
  Include JFIF header in each frame (not included by default).

- huffman
  Include standard huffman tables (on by default).  Turning this off will save
  a few hundred bytes in each output frame, but may lose compatibility with some
  JPEG decoders which don't fully handle MJPEG.

- mpeg2\_vaapi
  `profile` and `level` set the value of *profile\_and\_level\_indication*.

- vp8\_vaapi
  B-frames are not supported.

`global_quality` sets the *q\_idx* used for non-key frames (range 0-127).

- loop\_filter\_level

- loop\_filter\_sharpness
  Manually set the loop filter parameters.

- vp9\_vaapi
  `global_quality` sets the *q\_idx* used for P-frames (range 0-255).

  - loop\_filter\_level
  - loop\_filter\_sharpness
    Manually set the loop filter parameters.

B-frames are supported, but the output stream is always in encode order rather than display
order.  If B-frames are enabled, it may be necessary to use the `vp9_raw_reorder`
bitstream filter to modify the output stream to display frames in the correct order.

Only normal frames are produced - the `vp9_superframe` bitstream filter may be
required to produce a stream usable with all decoders.

## vbn

Vizrt Binary Image encoder.

This format is used by the broadcast vendor Vizrt for quick texture streaming.
Advanced features of the format such as LZW compression of texture data or
generation of mipmaps are not supported.

### Options

- format *string*
  Sets the texture compression used by the VBN file. Can be *dxt1*,
  *dxt5* or *raw*. Default is *dxt5*.

## vc2

SMPTE VC-2 (previously BBC Dirac Pro). This codec was primarily aimed at
professional broadcasting but since it supports yuv420, yuv422 and yuv444 at
8 (limited range or full range), 10 or 12 bits, this makes it suitable for
other tasks which require low overhead and low compression (like screen
recording).

### Options

- b
  Sets target video bitrate. Usually that's around 1:6 of the uncompressed
  video bitrate (e.g. for 1920x1080 50fps yuv422p10 that's around 400Mbps). Higher
  values (close to the uncompressed bitrate) turn on lossless compression mode.

- field\_order
  Enables field coding when set (e.g. to tt - top field first) for interlaced
  inputs. Should increase compression with interlaced content as it splits the
  fields and encodes each separately.

- wavelet\_depth
  Sets the total amount of wavelet transforms to apply, between 1 and 5 (default).
  Lower values reduce compression and quality. Less capable decoders may not be
  able to handle values of `wavelet_depth` over 3.

- wavelet\_type
  Sets the transform type. Currently only *5\_3* (LeGall) and *9\_7*
  (Deslauriers-Dubuc)
  are implemented, with 9\_7 being the one with better compression and thus
  is the default.

- slice\_width

- slice\_height
  Sets the slice size for each slice. Larger values result in better compression.
  For compatibility with other more limited decoders use `slice_width` of
  32 and `slice_height` of 8.

- tolerance
  Sets the undershoot tolerance of the rate control system in percent. This is
  to prevent an expensive search from being run.

- qm
  Sets the quantization matrix preset to use by default or when `wavelet_depth`
  is set to 5
  -----------

*default*
Uses the default quantization matrix from the specifications, extended with
values for the fifth level. This provides a good balance between keeping detail
and omitting artifacts.

-

*flat*
Use a completely zeroed out quantization matrix. This increases PSNR but might
reduce perception. Use in bogus benchmarks.

-

*color*
Reduces detail but attempts to preserve color at extremely low bitrates.

# Subtitles Encoders

## dvbsub

This codec encodes the bitmap subtitle format that is used in DVB
broadcasts and recordings. The bitmaps are typically embedded in a
container such as MPEG-TS as a separate stream.

### Options

- min\_bpp *integer (2, 4, or 8)*
  Set a minimum bits-per-pixel value for the subtitle color lookup tables.

DVB supports 2, 4, and 8 bits-per-pixel color lookup tables.  This
option enables forcing a particular bits-per-pixel value regardless of
the number of colors.  Since not all players support or properly
support 2 bits-per-pixel, this value defaults to 4.

## dvdsub

This codec encodes the bitmap subtitle format that is used in DVDs.
Typically they are stored in VOBSUB file pairs (\*.idx + \*.sub),
and they can also be used in Matroska files.

### Options

- palette
  Specify the global palette used by the bitmaps.

The format for this option is a string containing 16 24-bits hexadecimal
numbers (without 0x prefix) separated by commas, for example `0d00ee,
ee450d, 101010, eaeaea, 0ce60b, ec14ed, ebff0b, 0d617a, 7b7b7b, d1d1d1,
7b2a0e, 0d950c, 0f007b, cf0dec, cfa80c, 7c127b`.

- even\_rows\_fix
  When set to 1, enable a work-around that makes the number of pixel rows
  even in all subtitles.  This fixes a problem with some players that
  cut off the bottom row if the number is odd.  The work-around just adds
  a fully transparent row if needed.  The overhead is low, typically
  one byte per subtitle on average.

By default, this work-around is disabled.

## lrc

This codec encodes the LRC lyrics format.

### Options

- precision
  Specify the precision of the fractional part of the timestamp. Time base is
  determined based on this value.

Defaults to 2 for centiseconds.

# See Also

ffmpeg(1), ffplay(1), ffprobe(1), libavcodec(3)

# Authors

The FFmpeg developers.

For details about the authorship, see the Git history of the project
(<https://git.ffmpeg.org/ffmpeg>), e.g. by typing the command
`git log` in the FFmpeg source directory, or browsing the
online repository at <https://git.ffmpeg.org/ffmpeg>.

Maintainers for the specific components are listed in the file
`MAINTAINERS` in the source code tree.
