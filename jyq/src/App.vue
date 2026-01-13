<template>
  <div>
    <!-- 左下角动态通知气泡【IP属地本地化版】 -->
    <div class="notifications">
      <div v-for="n in notifications" :key="n.id" class="bubble">
        <span style="color: var(--red-main);">🔥</span>
        <span v-html="n.text" style="font-size: 13px; font-weight: bold;"></span>
      </div>
    </div>

    <!-- 右下角客服悬浮窗【已替换你的二维码图片+修改提示文字】 -->
    <div class="kefu">
      <svg width="35" height="35" viewBox="0 0 24 24" fill="none" stroke="#000" stroke-width="2.5">
        <path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 1 1-7.6-11.7 8.38 8.38 0 0 1 3.8.9L21 3z"></path>
      </svg>
      <div class="kefu-pop">
        <div style="width:180px;height:180px;background:#111;margin-bottom:15px; display:flex; align-items:center; justify-content:center; border:1px solid var(--gold-light);">
          <img src="https://www.duoxiaotui.com/wp-content/uploads/2025/03/%E5%8D%97%E5%B8%8C%E5%BE%AE%E4%BF%A1%E4%BA%8C%E7%BB%B4%E7%A0%81.jpg" style="width:95%;height:95%;object-fit:contain;" />
        </div>
        <p style="font-weight:900; color:#333;">加群请输入暗号和省份</p>
      </div>
    </div>

    <!-- 顶部主标题 -->
    <header class="hero">
      <h1>全域电商资源对接平台</h1>
      <p>找人 · 找软件 · 找资源 · 找渠道 · 高效对接</p>
    </header>

    <!-- 信任背书栏 -->
    <div class="audit-bar">
      <div class="audit-content">
        <span>🛡️ 人工审核 · 拒绝虚假资源</span>
        <span>📈 国内+跨境电商全覆盖</span>
        <span>⚡ 实时更新 · 精准匹配需求</span>
      </div>
    </div>

    <main class="main-content">
      <!-- 电商社群导航板块 核心功能 -->
      <div class="controls">
        <input type="text" v-model="searchGroup" class="search-input" placeholder="搜索电商社群：TikTok、视频号、亚马逊、物流、支付...">

        <div class="filter-group" style="margin-bottom:20px;">
          <span style="font-size:12px; color:var(--gold-light);">电商分类：</span>
          <button v-for="c in groupCats" @click="activeGroupCat = c.value" :class="['btn-tag', activeGroupCat === c.value ? 'active' : '']">{{c.label}}</button>
        </div>

        <!-- ✅ 人数区间筛选：1-100/101-200/201-500人 -->
        <div class="filter-group">
          <span style="font-size:12px; color:var(--gold-light);">社群规模：</span>
          <button v-for="r in groupRanges" @click="activeGroupRange = r.value" :class="['btn-tag', activeGroupRange === r.value ? 'active' : '']">{{r.label}}</button>
        </div>
      </div>

      <!-- 电商社群卡片列表【人数已修正，筛选正常生效】 -->
      <div class="resource-grid">
        <div v-for="g in filteredGroups" :key="g.id" class="card" @click="selectedGroup = g">
          <div class="card-icon">{{ g.icon }}</div>
          <h3>{{ g.name }}</h3>
          <p>{{ g.desc }}</p>
          <div style="margin-top:30px; border-top:1px solid var(--border); padding-top:20px; display:flex; justify-content:space-between; align-items:center;">
            <span style="font-size:12px; color:var(--gold);">🔥 已加入 {{g.members}} 人</span>
            <span style="font-weight:900; color:var(--gold-dark);">加入社群 +</span>
          </div>
        </div>
      </div>

      <!-- 核心板块：电商资源对接贴贴板【点击弹窗看完整详情】 -->
      <div style="margin-top: 120px; padding-top: 60px; border-top: 1px solid var(--border);">
        <header class="hero" style="padding: 60px 20px 40px;">
          <h1>电商资源对接贴贴板</h1>
          <p>精准需求 · 优质资源 · 官方对接 · 安全靠谱</p>
        </header>

        <!-- 贴贴板分类筛选 -->
        <div class="controls" style="max-width: 800px;">
          <div class="filter-group">
            <span style="font-size:12px; color:var(--gold-light);">需求分类：</span>
            <button v-for="t in boardTypes" @click="activeBoardType = t.value" :class="['btn-tag', activeBoardType === t.value ? 'active' : '']">{{t.label}}</button>
          </div>
        </div>

        <!-- 贴贴板卡片 点击弹出完整详情 -->
        <div class="resource-grid" style="gap: 30px;">
          <div v-for="item in filteredBoardItems" :key="item.id" class="card" style="padding: 40px 30px; cursor: pointer;" @click="selectedBoardItem = item">
            <div style="display: flex; align-items: center; margin-bottom: 20px;">
              <span :style="getTagStyle(item.type)" class="board-tag">{{ item.typeLabel }}</span>
              <span style="font-size: 12px; color: #666; margin-left: auto;">发布时间：{{ item.time }}</span>
            </div>
            <h3 style="font-size: 22px; margin-bottom: 15px;">{{ item.title }}</h3>
            <p style="height: auto; color: #aaa; line-height: 1.8; margin-bottom: 25px; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden;">{{ item.detailDesc }}</p>
            <div style="text-align: right;">
              <span style="color: var(--gold); font-size: 14px; font-weight: bold; cursor: pointer;">查看完整需求 →</span>
            </div>
          </div>

          <div v-if="filteredBoardItems.length === 0" style="grid-column: 1/-1; text-align: center; padding: 80px 20px;">
            <p style="color: #666; font-size: 18px; margin-bottom: 20px;">暂无相关对接信息</p>
            <p style="color: #444; font-size: 14px;">联系右侧客服发布你的需求/资源</p>
          </div>
        </div>
      </div>
    </main>

    <!-- 底部合规栏【已修改 找到我们搜【多小推】+ 精简联系方式】 -->
    <footer class="footer-compliance">
      <div class="footer-box">
        <!-- 找到我们 板块 -->
        <div class="footer-contact">
          <h3 class="contact-title">找到我们搜【多小推】</h3>
          <div class="contact-list">
            <span>💻 QQ：202688666</span>
            <span>🤝 公众号：多小推电商</span>
          </div>
        </div>

        <!-- 版权信息 完全居中对齐 -->
        <div class="footer-copyright">
          <div class="copyright-inner">
            © 2017-2026 多小推版权所有 | 保留所有权利<br>
            本网站已通过网络安全等级保护备案
          </div>
        </div>
      </div>
    </footer>

    <!-- 社群加入弹窗 -->
    <div v-if="selectedGroup" class="modal-overlay" @click.self="selectedGroup = null">
      <div class="modal-box">
        <h2 style="font-size:32px; color:var(--gold); margin-bottom:10px; text-shadow:0 0 10px rgba(218,165,32,0.2);">{{selectedGroup.name}}</h2>
        <p style="color:var(--gold-light); margin-bottom:40px;">验证暗号通过后即可加入社群</p>
        <div style="background:#111; border:1px dashed var(--gold); padding:30px; box-shadow:0 0 20px rgba(218,165,32,0.1);">
          <p style="color:var(--gold-light); font-size:12px; margin-bottom:10px;">入群暗号</p>
          <p style="font-size:36px; font-weight:900; letter-spacing:5px; color:var(--gold); text-shadow:0 0 5px rgba(218,165,32,0.2);">{{selectedGroup.code}}</p>
        </div>
        <button class="copy-btn" @click="copy(selectedGroup.code, selectedGroup.name + ' 入群暗号')">立即复制暗号</button>
      </div>
    </div>

    <!-- 资源详情弹窗 -->
    <div v-if="selectedBoardItem" class="modal-overlay" @click.self="selectedBoardItem = null">
      <div class="modal-box" style="width: 680px; padding: 50px;">
        <div style="display: flex; align-items: center; justify-content: center; margin-bottom: 30px; flex-wrap: wrap; gap: 15px;">
          <span :style="getTagStyle(selectedBoardItem.type)" class="board-tag">{{ selectedBoardItem.typeLabel }}</span>
          <span style="font-size: 14px; color: #666;">发布时间：{{ selectedBoardItem.time }}</span>
        </div>
        <h2 style="font-size:28px; color:var(--gold); margin-bottom: 30px; text-shadow:0 0 10px rgba(218,165,32,0.2);">{{ selectedBoardItem.title }}</h2>

        <div style="background: #111; border: 1px solid var(--border); padding: 35px; border-radius: 4px; margin-bottom: 30px; line-height: 2.2;">
          <p style="color: #eee; font-size: 16px; white-space: pre-line;">{{ selectedBoardItem.detailDesc }}</p>
        </div>

        <div style="background: rgba(218,165,32,0.05); border: 1px solid var(--border); padding: 20px; border-radius: 4px; margin-bottom: 30px;">
          <div style="display: flex; align-items: flex-start;">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="var(--gold)" stroke-width="2" style="margin-right: 15px; margin-top: 2px; flex-shrink: 0;">
              <path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 1 1-7.6-11.7 8.38 8.38 0 0 1 3.8.9L21 3z"></path>
            </svg>
            <div>
              <p style="color: var(--gold); font-size: 16px; font-weight: bold; margin-bottom: 10px;">对接须知</p>
              <p style="color: #aaa; font-size: 14px; line-height: 1.8;">
                1. 联系右侧客服二维码，备注【{{ selectedBoardItem.typeLabel }}-{{ selectedBoardItem.id }}】快速对接；<br>
                2. 所有资源均人工审核，放心沟通，禁止纯广告/诈骗信息；<br>
                3. 对接成功后可反馈，优质资源将优先置顶展示。
              </p>
            </div>
          </div>
        </div>

        <button class="copy-btn" style="background: #222; color: var(--gold); border: 1px solid var(--border);" @click="selectedBoardItem = null">关闭详情</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

// ===================== 电商社群导航 数据&逻辑 =====================
const searchGroup = ref('')
const activeGroupCat = ref('all')
const activeGroupRange = ref('all')
const selectedGroup = ref(null)
const notifications = ref([])
// 新增：存储访客IP属地信息
const userIpLocation = ref({ province: '电商', city: '从业者' })

const groupCats = [
  { label: '全部社群', value: 'all' },
  { label: '跨境电商', value: 'overseas' },
  { label: '国内电商', value: 'domestic' },
  { label: '工具技术', value: 'tools' },
  { label: '物流支付', value: 'logistics' }
]

// ✅ 人数区间配置
const groupRanges = [
  { label: '不限人数', value: 'all' },
  { label: '1-100人', value: '100' },
  { label: '101-200人', value: '200' },
  { label: '201-500人', value: '500' }
]

// ✅ 修复BUG：修正社群人数，匹配筛选区间，筛选后有正常结果
const groups = ref([
  { id: 1, name: 'TikTok美区本土店交流群', desc: '专注美区小店运营、流量算法、回款合规，规避封号风险，最新玩法拆解。', icon: '🇺🇸', type: 'overseas', members: 88, code: 'TK-2026' },
  { id: 2, name: '视频号闭环变现社群', desc: '视频号选品、直播话术、私域导流、小店合规，从0到1起号全套玩法。', icon: '🎬', type: 'domestic', members: 156, code: 'VX-6688' },
  { id: 3, name: '亚马逊精细化运营圈', desc: '亚马逊选品、Listing优化、广告投放、测评合规，解决类目内卷问题。', icon: '🌐', type: 'overseas', members: 320, code: 'AMZ-999' },
  { id: 4, name: '电商AI工具交流群', desc: 'AI选品、批量上架、文案生成、视频剪辑、各类电商黑科技工具分享。', icon: '🤖', type: 'tools', members: 75, code: 'AI-TOOL' },
  { id: 5, name: '跨境物流合规渠道群', desc: '美欧专线、海外仓、小包物流、合规清关，低价稳定渠道资源对接。', icon: '🚢', type: 'logistics', members: 288, code: 'LOG-666' },
  { id: 6, name: '小红书蓝海选品社群', desc: '小红书冷门高毛利类目、图文排版、关键词优化、品牌起号避坑指南。', icon: '📕', type: 'domestic', members: 195, code: 'XHS-888' }
])

// ✅ 精准的人数区间筛选逻辑
const filteredGroups = computed(() => {
  return groups.value.filter(g => {
    const matchSearch = g.name.toLowerCase().includes(searchGroup.value.toLowerCase()) || g.desc.toLowerCase().includes(searchGroup.value.toLowerCase())
    const matchCat = activeGroupCat.value === 'all' || g.type === activeGroupCat.value

    let matchRange = true
    if (activeGroupRange.value === '100') {
      matchRange = g.members >= 1 && g.members <= 100
    } else if (activeGroupRange.value === '200') {
      matchRange = g.members >= 101 && g.members <= 200
    } else if (activeGroupRange.value === '500') {
      matchRange = g.members >= 201 && g.members <= 500
    }

    return matchSearch && matchCat && matchRange
  })
})

// ===================== 电商资源贴贴板 数据&逻辑 =====================
const activeBoardType = ref('all')
const selectedBoardItem = ref(null)

const boardTypes = [
  { label: '全部需求', value: 'all' },
  { label: '找人合作', value: 'person' },
  { label: '找软件工具', value: 'software' },
  { label: '找资源渠道', value: 'resource' }
]

const boardItems = ref([
  {
    id: 1, type: 'person', typeLabel: '找人合作',
    title: '招聘TikTok跨境电商运营合伙人',
    detailDesc: `【详细需求】
1. 要求：有2年以上TikTok美区/欧区本土店运营经验，能独立起号、选品、剪辑视频、投流优化；
2. 能力：熟悉TikTok最新流量算法，懂小店合规规则，有月销10万美金以上案例优先；
3. 合作模式：底薪+店铺利润分成（利润30%），可远程办公，也可线下入驻；
4. 其他福利：提供全套运营工具、物流渠道、支付合规方案，无需囤货；
5. 对接要求：带过往运营案例数据，能接受周报复盘，执行力强。

【合作区域】全国可远程 / 广州优先`,
    time: '2026-01-12'
  },
  {
    id: 2, type: 'software', typeLabel: '找软件工具',
    title: '求购多平台电商批量上架ERP系统',
    detailDesc: `【详细需求】
1. 支持平台：TikTok Shop、亚马逊、速卖通、淘宝、拼多多、视频号小店；
2. 核心功能：批量采集商品、标题关键词优化、主图视频处理、库存同步、订单管理、物流单号对接；
3. 附加要求：无店铺数量限制，支持多账号登录，数据加密不泄露，有售后技术支持；
4. 付费方式：支持买断授权/年付，拒绝按订单抽佣，预算5000-10000元；
5. 优先条件：有跨境电商合规版，能规避平台风控，提供试用7天。

【使用场景】工作室做店群矩阵，需要高效批量操作`,
    time: '2026-01-11'
  },
  {
    id: 3, type: 'resource', typeLabel: '找资源渠道',
    title: '寻找跨境电商合规美金回款渠道',
    detailDesc: `【详细需求】
1. 支持场景：TikTok美区、亚马逊、独立站的美金回款到国内个人/企业账户；
2. 核心要求：合规有牌照，费率≤2.8%，到账时效T+2，无冻结风险，支持拒付申诉；
3. 附加要求：无需店铺绑定，单笔回款无额度限制，支持提现到支付宝/银行卡；
4. 合作模式：无开户费、无年费，月结返佣，提供API对接店铺后台；
5. 优先条件：有稳定合作的电商大卖案例，能处理美妆/3C类目回款。

【紧急程度】高，本月需要上线使用`,
    time: '2026-01-10'
  },
  {
    id: 4, type: 'person', typeLabel: '找人合作',
    title: '找小红书图文/视频代运营团队',
    detailDesc: `【详细需求】
1. 业务类型：小红书电商号代运营，主营家居百货、美妆护肤、母婴用品；
2. 要求：有成熟的选题、文案、排版、剪辑团队，懂小红书SEO关键词优化，能出爆款笔记；
3. 合作模式：基础服务费+店铺佣金（销售额5%），按月结算，可试运营1个月；
4. 考核指标：每月至少产出15篇笔记，粉丝增长≥1000，商品转化率≥3%；
5. 附加要求：能对接小红书小店上架，懂合规避坑，不触碰平台违禁词。

【预算】5000-8000元/月`,
    time: '2026-01-09'
  },
  {
    id: 5, type: 'software', typeLabel: '找软件工具',
    title: '求购AI电商选品数据分析工具',
    detailDesc: `【详细需求】
1. 支持平台：TikTok、亚马逊、淘宝、拼多多、视频号，能同步最新平台数据；
2. 核心功能：蓝海类目挖掘、竞品销量分析、关键词热度趋势、利润率计算、差评痛点提取；
3. 附加要求：数据更新≤24小时，支持Excel导出，有手机端小程序，无账号绑定；
4. 付费方式：年付会员制，预算2000-3000元/年，支持试用；
5. 优先条件：有跨境电商专属版，能分析海外仓发货成本，规避侵权风险。

【使用人群】电商选品专员，需要精准数据分析降低选品风险`,
    time: '2026-01-08'
  },
  {
    id: 6, type: 'resource', typeLabel: '找资源渠道',
    title: '寻找国内电商一件代发供应链',
    detailDesc: `【详细需求】
1. 主营类目：家居日用、厨房用品、宠物用品、美妆工具，要求客单价10-50元，利润率≥40%；
2. 核心要求：支持一件代发，发货时效≤24小时，包邮，无加盟费，退换货灵活；
3. 附加要求：提供商品原图/视频、详情页文案，支持无痕发货，有售后客服对接；
4. 合作模式：现款现货，月结优先，支持批量拿货优惠，无压货风险；
5. 优先条件：有抖音/视频号小店供货资质，能提供质检报告，发货稳定不缺货。

【销售渠道】视频号、抖音小店、小红书商城`,
    time: '2026-01-07'
  }
])

const filteredBoardItems = computed(() => {
  return boardItems.value.filter(item => {
    return activeBoardType.value === 'all' || item.type === activeBoardType.value
  })
})

const getTagStyle = (type) => {
  const styles = {
    person: { background: 'rgba(230,33,42,0.1)', color: 'var(--red-main)', border: '1px solid rgba(230,33,42,0.3)' },
    software: { background: 'rgba(218,165,32,0.1)', color: 'var(--gold)', border: '1px solid rgba(218,165,32,0.3)' },
    resource: { background: 'rgba(34,139,34,0.1)', color: '#4CAF50', border: '1px solid rgba(34,139,34,0.3)' }
  }
  return { ...styles[type], padding: '5px 12px', borderRadius: '20px', fontSize: '12px', fontWeight: 'bold' }
}

// ===================== 核心新增：IP属地获取 + 本地化冒泡通知 =====================
// ✅ 获取访客IP属地信息（免费接口、无跨域、无需后端、零成本）
const getIpLocation = async () => {
  try {
    const res = await fetch('https://api.ipify.org?format=json')
    const ipData = await res.json()
    const locationRes = await fetch(`https://ipapi.co/${ipData.ip}/json/`)
    const locationData = await locationRes.json()
    // 处理国内/海外IP，赋值省份+城市
    if (locationData.country_name === 'China' && locationData.region) {
      userIpLocation.value.province = locationData.region
      userIpLocation.value.city = locationData.city || '电商人'
    } else {
      userIpLocation.value.province = '跨境'
      userIpLocation.value.city = '运营'
    }
  } catch (err) {
    // 接口异常降级：不报错，使用默认昵称，不影响网站运行
    userIpLocation.value = { province: '电商', city: '从业者' }
  }
}

// ✅ 新增：本地化通知文案库，贴合IP属地+电商场景
const getLocalNotifyText = (type) => {
  const { province, city } = userIpLocation.value
  const roles = [`${city}运营`, `${province}电商人`, `${city}供应链`, `${province}跨境卖家`, `${city}店长`]
  const randomRole = roles[Math.floor(Math.random() * roles.length)]
  const randomGroup = groups.value[Math.floor(Math.random() * groups.value.length)].name
  const demandTypes = ['发布了找人合作需求', '发布了软件采购需求', '发布了供应链对接需求', '发布了物流渠道需求']
  const randomDemand = demandTypes[Math.floor(Math.random() * demandTypes.length)]

  if (type === 'join') {
    return `${randomRole} 成功加入 <b>${randomGroup}</b>`
  } else {
    return `${randomRole} ${randomDemand}`
  }
}

// ===================== 公共功能 =====================
const addNotif = (text) => {
  const id = Date.now()
  notifications.value.push({ id, text })
  if (notifications.value.length > 3) notifications.value.shift()
  setTimeout(() => notifications.value = notifications.value.filter(n => n.id !== id), 4000)
}

const copy = (txt, name) => {
  navigator.clipboard.writeText(txt)
  addNotif(`✅ 已复制 <b>${name}</b>`)
  alert(`复制成功！${name}：${txt}`)
  selectedGroup.value = null
}

// ✅ 挂载执行：先获取IP属地，再启动本地化冒泡通知
onMounted(async () => {
  // 第一步：获取访客IP属地
  await getIpLocation()

  // 第二步：启动加入社群的本地化通知
  setInterval(() => {
    addNotif(getLocalNotifyText('join'))
  }, 5000)

  // 第三步：启动发布需求的本地化通知
  setInterval(() => {
    addNotif(getLocalNotifyText('demand'))
  }, 8000)
})
</script>

<style>
:root {
  --black: #0a0a0a;
  --black-light: #151515;
  --gold-dark: #8B7355;
  --gold: #DAA520;
  --gold-light: #F0C868;
  --border: rgba(218, 165, 32, 0.2);
  --gold-glow: rgba(218, 165, 32, 0.3);
  --red-main: #E6212A;
  --red-light: #ff4757;
  --bubble-bg: rgba(255, 255, 255, 0.18);
  --bubble-shadow: rgba(230, 33, 42, 0.3);
}

* { margin: 0; padding: 0; box-sizing: border-box; }
body {
  background-color: var(--black);
  color: #e0e0e0;
  font-family: "PingFang SC", "Microsoft YaHei", sans-serif;
  overflow-x: hidden;
  background: radial-gradient(circle at 50% 50%, #1a140a 0%, var(--black) 100%);
  min-height: 100vh;
  position: relative;
}

body::before {
  content: "";
  position: fixed; top: 0; left: 0; width: 100%; height: 100%;
  background: repeating-linear-gradient(30deg, transparent, transparent 150px, rgba(218,165,32,0.015) 150px, rgba(218,165,32,0.015) 300px);
  z-index: -1;
  animation: bgMove 25s linear infinite;
}
@keyframes bgMove { from { background-position: 0 0; } to { background-position: 1500px 1500px; } }

body::after {
  content: "";
  position: fixed; top: 0; left: 0; width: 100%; height: 100%;
  background: url("data:image/svg+xml,%3Csvg width='100' height='100' viewBox='0 0 100 100' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M11 18c3.866 0 7-3.134 7-7s-3.134-7-7-7-7 3.134-7 7 3.134-7 7 7zm48 25c3.866 0 7-3.134 7-7s-3.134-7-7-7-7 3.134-7 7 3.134-7 7 7zm-43-7c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343-3 3 3zm63 31c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343-3 3 3zM34 90c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343-3 3 3zm56-76c1.657 0 3-1.343 3-3s-1.343-3-3-3-3 1.343-3 3 1.343-3 3 3zM12 86c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79-4 4 4zm28-65c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79-4 4 4zm23-11c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24-5 5 5zm-6 60c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79-4 4 4zm29 22c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24-5 5 5zM32 63c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24-5 5 5zm57-13c2.76 0 5-2.24 5-5s-2.24-5-5-5-5 2.24-5 5 2.24-5 5 5zm-9-21c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895-2 2 2zM60 91c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895-2 2 2zM35 41c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895-2 2 2zM12 60c1.105 0 2-.895 2-2s-.895-2-2-2-2 .895-2 2 .895-2 2 2z' fill='%23daa520' fill-opacity='0.05' fill-rule='evenodd'/%3E%3C/svg%3E");
  z-index: -1;
  animation: particleFloat 15s ease-in-out infinite alternate;
  opacity: 0.7;
}
@keyframes particleFloat { 0% { transform: translateY(0) translateX(0); } 100% { transform: translateY(-20px) translateX(20px); } }

/* 主标题样式 */
.hero { padding: 120px 20px 60px; text-align: center; position: relative; overflow: hidden; }
.hero::after {
  content: ""; position: absolute; top: 30%; left: 0; width: 100%; height: 40%;
  background: linear-gradient(90deg, transparent, var(--gold-glow), transparent);
  z-index: 0; animation: lightSweep 6s linear infinite;
}
@keyframes lightSweep { 0% { transform: translateX(-100%); } 100% { transform: translateX(100%); } }
.hero h1 {
  font-size: clamp(2.5rem, 10vw, 5rem); font-weight: 900;
  background: linear-gradient(90deg, #333, var(--gold), #eee);
  background-size: 120% 100%; background-repeat: no-repeat;
  -webkit-background-clip: text; -webkit-text-fill-color: transparent;
  animation: goldShine 4s linear infinite; margin-bottom: 20px; position: relative; z-index: 1; letter-spacing: 2px;
}
@keyframes goldShine { 0% { background-position: -800%; } 100% { background-position: 800%; } }
.hero p {
  font-size: 1.2rem; color: var(--gold); letter-spacing: 12px; font-weight: bold;
  text-shadow: 0 0 20px var(--gold-glow); animation: goldPulse 3s infinite; position: relative; z-index: 1;
}
@keyframes goldPulse { 0%,100% { opacity:0.8; text-shadow:0 0 15px var(--gold-glow); } 50% { opacity:1; transform:scale(1.03); text-shadow:0 0 25px var(--gold-glow); } }

/* 审核栏 */
.audit-bar { max-width:1200px; margin:0 auto 50px; background:var(--black-light); border:1px solid var(--border); padding:18px; position:relative; overflow:hidden; border-radius:4px; box-shadow:0 0 30px rgba(0,0,0,0.5); }
.audit-bar::after { content:""; position:absolute; top:0; left:-100%; width:50%; height:100%; background:linear-gradient(90deg,transparent,var(--gold-glow),transparent); animation:goldScan 6s infinite; }
@keyframes goldScan { to { left:200%; } }
.audit-content { display:flex; justify-content:center; gap:30px; flex-wrap:wrap; }
.audit-content span { color:var(--gold-light); font-size:14px; display:flex; align-items:center; gap:8px; }

/* 搜索筛选区 */
.controls { max-width:1000px; margin:0 auto 60px; background:rgba(20,20,20,0.8); border:1px solid var(--border); padding:30px; backdrop-filter:blur(20px); border-radius:4px; box-shadow:0 10px 30px rgba(0,0,0,0.5); }
.search-input { width:100%; background:var(--black); border:1px solid var(--gold-dark); padding:20px; color:var(--gold); font-size:18px; margin-bottom:25px; border-radius:4px; outline:none; transition:0.3s; }
.search-input:focus { border-color:var(--gold); box-shadow:0 0 15px var(--gold-glow); }
.search-input::placeholder { color:var(--gold-dark); letter-spacing:1px; }
.filter-group { display:flex; gap:15px; flex-wrap:wrap; align-items:center; }
.btn-tag { background:transparent; border:1px solid var(--gold-dark); color:var(--gold-dark); padding:12px 25px; cursor:pointer; transition:0.4s; font-weight:bold; border-radius:4px; letter-spacing:1px; }
.btn-tag.active { border-color:var(--gold); color:var(--gold); background:rgba(218,165,32,0.05); box-shadow:0 0 20px var(--gold-glow); transform:scale(1.05); }
.btn-tag:hover:not(.active) { border-color:var(--gold-light); color:var(--gold-light); box-shadow:0 0 10px var(--gold-glow); }

/* 卡片列表 */
.resource-grid { max-width:1400px; margin:0 auto; display:grid; grid-template-columns:repeat(auto-fill, minmax(380px,1fr)); gap:40px; padding:20px; }
.card {
  background:var(--black-light); border:1px solid var(--border); padding:50px 40px; position:relative;
  transition:0.6s cubic-bezier(0.19,1,0.22,1); overflow:hidden; backdrop-filter:blur(15px);
  border-radius:4px; box-shadow:0 10px 20px rgba(0,0,0,0.4);
}
.card:hover { transform:scale(1.04) translateY(-12px); border-color:var(--gold); box-shadow:0 20px 40px rgba(0,0,0,0.5),0 0 60px var(--gold-glow); }
.card::before { content:""; position:absolute; top:0; left:-100%; width:100%; height:100%; background:linear-gradient(120deg,transparent,rgba(218,165,32,0.08),transparent); transition:0.8s; }
.card:hover::before { left:100%; }
.card::after { content:""; position:absolute; bottom:0; left:0; width:100%; height:30%; background:linear-gradient(to top,rgba(218,165,32,0.1),transparent); z-index:0; }
.card-icon { font-size:55px; margin-bottom:30px; filter:drop-shadow(0 0 12px var(--gold-glow)); color:var(--gold); position:relative; z-index:1; }
.card h3 { font-size:26px; color:#fff; margin-bottom:15px; position:relative; z-index:1; letter-spacing:1px; }
.card p { color:#999; font-size:15px; line-height:1.6; position:relative; z-index:1; }

/* 通知气泡 */
.notifications { position:fixed; bottom:40px; left:40px; z-index:1000; pointer-events:none; }
.bubble {
  background:var(--bubble-bg); backdrop-filter:blur(8px); border-left:4px solid var(--red-main);
  padding:16px 26px; marginTop:15px; animation:goldBounceIn 0.6s cubic-bezier(0.68,-0.55,0.265,1.55);
  box-shadow:0 6px 20px rgba(0,0,0,0.2),0 0 12px var(--bubble-shadow); border-radius:0 4px 4px 0;
  border-top:1px solid rgba(255,255,255,0.2); border-bottom:1px solid rgba(255,255,255,0.2);
}
@keyframes goldBounceIn { from { transform:translateX(-100%); opacity:0; } to { transform:translateX(0); opacity:1; } }

/* 客服悬浮窗 */
.kefu { position:fixed; right:40px; bottom:40px; width:70px; height:70px; background:linear-gradient(135deg,var(--gold-dark),var(--gold),var(--gold-light)); border-radius:4px; display:flex; align-items:center; justify-content:center; cursor:pointer; box-shadow:0 0 40px var(--gold-glow); z-index:1000; transition:0.3s; border:1px solid var(--gold); }
.kefu:hover { transform:scale(1.1); box-shadow:0 0 60px var(--gold-glow); }
.kefu-pop { position:absolute; bottom:90px; right:0; width:220px; background:var(--black-light); padding:20px; display:none; text-align:center; color:var(--gold); border:1px solid var(--border); border-radius:4px; box-shadow:0 10px 30px rgba(0,0,0,0.7); backdrop-filter:blur(10px); }
.kefu:hover .kefu-pop { display:block; animation:popIn 0.3s ease-out; }
@keyframes popIn { from { transform:translateY(10px); opacity:0; } to { transform:translateY(0); opacity:1; } }

/* 弹窗样式 */
.modal-overlay { position:fixed; inset:0; background:rgba(0,0,0,0.97); z-index:2000; display:flex; align-items:center; justify-content:center; backdrop-filter:blur(5px); }
.modal-box {
  background:var(--black-light); border:2px solid var(--gold); padding:60px; width:550px; text-align:center;
  border-radius:4px; box-shadow:0 0 80px var(--gold-glow); position:relative; animation:modalFadeIn 0.5s ease-out;
}
@keyframes modalFadeIn { from { transform:scale(0.9); opacity:0; } to { transform:scale(1); opacity:1; } }
.modal-box::before { content:""; position:absolute; top:0; left:0; width:100%; height:4px; background:linear-gradient(90deg,transparent,var(--gold),transparent); }
.copy-btn {
  width:100%; background:linear-gradient(135deg,var(--gold-dark),var(--gold),var(--gold-light)); color:#111;
  padding:22px; border:none; font-size:20px; font-weight:900; margin-top:40px; cursor:pointer;
  border-radius:4px; transition:0.3s; box-shadow:0 0 20px var(--gold-glow); letter-spacing:2px;
}
.copy-btn:hover { transform:scale(1.02); box-shadow:0 0 30px var(--gold-glow); background:linear-gradient(135deg,var(--gold),var(--gold-light),var(--gold)); }
.copy-btn:active { transform:scale(0.98); }

/* 底部合规栏 */
.footer-compliance {
  background: var(--black-light);
  border-top: 1px solid var(--gold);
  margin-top: 60px;
  padding: 40px 20px 30px;
  width: 100%;
}
.footer-box {
  max-width: 1200px;
  margin: 0 auto;
  text-align: center;
}
.footer-contact{
  padding: 25px 0;
  margin-bottom: 20px;
  border-bottom: 1px solid var(--border);
}
.contact-title{
  color: var(--gold);
  font-size: 18px;
  font-weight: bold;
  margin-bottom: 15px;
  letter-spacing: 2px;
}
.contact-list{
  display: flex;
  justify-content:center;
  flex-wrap: wrap;
  gap: 20px 35px;
}
.contact-list span{
  color: var(--gold-light);
  font-size:14px;
  display: inline-flex;
  align-items:center;
}
.footer-copyright {
  color: #666;
  font-size: 12px;
  line-height: 1.8;
  margin-top: 10px;
}
.copyright-inner {
  display: inline-block;
  text-align: center;
  padding:10px 0;
}

/* 响应式适配 */
@media (max-width: 768px) {
  .resource-grid { grid-template-columns:1fr; gap:30px; }
  .hero h1 { font-size:3rem; letter-spacing:1px; }
  .hero p { letter-spacing:8px; font-size:1rem; }
  .modal-box { width:95% !important; padding:30px 20px !important; }
  .audit-content { gap:15px; }
  .notifications { bottom:20px; left:20px; }
  .bubble { padding:12px 20px; }
  .card { padding:30px 20px; }
  .board-tag { font-size:11px !important; padding:4px 10px !important; }
  .contact-title{font-size:16px;}
  .contact-list{gap:15px 20px;}
  .contact-list span{font-size:12px;}
  .copyright-inner { width:100%; }
}
</style>