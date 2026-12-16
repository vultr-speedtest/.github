# Vultr测速：各机房测速地址和一键测延迟脚本，Vultr机房怎么选

**Vultr测速按宽带看：联通到东京最快（约 121 毫秒），电信到硅谷最快（约 179 毫秒），移动到首尔最快（约 166 毫秒）。** 这是全国约 280 个电信、联通、移动测试点晚上 9 点前后测的平均值。Vultr测速就是从你自己的网络去 ping 各机房的测速地址，再下载一个测试文件，看延迟、丢包和下载速度。Vultr 一共 33 个机房，每个都有公开的测速域名；下面的 Vultr VPS 测速脚本一条命令把它们挨个测一遍，按延迟排好序。新账号有最高 $300 试用赠金、30 天内有效，可以[用赠金在这几个机房开一台普通型 1 核 2 GB（每月 $10）](https://www.vultr.com/?ref=9644905-9J)实测，合适再付费长期用。

**目录**：[**在售方案和价格**](#vultr-在售方案和价格) · [测速脚本](#一键测速脚本一条命令测全部机房) · [各机房测速地址](#vultr-各机房测速地址) · [结果怎么看](#测速结果怎么看) · [Vultr机房怎么选](#vultr机房怎么选) · [测自己的服务器](#买了以后测自己的服务器) · [常见问题](#常见问题)

## Vultr 在售方案和价格

**Vultr 按小时计费，开一台 $5 的方案测一个小时再删掉，花不到 1 美分。** 下面三款在东京、大阪、首尔、新加坡、洛杉矶、硅谷、西雅图都能开：

> [!TIP]
> **拿不准就选性价比优先的 1 核 2 GB：每月 $10，2 GB 内存装宝塔、WordPress 够用，建站、长期用都合适。** 只想先测线路，选价格优先的 1 核 1 GB，测完删掉；几个网站、程序放一台，选配置优先的 2 核 4 GB。机房按宽带选：联通开东京，电信开硅谷，移动开首尔。用下面的链接注册，新账号有最高 $300 试用赠金、30 天内有效，几个机房、几款方案都可以各开一台测，留下合适的那台。

<!-- 推荐方案三款表：由 businesses/vultr/github/cards.py 生成，改内容改 cards.json -->
<table>
<thead>
<tr><th width="400" align="center">价格优先</th><th width="400" align="center">⭐ 性价比优先 · 推荐</th><th width="400" align="center">配置优先</th></tr>
</thead>
<tbody>
<tr><td align="center">普通型 1 核 1 GB</td><td align="center"><b>普通型 1 核 2 GB</b></td><td align="center">普通型 2 核 4 GB</td></tr>
<tr><td align="center">$5&nbsp;/&nbsp;月</td><td align="center"><b>$10&nbsp;/&nbsp;月</b></td><td align="center">$20&nbsp;/&nbsp;月</td></tr>
<tr><td align="center">1 GB 内存 · 25 GB SSD</td><td align="center"><b>2 GB 内存 · 55 GB SSD</b></td><td align="center">4 GB 内存 · 80 GB SSD</td></tr>
<tr><td align="center">每月 1 TB 流量</td><td align="center"><b>每月 2 TB 流量</b></td><td align="center">每月 3 TB 流量</td></tr>
<tr><td align="center">测线路、练手，测完就删</td><td align="center"><b>装宝塔、WordPress 够用</b></td><td align="center">几个网站、程序放一台</td></tr>
<tr><td align="center"><a href="https://www.vultr.com/?ref=9644905-9J">领 $300 赠金开通</a></td><td align="center"><b><a href="https://www.vultr.com/?ref=9644905-9J">👉 领 $300 赠金开通</a></b></td><td align="center"><a href="https://www.vultr.com/?ref=9644905-9J">领 $300 赠金开通</a></td></tr>
</tbody>
</table>

价格以 Vultr 购买页为准，圣保罗机房贵一半。赠金要绑定信用卡或 PayPal 才到账，开机按正常价格从赠金里扣；30 天后没用完的作废，还开着的服务器从那时起按小时收费。关机也照样计费，不用了要删除（Destroy）才停止扣费；要高频、GPU 这类配置，在控制台里能看到全部在售方案。

## 一键测速脚本：一条命令测全部机房

**一条命令测完全部 33 个机房，按延迟从低到高排好，加 `-d` 还能测下载速度。** 脚本和测速地址清单放在这个组织的仓库 **[vultr-vps-speedtest](https://github.com/vultr-speedtest/vultr-vps-speedtest)** 里，这是一个 Vultr VPS 测速脚本，只用系统自带的 `ping` 和 `curl`，不安装任何东西，不改系统设置；Linux、macOS 直接跑，Windows 用 WSL。

```bash
git clone https://github.com/vultr-speedtest/vultr-vps-speedtest.git
cd vultr-vps-speedtest
bash vultr-speedtest.sh -q -d
```

没装 git 的，在仓库页点 Code → Download ZIP，解压后在文件夹里运行最后一行。常用参数：

<table>
<thead>
<tr><th width="353" align="left">命令</th><th width="694" align="left">作用</th></tr>
</thead>
<tbody>
<tr><td align="left"><code>bash vultr-speedtest.sh</code></td><td align="left">测全部 33 个机房，每个 ping 5 次，约 3 分钟</td></tr>
<tr><td align="left"><code>bash vultr-speedtest.sh -q</code></td><td align="left">只测离大陆近的 7 个：东京、大阪、首尔、新加坡、洛杉矶、硅谷、西雅图</td></tr>
<tr><td align="left"><code>bash vultr-speedtest.sh -d</code></td><td align="left">ping 完再对延迟最低的 3 个机房各下载 10 秒，看下载速度</td></tr>
<tr><td align="left"><code>bash vultr-speedtest.sh -a 欧洲</code></td><td align="left">只测一个地区：亚洲、大洋洲、北美、欧洲、南美、非洲</td></tr>
<tr><td align="left"><code>bash vultr-speedtest.sh -c 20</code></td><td align="left">每个机房 ping 20 次，结果更稳</td></tr>
<tr><td align="left"><code>bash vultr-speedtest.sh -m</code></td><td align="left">结果输出成 Markdown 表格，方便贴给别人看</td></tr>
<tr><td align="left"><code>bash vultr-speedtest.sh 你的服务器IP</code></td><td align="left">只测你自己的服务器，可以写多个</td></tr>
</tbody>
</table>

跑完会按延迟从低到高列出每个机房的平均延迟、丢包率和一句评价（很好、不错、一般、偏慢、丢包多），加 `-d` 再列出延迟最低的 3 个机房的下载速度。同一个机房白天、晚上能差很多，**白天、晚上各测一次，以下载速度为准**。

<details>
<summary>下面是大陆一台云服务器上跑的结果（全部 33 个机房，每个 ping 20 次，点开看）</summary>

```text
按延迟从低到高：
   99.097 ms  丢包    0%  不错  班加罗尔（亚洲）
  124.395 ms  丢包    0%  不错  孟买（亚洲）
  135.742 ms  丢包    5%  不错  东京（亚洲）
  142.924 ms  丢包    0%  不错  硅谷（北美）
  166.422 ms  丢包   50%  丢包多  首尔（亚洲）
  167.877 ms  丢包    0%  一般  洛杉矶（北美）
  169.760 ms  丢包    0%  一般  西雅图（北美）
  190.318 ms  丢包    0%  一般  芝加哥（北美）
  194.915 ms  丢包    0%  一般  墨西哥城（北美）
  196.977 ms  丢包    0%  一般  法兰克福（欧洲）
  206.194 ms  丢包    0%  一般  多伦多（北美）
  206.638 ms  丢包    0%  一般  新加坡（亚洲）
  208.827 ms  丢包    0%  一般  檀香山（北美）
  211.126 ms  丢包    0%  一般  斯德哥尔摩（欧洲）
  221.194 ms  丢包    0%  一般  阿姆斯特丹（欧洲）
  222.143 ms  丢包    0%  一般  新泽西（北美）
  222.551 ms  丢包    0%  一般  曼彻斯特（欧洲）
  235.946 ms  丢包    0%  一般  墨尔本（大洋洲）
  238.854 ms  丢包    0%  一般  巴黎（欧洲）
  252.098 ms  丢包    0%  一般  伦敦（欧洲）
  252.488 ms  丢包    0%  一般  达拉斯（北美）
  272.841 ms  丢包    0%  偏慢  米兰（欧洲）
  277.032 ms  丢包    0%  偏慢  马德里（欧洲）
  281.400 ms  丢包    0%  偏慢  特拉维夫（亚洲）
  282.038 ms  丢包    0%  偏慢  德里（亚洲）
  283.881 ms  丢包    0%  偏慢  亚特兰大（北美）
  286.481 ms  丢包    0%  偏慢  悉尼（大洋洲）
  289.347 ms  丢包    0%  偏慢  迈阿密（北美）
  299.740 ms  丢包    0%  偏慢  华沙（欧洲）
  309.188 ms  丢包    0%  偏慢  圣保罗（南美）
  326.820 ms  丢包    0%  偏慢  圣地亚哥（南美）
  375.621 ms  丢包    5%  偏慢  大阪（亚洲）
  398.036 ms  丢包    0%  偏慢  约翰内斯堡（非洲）
```

这台云服务器走的是数据中心的线路：到首尔丢包 50%，到大阪 375 毫秒，和全国三网测试点的结果（移动到首尔约 166 毫秒，三家到大阪 206～229 毫秒）差得很远。同一个机房换一个网络能差这么多，所以要用自己的网络测。

</details>

## Vultr 各机房测速地址

**Vultr 每个机房都有一个公开的测速域名，能 ping，也能下载测试文件。** 测试文件的地址是测速域名后面加 `/vultr.com.100MB.bin`，下表标了 1GB 的还有 `vultr.com.1000MB.bin`。33 个地址逐个核对过能打开，也写在仓库的 [`targets.txt`](https://github.com/vultr-speedtest/vultr-vps-speedtest/blob/main/targets.txt) 里，脚本就是按它测的。

<table>
<thead>
<tr><th width="226" align="center">机房</th><th width="477" align="center">测速域名</th><th width="229" align="center">测试文件</th></tr>
</thead>
<tbody>
<tr><td align="center">东京</td><td align="center"><code>hnd-jp-ping.vultr.com</code></td><td align="center">100MB、1GB</td></tr>
<tr><td align="center">大阪</td><td align="center"><code>osk-jp-ping.vultr.com</code></td><td align="center">100MB、1GB</td></tr>
<tr><td align="center">首尔</td><td align="center"><code>sel-kor-ping.vultr.com</code></td><td align="center">100MB、1GB</td></tr>
<tr><td align="center">新加坡</td><td align="center"><code>sgp-ping.vultr.com</code></td><td align="center">100MB、1GB</td></tr>
<tr><td align="center">孟买</td><td align="center"><code>bom-in-ping.vultr.com</code></td><td align="center">100MB、1GB</td></tr>
<tr><td align="center">班加罗尔</td><td align="center"><code>blr-in-ping.vultr.com</code></td><td align="center">100MB、1GB</td></tr>
<tr><td align="center">德里</td><td align="center"><code>del-in-ping.vultr.com</code></td><td align="center">100MB、1GB</td></tr>
<tr><td align="center">特拉维夫</td><td align="center"><code>tlv-il-ping.vultr.com</code></td><td align="center">100MB</td></tr>
<tr><td align="center">悉尼</td><td align="center"><code>syd-au-ping.vultr.com</code></td><td align="center">100MB、1GB</td></tr>
<tr><td align="center">墨尔本</td><td align="center"><code>mel-au-ping.vultr.com</code></td><td align="center">100MB</td></tr>
<tr><td align="center">洛杉矶</td><td align="center"><code>lax-ca-us-ping.vultr.com</code></td><td align="center">100MB、1GB</td></tr>
<tr><td align="center">硅谷</td><td align="center"><code>sjo-ca-us-ping.vultr.com</code></td><td align="center">100MB、1GB</td></tr>
<tr><td align="center">西雅图</td><td align="center"><code>wa-us-ping.vultr.com</code></td><td align="center">100MB、1GB</td></tr>
<tr><td align="center">达拉斯</td><td align="center"><code>tx-us-ping.vultr.com</code></td><td align="center">100MB、1GB</td></tr>
<tr><td align="center">芝加哥</td><td align="center"><code>il-us-ping.vultr.com</code></td><td align="center">100MB、1GB</td></tr>
<tr><td align="center">亚特兰大</td><td align="center"><code>ga-us-ping.vultr.com</code></td><td align="center">100MB、1GB</td></tr>
<tr><td align="center">迈阿密</td><td align="center"><code>fl-us-ping.vultr.com</code></td><td align="center">100MB、1GB</td></tr>
<tr><td align="center">新泽西</td><td align="center"><code>nj-us-ping.vultr.com</code></td><td align="center">100MB、1GB</td></tr>
<tr><td align="center">檀香山</td><td align="center"><code>hon-hi-us-ping.vultr.com</code></td><td align="center">100MB、1GB</td></tr>
<tr><td align="center">多伦多</td><td align="center"><code>tor-ca-ping.vultr.com</code></td><td align="center">100MB、1GB</td></tr>
<tr><td align="center">墨西哥城</td><td align="center"><code>mex-mx-ping.vultr.com</code></td><td align="center">100MB、1GB</td></tr>
<tr><td align="center">阿姆斯特丹</td><td align="center"><code>ams-nl-ping.vultr.com</code></td><td align="center">100MB、1GB</td></tr>
<tr><td align="center">法兰克福</td><td align="center"><code>fra-de-ping.vultr.com</code></td><td align="center">100MB、1GB</td></tr>
<tr><td align="center">伦敦</td><td align="center"><code>lon-gb-ping.vultr.com</code></td><td align="center">100MB、1GB</td></tr>
<tr><td align="center">曼彻斯特</td><td align="center"><code>man-uk-ping.vultr.com</code></td><td align="center">100MB</td></tr>
<tr><td align="center">巴黎</td><td align="center"><code>par-fr-ping.vultr.com</code></td><td align="center">100MB、1GB</td></tr>
<tr><td align="center">马德里</td><td align="center"><code>mad-es-ping.vultr.com</code></td><td align="center">100MB、1GB</td></tr>
<tr><td align="center">米兰</td><td align="center"><code>mxp-it-ping.vultr.com</code></td><td align="center">100MB</td></tr>
<tr><td align="center">斯德哥尔摩</td><td align="center"><code>sto-se-ping.vultr.com</code></td><td align="center">100MB、1GB</td></tr>
<tr><td align="center">华沙</td><td align="center"><code>waw-pl-ping.vultr.com</code></td><td align="center">100MB、1GB</td></tr>
<tr><td align="center">圣保罗</td><td align="center"><code>sao-br-ping.vultr.com</code></td><td align="center">100MB</td></tr>
<tr><td align="center">圣地亚哥</td><td align="center"><code>scl-cl-ping.vultr.com</code></td><td align="center">100MB</td></tr>
<tr><td align="center">约翰内斯堡</td><td align="center"><code>jnb-za-ping.vultr.com</code></td><td align="center">100MB</td></tr>
</tbody>
</table>

不用脚本也能测，打开终端（Windows 是 PowerShell）ping 一个地址就行：

```bash
ping -n 20 hnd-jp-ping.vultr.com   # Windows
ping -c 20 hnd-jp-ping.vultr.com   # macOS、Linux
```

## 测速结果怎么看

**先看丢包，再看延迟，最后看下载速度：丢包常超过 20% 就换机房，延迟在 160 毫秒以内用着顺手。**

<img src="images/how-to-read-results.svg" alt="Vultr 测速结果怎么看：延迟分档和丢包、延迟、下载速度三项的看法" width="100%">

*图：延迟按 80、160、260 毫秒分四档；丢包、延迟、下载速度各看什么。*

<table>
<thead>
<tr><th width="161" align="center">平均延迟</th><th width="134" align="center">脚本的评价</th><th width="696" align="left">用起来的感觉</th></tr>
</thead>
<tbody>
<tr><td align="center">80 ms 以内</td><td align="center">很好</td><td align="left">远程操作没有迟滞感；大陆到 Vultr 各机房很少能到这一档</td></tr>
<tr><td align="center">80～160 ms</td><td align="center">不错</td><td align="left">建站、远程管理都够用，联通到东京在这一档</td></tr>
<tr><td align="center">160～260 ms</td><td align="center">一般</td><td align="left">打字能感觉慢半拍，电信、移动到美国西海岸多在这一档</td></tr>
<tr><td align="center">260 ms 以上</td><td align="center">偏慢</td><td align="left">换个机房再比比，大陆到南美、非洲是这一档</td></tr>
<tr><td align="center">丢包超过 20%</td><td align="center">丢包多</td><td align="left">连接会一卡一卡；隔一会儿再测一次，再用 <code>-d</code> 看下载速度</td></tr>
</tbody>
</table>

- **丢包比延迟更要紧。** 延迟高一点只是慢，丢包会让网页、远程连接一卡一卡。偶尔丢一两个不要紧，经常超过 20% 就换机房。
- **晚上 8 点到 11 点再测一次。** 白天测着好的线路，晚高峰可能明显变慢；晚上的结果更接近实际用起来的样子。
- **下载速度看线路通不通畅。** 几十 Mbps 以上说明这条线路不堵；只有几 Mbps，多半是晚高峰拥堵。
- **显示“不通”不等于机房坏了。** 有的网络会挡 ping，在浏览器里打开这个机房的测试文件，能下载就说明通。

## Vultr机房怎么选

**按自己的宽带选：联通选东京，电信选硅谷，移动选首尔；访客三家都有的选东京。** 东京和首尔对移动几乎一样快。东京三网平均约 164 毫秒，在 7 个机房里最低。新加坡三家都偏慢，访客在东南亚再选它。

<img src="images/choose-by-carrier.svg" alt="Vultr机房怎么选：电信、联通、移动用户各自延迟最低的机房" width="100%">

*图：三家运营商延迟最低的机房，以及排在后面的三个。*

下面是 2026 年晚上 9 点前后，全国约 280 个电信、联通、移动测试点到 7 个机房的平均延迟：

<table>
<thead>
<tr><th width="231" align="center">机房</th><th width="241" align="center">电信</th><th width="241" align="center">联通</th><th width="241" align="center">移动</th></tr>
</thead>
<tbody>
<tr><td align="center">东京</td><td align="center">205 ms</td><td align="center">121 ms</td><td align="center">167 ms</td></tr>
<tr><td align="center">大阪</td><td align="center">227 ms</td><td align="center">229 ms</td><td align="center">206 ms</td></tr>
<tr><td align="center">首尔</td><td align="center">223 ms</td><td align="center">237 ms</td><td align="center">166 ms</td></tr>
<tr><td align="center">新加坡</td><td align="center">368 ms</td><td align="center">249 ms</td><td align="center">277 ms</td></tr>
<tr><td align="center">洛杉矶</td><td align="center">202 ms</td><td align="center">294 ms</td><td align="center">200 ms</td></tr>
<tr><td align="center">硅谷</td><td align="center">179 ms</td><td align="center">213 ms</td><td align="center">196 ms</td></tr>
<tr><td align="center">西雅图</td><td align="center">211 ms</td><td align="center">300 ms</td><td align="center">195 ms</td></tr>
</tbody>
</table>

每个测试点只 ping 一次，超时的没算进平均值，各机房有 3%～29% 的测试点超时，超时多半是那边的网络挡了 ping。

几点选 Vultr机房时容易想错的：

- **Vultr 没有香港和台湾机房。** 离大陆最近的是东京、大阪、首尔。
- **大阪并不比东京快。** 三家到大阪都在 206～229 毫秒，联通和移动明显慢于东京。
- **美国西海岸三个机房差得不多。** 电信选硅谷，移动选西雅图或洛杉矶都行，联通到西海岸都在 200 毫秒以上。
- **建站给国外访客看，按访客所在地选。** 访客在欧洲选法兰克福或阿姆斯特丹，在美国东部选新泽西，在东南亚选新加坡。

## 买了以后测自己的服务器

**买了以后要再测一次自己那台服务器：它和测速地址在同一个机房，但不一定是同一段 IP、同一条线路。**

```bash
bash vultr-speedtest.sh 你的服务器IP
```

下载、看网页主要走服务器到你这一段（回程）。ping 只看得出来回一共多久，看不出回来走的是哪条线，要在服务器上装 `mtr` 往回测：

```bash
apt install -y mtr-tiny          # Debian、Ubuntu
dnf install -y mtr               # AlmaLinux、Rocky
mtr -rwnz -c 20 你家宽带的IP
```

不想装软件，也可以用网页上的多地 ping 工具测，或者在 Vultr 的测速页上让机房反过来 ping 你的 IP，一步步的做法见 [Vultr 机房测速教程](https://www.vultr-cn.com/cesu/?f=gh-speed)。

## 常见问题

### 测速地址 ping 不通，是机房有问题吗？

**不一定，多半是你这边的网络挡了 ping。** 晚高峰 ping 包也常被丢掉。在浏览器里打开测速域名后面加 `/vultr.com.100MB.bin` 的地址，能下载就说明这条线是通的。只有你这里不通、别的网络都通，才是你这条线路的问题。

### 我开的服务器为什么比测速地址慢？

**同一个机房里 IP 段不同，走的线路也可能不同。** 用脚本测一下自己的 IP，再和同机房的测速地址比；差得多，可以在同一个机房新开一台换个 IP 再测，留下快的那台，删掉另一台。自己的 IP ping 不通的排查和换 IP 的步骤见 [Vultr IP ping 不通怎么办](https://www.vultr-cn.com/huanip/?f=gh-speed)。

### 测速要先注册 Vultr 吗？

**不用。** 测速域名是公开的，谁都能 ping、能下载测试文件，脚本也不需要账号。

### 测完选哪个机房、开哪个方案？

**机房按宽带选：联通东京、电信硅谷、移动首尔，访客三家都有选东京。** 方案看[开头的三款对照](#vultr-在售方案和价格)：拿不准就选性价比优先的 1 核 2 GB；只想先测线路选价格优先的 1 核 1 GB；几个网站、程序放一台选配置优先的 2 核 4 GB；以后要更大的配置，在控制台里就能升级（只能升，不能降）。

### ping 的延迟和打开网页的速度是一回事吗？

**不是。** 延迟决定点一下之后多久有反应，下载速度决定大文件、图片多快下完。两项都要看，所以脚本加了 `-d`：延迟差不多的机房，挑下载快的。

[回到在售方案和价格](#vultr-在售方案和价格)
