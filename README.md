# PIX Link Extractor WebUI

只包含 PIX 提链工作台。

## 安装依赖

![RunGoCode交流互助群二维码](../qq-group.jpg)

```powershell
pip install -r requirements.txt
```

## 启动 WebUI

```powershell
python pix_ui.py
```

默认地址：

```text
http://127.0.0.1:8790
```

## 文件说明

- `pix_ui.py`：本地 WebUI 后端，负责启动/停止任务、读取日志。
- `pix_ui.html`：PIX 工作台页面。
- `pix/pix_extract.py`：PIX 提链脚本。
- `pix/pix_link_config.example.json`：命令行配置示例。

## 注意

包内不包含 `token.txt` 和 `proxy_seeds.txt`。首次使用请在页面里填入 token 和代理，启动时会自动保存到 `pix/` 目录。
