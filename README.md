# LEC 视频模型市场源

包含四个通过 `https://api.lecapi.net/v1` 调用的 ArcReel 声明式视频端点。每个条目使用模型独立的 LEC 公开号，保存定义时不包含 API Key。

当前 ArcReel 声明式协议可以直接表达文本提示、JSON 提交、任务轮询和下载链接提取。本市场源只声明文字生成视频。LEC 图片参考要求先上传临时素材并把句柄放入请求，而声明式端点没有 multipart 上传步骤，因此这些条目不会宣称支持本地图像输入。

正式安装前，需把本目录托管到 ArcReel 支持的 GitHub 市场源或 HTTPS `arcreel-market.json` 地址。
