# 飞书报名表与多维表格搭建

## 产物目标
为每场活动新建一张多维表格（Base）+ 一张报名表（Form），报名提交自动落表。所有命令用 `--as user`，时区 `Asia/Shanghai`。

## 1. 建 Base 与初始表、字段

`+base-create` 一次建好 Base、首表和字段；`--fields` 首项为主字段（文本）。

默认收集字段（活动未另行指定时沿用）：

| 字段名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| 姓名 | text | 是 | 主字段 |
| 单位 | text | 是 | 学院/部门 |
| 职务 | text | 否 | 职称/职务 |
| 手机 | text | 是 | 普通文本，不强制电话样式 |
| 是否提问 | select | 是 | 选项：`是，希望现场提问` / `否，先旁听交流` |

```bash
lark-cli base +base-create --as user --name "<活动名>报名" --time-zone "Asia/Shanghai" \
  --table-name "<场次>报名" \
  --fields '[{"name":"姓名","type":"text"},{"name":"单位","type":"text"},{"name":"职务","type":"text"},{"name":"手机","type":"text"},{"name":"是否提问","type":"select","options":[{"name":"是，希望现场提问"},{"name":"否，先旁听交流"}]}]'
```

返回记录 `data.base.base_token`；再取表 ID：

```bash
lark-cli base +table-list --base-token "$BASE" --as user --jq '.data.tables[] | {id,name}'
```

## 2. 写样例数据（5 条）

新表默认写 5 条样例，手机号用合法虚构值（13800000001 起），单选只写已有选项；交付时说明样例可直接删除。详见 lark-base 的 Mock 规范。

```bash
lark-cli base +record-batch-create --base-token "$BASE" --table-id "$TBL" --as user \
  --json '{"create_records":[{...},{...}]}'
```

## 3. 建表单并配置

```bash
lark-cli base +form-create --base-token "$BASE" --table-id "$TBL" --as user --name "<活动名>报名"
```

- 读题目基线：`+form-questions-list`，核对 id/title/type/required。
- 必填设置：`+form-questions-update`，姓名/单位/手机/是否提问必填，职务选填。
- 题序：`+view-set-visible-fields --view-id <form_id> --json '{"visible_fields":[...]}'`，顺序与上表一致。

## 4. 开启分享并取链接、二维码

组织内填写（tenant）；若活动面向校外人员再改 `anyone`。

```bash
lark-cli base +form-share-update --base-token "$BASE" --table-id "$TBL" --form-id "$FORM" --as user --enabled=true
lark-cli base +form-share-update --base-token "$BASE" --table-id "$TBL" --form-id "$FORM" --as user --access-scope tenant
lark-cli base +form-share-get --base-token "$BASE" --table-id "$TBL" --form-id "$FORM" --as user --jq '.data | {share_url,access_scope,enabled}'
```

下载二维码 PNG 到本地产物目录 `assets/`：

```bash
lark-cli base +form-share-qrcode-download --base-token "$BASE" --table-id "$TBL" --form-id "$FORM" --as user --output "./assets/form-qrcode.png" --overwrite
```

## 关键 ID 留存清单

执行过程中必须记录并最终交付：`base_token`、`table_id`、`form_id`、`share_url`、Base 链接、二维码本地路径。

## 边界

- 静态 HTML 无后端凭证，前端不能直写多维表格；页面表单校验后跳转飞书官方报名表完成提交，数据自动落表，这是默认且可追溯的链路。
- 不编造品牌、数据、联系方式；缺失的时间/地点在页面与海报中标注「待定（另行通知）」，不留假数值。
