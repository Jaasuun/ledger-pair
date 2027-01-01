# Ledger Pair · 离线订单对账

Compare two CSV exports in your browser. The interface is in Simplified Chinese. No sign-in, server or file upload. Built with AI assistance and reviewed with automated checks.

**[Download the single HTML file](https://github.com/Jaasuun/ledger-pair/releases/latest/download/ledger-pair.html)** and open it locally. Click **试用示例** for a demo, or select orders on the left and payments on the right. Click **开始核对** to compare and choose all rows, exceptions (仅需核查) or matches (仅一致), then click **导出 CSV**. The CSV includes all selected rows beyond the 200-row preview.

下载 HTML 后在浏览器打开，左右分别选择订单和收款文件。支持逗号、分号、制表符和竖线，两份文件可用不同分隔符。自动检测依赖首行表头，也可分别手动选择。可先点「试用示例」。示例结果为 6 个编号，2 个一致，4 个需核查。

| ID | Example outcome |
|---|---|
| 001, 002 | Match, including a refund |
| 003 | Amount differs by 0.01 |
| 004 | Duplicate order ID, no automatic merging |
| 005 | Missing payment |
| 006 | Missing order |

## Input

Use UTF-8 or BOM-marked UTF-16 (LE or BE) files separated by commas, semicolons, tabs or pipes up to 5 MiB each with unique headers named `id` and `amount`. Each input is detected independently from the first line. Choose a separator manually for unusual headers. Encoding is detected separately for each file. Without a BOM, input must be UTF-8. Export is always comma-separated UTF-8 with BOM. Both files are checked before comparison. Width errors and missing IDs are counted per file with the first five logical record numbers shown. The header counts as record 1, blank lines are ignored and quoted line breaks stay inside a record. Other columns are ignored. Use one currency and signed decimal amounts with up to 30 integer digits and two fractional digits. Outer whitespace is trimmed. Import IDs as text in spreadsheet apps to keep leading zeros. Formula-like exported text receives an apostrophe. The preview shows up to 200 IDs. Check exceptions against the source records before acting on them.

## Custom work · 定制服务

[Request a quote / 询价](https://github.com/Jaasuun/ledger-pair/issues/new?template=custom.md). **Public issues are visible to everyone. Use synthetic examples only.** 请勿上传真实订单、个人信息、密钥或付款凭证。

- US$5 for a preset mapping one pair of custom CSV headers / 一组自定义表头映射
- US$15 for a custom matching rule with example tests / 一条定制匹配规则及测试
- US$30–50 for a local batch conversion script, subject to scope / 本地批处理脚本

We confirm scope, delivery and price before work begins. No payment is required to try the HTML file.

## Checks

Run `node test.cjs index.html` with Node.js. Try the two synthetic files in `examples/` to check the browser workflow.
