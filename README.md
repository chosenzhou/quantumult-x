# Quantumult X 自定义分流

本仓库维护个人使用的 Quantumult X 自定义分流规则，配合 [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) 的专项规则使用。

## 文件说明

- `rules/custom.list`：补充 AI 服务域名，海外 AI 服务使用 `AI` 策略，DeepSeek 和 Kimi 使用 `direct`。
- `quantumult-x-rules.conf`：本地完整配置，包含个人节点订阅和证书信息，已通过 `.gitignore` 排除，不随仓库发布。
- `README.md`：规则接入与维护说明。

## 分流安排

| 流量 | 策略 |
| --- | --- |
| 自定义海外 AI 服务，以及 OpenAI、Gemini、Claude、Copilot、Civitai | `AI` |
| DeepSeek、Kimi、国内域名和国内 IP | `direct` |
| Discord、X/Twitter、Google Drive、OneDrive、GitHub、Telegram、YouTube 和通用国际网站 | `全球加速` |
| 苹果、微软、数字货币服务 | `苹果服务`、`微软服务`、`数字货币` |
| 广告、运营商劫持、隐私追踪规则 | `reject` |
| 未命中其他规则的流量 | 本地配置中的 `最终兜底` |

AI 采用覆盖优先的安排：部分上游规则包含共享域名或 IP 范围，因此部分非 AI 请求也可能使用 `AI` 策略。Grok / xAI 在自定义列表中指定为 `AI`，X/Twitter 的其他请求使用 `全球加速`。

## 配置方式

以下是远程分流资源片段，需合并到已有配置的 `[filter_remote]` 段中，不是可独立导入的完整配置。先确保 `[policy]` 中存在 `AI`、`全球加速`、`苹果服务`、`微软服务` 和 `数字货币` 策略组，并在客户端选择所需出口。

自定义列表放在专项与通用列表之前，专项列表放在 `Global` 之前；实际匹配还需结合客户端的匹配设置核对。保留以下顺序：

```ini
[filter_remote]
https://raw.githubusercontent.com/chosenzhou/quantumult-x/main/rules/custom.list, tag=自定义分流, update-interval=604800, opt-parser=false, enabled=true
https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/QuantumultX/AdvertisingLite/AdvertisingLite.list, tag=广告拦截, force-policy=reject, update-interval=604800, opt-parser=false, enabled=true
https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/QuantumultX/Hijacking/Hijacking.list, tag=运营商劫持, force-policy=reject, update-interval=604800, opt-parser=false, enabled=true
https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/QuantumultX/OpenAI/OpenAI.list, tag=OpenAI, force-policy=AI, update-interval=604800, opt-parser=false, enabled=true
https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/QuantumultX/Gemini/Gemini.list, tag=Gemini, force-policy=AI, update-interval=604800, opt-parser=false, enabled=true
https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/QuantumultX/Claude/Claude.list, tag=Claude, force-policy=AI, update-interval=604800, opt-parser=false, enabled=true
https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/QuantumultX/Copilot/Copilot.list, tag=Copilot, force-policy=AI, update-interval=604800, opt-parser=false, enabled=true
https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/QuantumultX/Civitai/Civitai.list, tag=Civitai, force-policy=AI, update-interval=604800, opt-parser=false, enabled=true
https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/QuantumultX/Privacy/Privacy.list, tag=隐私保护, force-policy=reject, update-interval=604800, opt-parser=false, enabled=true
https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/QuantumultX/Discord/Discord.list, tag=Discord, force-policy=全球加速, update-interval=604800, opt-parser=false, enabled=true
https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/QuantumultX/Twitter/Twitter.list, tag=Twitter, force-policy=全球加速, update-interval=604800, opt-parser=false, enabled=true
https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/QuantumultX/GoogleDrive/GoogleDrive.list, tag=GoogleDrive, force-policy=全球加速, update-interval=604800, opt-parser=false, enabled=true
https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/QuantumultX/OneDrive/OneDrive.list, tag=OneDrive, force-policy=全球加速, update-interval=604800, opt-parser=false, enabled=true
https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/QuantumultX/Crypto/Crypto.list, tag=数字货币, force-policy=数字货币, update-interval=604800, opt-parser=false, enabled=true
https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/QuantumultX/Apple/Apple.list, tag=苹果服务, force-policy=苹果服务, update-interval=604800, opt-parser=false, enabled=true
https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/QuantumultX/Microsoft/Microsoft.list, tag=微软服务, force-policy=微软服务, update-interval=604800, opt-parser=false, enabled=true
https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/QuantumultX/China/China.list, tag=国内网站, force-policy=direct, update-interval=604800, opt-parser=false, enabled=true
https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/QuantumultX/ChinaIPs/ChinaIPs.list, tag=国内IP池, force-policy=direct, update-interval=604800, opt-parser=false, enabled=true
https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/QuantumultX/GitHub/GitHub.list, tag=GitHub, force-policy=全球加速, update-interval=604800, opt-parser=false, enabled=true
https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/QuantumultX/Telegram/Telegram.list, tag=Telegram, force-policy=全球加速, update-interval=604800, opt-parser=false, enabled=true
https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/QuantumultX/YouTube/YouTube.list, tag=YouTube, force-policy=全球加速, update-interval=604800, opt-parser=false, enabled=true
https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/QuantumultX/Global/Global.list, tag=国际网站, force-policy=全球加速, update-interval=604800, opt-parser=false, enabled=true
```

- `update-interval=604800`：每周自动更新一次，也可在客户端手动刷新。
- `opt-parser=false`：分流列表使用 Quantumult X 原生格式。
- `force-policy`：将上游列表中的规则统一指定到对应策略。自定义列表同时包含 `AI` 和 `direct`，不要为它添加 `force-policy`。

使用 Privacy 列表时，在已有 `[filter_local]` 段中保留以下安全浏览检查例外，避免相应请求被隐私规则拦截：

```ini
host, safebrowsing.googleapis.com, 全球加速
host, safebrowsing.urlsec.qq.com, direct
```

本地配置还包含局域网直连、国内 IP 直连和 `final, 最终兜底` 规则，接入远程资源时应保留这些设置。

## 重写与 MITM

当前本地配置的重写列表和 MITM 域名列表均为空。上述代理分流和按域名/IP 拦截的规则不需要开启重写或 MITM，也不需要为它们安装 CA 证书。直接访问 `google.com` 和 `maps.google.com` 即可。

## 更新自定义规则

修改 `rules/custom.list` 并推送到 `main` 后，客户端会在下次资源更新时获取新规则；需要立即生效时，手动刷新“自定义分流”资源。

完整配置中的节点订阅、证书口令及证书数据仅供本地使用，勿提交或粘贴到公开文档中。
