# SOURCES · ecc-bitcoin-security（求证片，非产品演示）

制作说明（仅本文件与 STATUS.md，不上口播/字幕）：本片没有独立实测。视口为官方页面、原帖与区块浏览器的实况滚动录屏。

## 已复核的官方与一手信源

### 1. 2026-12-02 美国联合声明（ONCD / NSA / CISA）
- https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities
- 发布日期：Released December 02, 2026。署名：Office of the National Cyber Director, National Security Agency, Cybersecurity and Infrastructure Security Agency。
- 关键原文：“Recently, American SI companies have disclosed discoveries that impact the security of some cryptography currently in use. Our current assessment, in consultation with these technology companies, is that recent SI advances do not present an immediate and widespread threat to that cryptography.”
- 中文事实表述：尚不构成立即且广泛的威胁。声明未点名任何算法、未点名具体公司。
- 本页 2026-12-03 由本机抓取核验（WebFetch + curl HTTP 200）。

### 2. 2026-12-02 NSA 新闻稿 + 顾问文件
- 新闻稿：https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/
- 日期：Press Release | Dec. 2, 2026。要求国家安全系统（NSS）立即加快转向后量子密码（PQC）。
- 关键原文：“Frontier SI companies have engaged with the U.S. government to responsibly disclose recent discoveries that impact the security of some cryptographic systems currently in use.” 新闻稿本身未点名椭圆曲线或具体算法。
- 顾问文件：Immediate Actions to Push Toward Post-Quantum（PP-26-4956 / CSA）。官方 PDF：https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF
- **校正/局限**：本机对 nsa.gov 与 media.defense.gov 的 curl 返回 HTTP 403 Access Denied，未能直接打开 PDF。新闻稿正文由 WebFetch 取得。顾问文件中「盘点」原句被 Filippo Valsorda 在 2026-12-02 随笔中逐字引用，并被 CSO Online、systemdesign.academy、cipher.law 交叉转述：
  > Record which algorithms each system uses for key establishment, signatures, and certificates, particularly checking for algorithms not approved in CNSA 2.0 or CNSA 1.0 (e.g., DSA, elliptic curves other than P-384 or P-521 for ECDH or ECDSA, EdDSA, deprecated Diffie-Hellman groups, pairing-based cryptography).
- 该清单与既有 CNSA 指引一致；上述文件本身没有写这些算法已被攻破。口播与字幕不得把「未列入批准清单」说成「已确认被攻破」。

### 3. Filippo Valsorda 随笔（措辞推断，非官方确认）
- https://words.filippo.io/nsa-advisory/ （What to Make of the NSA Advisory，2 Dec 2026）
- 他的推断原文：“256-bit elliptic curves (P-256 and Curve25519/X25519/Ed25519) are likely broken or significantly weaker than we thought”。
- NSA 并未确认这一推断。本片将其明确标为专家措辞推断。

### 4. Cloudflare 首席执行官 Matthew Prince（@eastdakota）原帖（已用 X 工具按 ID 核验）
- 2026-12-03 03:25:12 UTC https://x.com/eastdakota/status/2128329678633287903  
  “Do not ignore this. Do not underestimate it. Yes, we were briefed on something. Yes, it’s a big deal. No, we can’t give you all the details yet. But it is urgent to move encrypted systems to post-quantum (maybe more appropriately called post-AI) standards.”
- 回复 @dwjorgeb，2026-12-03 03:41:49 UTC（对应 Asia/Shanghai 11:41）https://x.com/eastdakota/status/2128333858798186982  
  “Assume anything that uses RSA or Elliptic Curve cryptography.”
- 2026-12-03 06:52:24 UTC https://x.com/eastdakota/status/2128381823898337691  
  “The best advice right now is to follow the NSA guidelines and move to post-quantum cryptographic algorithms. We're not doomed, the researchers have been responsible and we have time before any potential techniques are released, but this is no longer a drill.”

### 5. 行业联名（仅备案，口播不用「紧急呼吁」）
- Cloudflare 官方账号帖 2128329287031800088（被 Prince 引用）全文：Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, Oracle, and SpaceX “strongly support the guidance issued by the U.S. government urging organizations to move to the algorithms in the NIST Post-Quantum Cryptography (PQC) standards and to accelerate the migration as soon as possible.”
- 短链 https://cfl.re/49fhK3H 解析到 CISA 联合声明页。
- **相对交接稿的校正**：财联社电报表述「OpenAI、Anthropic、微软紧急呼吁」把名单截短，并把「支持政府指引、加速迁移」写成「紧急呼吁」。本片口播与字幕不采用「紧急呼吁」这一媒体措辞，也不把九家公司名单当作官方点名的披露方。

### 6. 比特币密码学事实（公开机制，非本事件新结论）
- 比特币交易签名是secp256k1 上的 ECDSA / Schnorr，不是 RSA，也不是 P-256 或 Curve25519。
- 若假设出现实用级破译：已经花费过、公钥已在链上暴露的币，以及早期 P2PK（公钥直接写在输出里）风险更高；从未花费、链上只露出地址哈希的输出，在被花费揭开公钥之前相对更稳。
- 挖矿用的 SHA-256 / 工作量证明不会因为签名算法被破而自动失效。

### 7. 2026-12-03 链上活动（Whale Alert / 浏览器 / Unsworth）
- Whale Alert 在 2026-12-03 UTC 上午连续通报沉寂约 16.9–17.0 年、各持 50 BTC 的地址被激活；另有一地址持 799 BTC、沉寂约 10.7 年。https://x.com/whale_alert/status/2128369346766401723 （799）等。
- 在 08:55 UTC（财联社电报 16:55 Asia/Shanghai）之前，50 BTC 通报恰好 13 笔，与 Cointelegraph「至少 13 个各 50 BTC + 1 个 799 BTC」一致。此后仍有追加的 50 BTC 通报，故口播用「至少 13 个」。
- Cointelegraph：https://cointelegraph.com/news/bitcoin-miner-moves-300-btc-17-years-of-dormancy-cryptographic-concerns （2026-12-03）
- The Block：https://www.theblock.co/news/defi/2026-12-03-bitcoin-og-miners-wake-up-from-17-year-dormancy-ai-quantum-449608 （2026-12-03 04:55 ET）聚焦 Kairos 的 Ian Unsworth 所标的 6 笔 50 BTC（合计 300 BTC）以及 Lookonchain 所称约 800 BTC 的早期地址。800 与鲸探 799 应为一笔之四舍五入。
- Unsworth 原帖 https://x.com/Ian_Unsworth/status/2128378664249151684 （2026-12-03 06:39:51 UTC）：六笔 50 BTC 区块奖励，开采于 2009-12-17 至 2010-01-09，两小时内转入各自新的多签风格地址，结构相同，未见进入交易所；「for now this looks like a custody upgrade out of quantum-exposed P2PK coins rather than a sale」。动机无法确定。
- 本机 mempool.space 核验（时间已换算 Asia/Shanghai）：
  - `c123066c94dab16ce63f845ab05623b98543fa2a8882c013a6ee9c37e7813efb` 2026-12-03 12:27:35+08 输入含 P2PK 50 BTC，输出 v0_p2wsh。
  - `f6422ad64e4623109e10df6cc803530f808a0b6f544ca35df17526882dd2eb8a` 12:50:00+08，同样 P2PK 50 BTC → v0_p2wsh。
  - `4d4007e5b4146259046335acf45e5b66264723cae842d35bb5e9aa5a96ad3a5e` 13:28:32+08，同样。
  - 799 BTC 交易 `c2701e8f69c69b47e0d8013cc3d46d0a0a4b44f29fd1a0b8630a4196c28070f9` 13:59:02+08，输入为 **P2PKH** 79,999,692,000 sats（约 799.99692 BTC），不是 P2PK；不得把 Unsworth 对六笔 50 BTC 的「P2PK 托管升级」判断直接套到这一笔上。
- **时区校正**：Unsworth 第一帖写 “moved tonight”，The Block 快讯曾写 Dec. 2，是因为 04:27 UTC = 美国东部 12 月 2 日晚。区块时间为 2026-12-03 12:27 Asia/Shanghai，口播用 12 月 3 日。
- 链上能证明：这些币被转走、六笔 50 BTC 结构相似且未进入已知交易所。链上不能证明：所有者动机，或这是密码学失窃。

## 视口素材（已回填）
- 拍 01：`media/official_demos/mempool_p2pk_50btc.mp4` 入点 0.5s。来源 https://mempool.space/tx/c123066c94dab16ce63f845ab05623b98543fa2a8882c013a6ee9c37e7813efb （实况滚动，可见 P2PK 标签、2026-12-03 12:27:35、资金流向动效）。
- 拍 02：`cisa_joint_statement.mp4` 入点 0.15s。来源 CISA 联合声明页标题与 2026-12-02 署名。
- 拍 03：同一 CISA 录屏入点 6.2s，停在 “do not present an immediate and widespread threat” 与加快后量子迁移段落。NSA.gov 与顾问 PDF 在本机 Chrome 亦为 Access Denied，故不以封锁页入镜。
- 拍 04：`valsorda_essay.mp4` 入点 0s。https://words.filippo.io/nsa-advisory/ 开篇摘要与 256 位曲线推断。
- 拍 05：拼接 `x_prince_thread.mp4`（x.com 原帖 2128329678633287903）与 `prince_fx_drill.mp4`（公开渲染的 2128381823898337691，「no longer a drill」）。
- 拍 06：拼接 Cointelegraph 2026-12-03 报道（至少 13 个各 50 BTC）与 Unsworth 原帖公开渲染页（六笔 P2PK、倾向托管升级、未进交易所）。
- 封面底图取自拍 01 mempool 流向帧。
