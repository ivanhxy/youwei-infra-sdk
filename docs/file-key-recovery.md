# 上传响应丢失后的文件找回

状态：已随 SDK `v0.5.0` 发布（调用前需确认目标中台已部署 `GET /api/v1/files/by-idempotency-key` 接口）。

使用上传时相同的 `idempotency_key` 调用 `client.Files.LookupByIdempotencyKey(ctx, key)`。SDK 使用认证应用身份和 `file.read` scope，发出 `GET /api/v1/files/by-idempotency-key?idempotency_key=...`。键按原值进行 URL 编码，不做模糊查询或自动去除空格。

成功返回原文件的 `File` 元数据，涵盖 `UPLOADING`、`ACTIVE`、`FAILED`、`EXPIRED`、`DELETING`、`DELETED`。接口不创建文件、不刷新 STS、不返回上传凭证。没有该应用与键的关联时返回 `NOT_FOUND`；不能用另一个应用的键读取文件。

恢复时先持久记录找回的 file ID，再按状态核对或续传同一个文件。`ACTIVE` 仍需核对版本、大小和实际内容；分片 ETag 不是完整文件 SHA-256。终态失败的旧键不能用于创建新对象；新存储尝试必须使用新的、可审计的键。查找暂时失败不代表上次授权未被接受。
