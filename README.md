# electroexam 更新配置

本仓库只存放「电工模拟考」Android 应用的两个更新配置文件，不含安装包、源代码或其他内容。该应用是个人开发的备考练习工具，与任何考试机构无关；除应用作者本人外，这里的文件对其余访问者没有实际用途。

## update.json

App 启动时读取它，判断是否有新版本。

```json
{
  "versionCode": 2,
  "versionName": "1.1",
  "critical": false,
  "changelog": "本次更新说明。",
  "apkUrl": "https://安装包直链"
}
```

| 字段 | 类型 | 说明 |
|---|---|---|
| versionCode | 整数 | 必须大于用户已装包的 versionCode 才会提示 |
| versionName | 字符串 | 弹窗标题显示的版本名 |
| critical | 布尔 | 为 true 且 apkUrl 非空时变成强制更新，弹窗不可关闭；apkUrl 为空时按普通更新处理 |
| changelog | 字符串 | 弹窗正文 |
| apkUrl | 字符串 | 安装包直链；为空时按钮是「知道了」，不跳转 |

发新版的步骤：把新包传到网盘拿到直链 → versionCode 加一、改 versionName 和 changelog → 把 apkUrl 换成新直链 → 保存。

注意必须是合法 JSON。`"critical": ,` 这类空值会让整份配置失效，App 会视该源不可用，静默改用备源。

## bank.json

App 启动时读取它，`version` 大于设备上的题库版本就整份替换，并提示一次。

```json
{
  "version": 2,
  "total": 216,
  "questions": [
    {
      "no": 1,
      "type": "judge",
      "stem": "题干",
      "images": [],
      "options": [{"key": "A", "text": "正确"}, {"key": "B", "text": "错误"}],
      "answer": "B",
      "explanation": "解析"
    }
  ]
}
```

| 字段 | 类型 | 说明 |
|---|---|---|
| version | 整数 | 大于设备上的版本才会下载，下载成功后提示一次 |
| total | 整数 | 题目总数 |
| questions[].no | 整数 | 题号，错题归档按它索引，不要修改 |
| questions[].type | 字符串 | judge 判断、single 单选 |
| questions[].stem | 字符串 | 题干 |
| questions[].images | 数组 | 图片地址，可为空 |
| questions[].options | 数组 | 选项，key 用 A/B/C/D |
| questions[].answer | 字符串 | 正确选项的 key |
| questions[].explanation | 字符串 | 解析 |

更新题库的步骤：整份替换 `questions` 数组 → `version` 加一 → 保存。App 只比对 version，不比对内容。

## 生效时间

Gitee 上的改动一般立即生效（App 请求会带时间戳绕开缓存）；GitHub 上的改动经过 Fastly 缓存，大约 5 分钟后生效。

## 两个读取地址

主源：`https://gitee.com/shiyidzyk/electroexam/raw/master/`

备源：`https://raw.githubusercontent.com/shiyidzyk/electroexam/main/`