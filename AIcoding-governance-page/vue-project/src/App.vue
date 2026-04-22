<script setup>
// 数科AI-coding智能基座 Vue 组件
import VideoPlayerContainer from './components/VideoPlayerContainer.vue';
import { ref } from 'vue';

// 展开体状态管理
const expandedItems = ref({
  orchestration: true,
  builder: false,
  prebuilt: false,
  governance: false
});

// 切换展开状态
const toggleExpand = (key) => {
  // 收起所有其他项
  Object.keys(expandedItems.value).forEach(item => {
    if (item !== key) {
      expandedItems.value[item] = false;
    }
  });
  // 切换当前项状态
  expandedItems.value[key] = !expandedItems.value[key];
};

// 演示图片数据
const demoImages = [
  'https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=AI%20coding%20platform%20dashboard%20interface%20with%20code%20editor%20and%20AI%20suggestions&image_size=landscape_16_9',
  'https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=AI%20agent%20orchestration%20workflow%20builder%20interface&image_size=landscape_16_9',
  'https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=AI%20governance%20dashboard%20with%20compliance%20metrics&image_size=landscape_16_9',
  'https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=AI%20code%20review%20and%20testing%20interface&image_size=landscape_16_9'
];

// 演示标题
const demoTitles = [
  'AI代码编辑器界面',
  '智能体编排工作流构建器',
  'AI治理仪表板',
  '代码审查和测试界面'
];

// 演示描述
const demoDescriptions = [
  '使用AI辅助编码，提高开发效率和代码质量',
  '通过可视化界面构建和管理智能体工作流',
  '监控和管理AI智能体的合规性和性能',
  '自动化代码审查和测试，确保代码质量'
];

// 当前图片索引
const currentImageIndex = ref(0);

// 切换到下一张图片
const nextDemoImage = () => {
  currentImageIndex.value = (currentImageIndex.value + 1) % demoImages.length;
};

// 行业案例数据
const companies = [
  {
    id: 'ufc',
    name: 'UFC',
    title: 'UFC',
    description: 'UFC与IBM密切合作，简化并扩展40多个现场赛事洞察分析生成功能，以提供快速、智能的内容。',
    metrics: [
      { value: '3x', label: '洞察分析量预估增幅' },
      { value: '40%', label: '查询生成时间预估降幅' }
    ],
    linkText: '阅读成功案例',
    logo: '/src/assets/6.png',
    image: 'https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=UFC%20fighters%20with%20gloves%20touching%20fists%20in%20octagon%20arena&image_size=landscape_16_9'
  },
  {
    id: 'ferrari',
    name: 'Ferrari',
    title: 'Scuderia Ferrari HP',
    description: 'Scuderia Ferrari HP如何通过IBM Granite模型提供实时赛事解说来提升车手体验，该模型可解读数百万数据点来进行深入的洞察分析。',
    metrics: [
      { value: '2X', label: '每日活跃用户人数上升幅度' },
      { value: '35%', label: '投入于应用程序的平均时间增加幅度' }
    ],
    linkText: '阅读成功案例',
    logo: '/src/assets/7.png',
    image: 'https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=Ferrari%20F1%20race%20car%20with%20IBM%20logo%20on%20rear%20wing&image_size=landscape_16_9'
  },
  {
    id: 'dnb',
    name: 'D&B',
    title: 'Dun & Bradstreet',
    description: 'Dun & Bradstreet通过AI驱动的供应链风险评估，将采购任务所花费的时间减少了20%。',
    metrics: [
      { value: '10%-20%', label: '采购任务所需时间预计减少幅度' },
      { value: '360', label: '度得分分析帮助供应商风险评估' }
    ],
    linkText: '阅读成功案例',
    logo: '/src/assets/8.png',
    image: 'https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=Businessman%20in%20suit%20working%20on%20laptop%20in%20modern%20office&image_size=landscape_16_9'
  },
  {
    id: 'ibm',
    name: 'IBM',
    title: 'IBM',
    description: 'IBM HR利用IBM watsonx Orchestrate提升了员工体验，在每年超过2000万次的HR请求中，有94%得到即时解决，让人力资源员工能够专注于战略性的高价值工作。',
    metrics: [
      { value: '94%', label: '常见问题的解决率' },
      { value: '75%', label: '2016年以来发起的支持工单减少幅度' }
    ],
    linkText: '了解有关AskHR的更多信息',
    logo: '/src/assets/9.png',
    image: 'https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=HR%20related%20illustration%20with%20people%20icons%20and%20documents%20on%20purple%20background&image_size=landscape_16_9'
  }
];

// 当前选中的公司
const selectedCompany = ref('ufc');

// 切换公司
const selectCompany = (companyId) => {
  selectedCompany.value = companyId;
};
</script>

<template>
  <div class="app-container">


    <!-- 标签导航 -->
    <section class="tab-nav">
      <div class="container">
        <div class="tab-nav-content">
          <a href="#" class="tab-active">概览</a>
          <a href="#" class="tab-link">功能</a>
          <a href="#" class="tab-link">使用场景</a>
          <a href="#" class="tab-link">案例研究</a>
          <a href="#" class="tab-link">资源</a>
          <a href="#" class="tab-link">定价</a>
        </div>
      </div>
    </section>



    <!-- 英雄区域 -->
    <section class="hero">
      <div class="hero-video-bg">
        <video
          class="hero-video"
          src="/src/assets/oceans.mp4"
          autoplay
          muted
          loop
          playsinline
          style="display: block; width: 100%; height: 100%; object-fit: cover;"
        ></video>
        <div class="video-left-gradient"></div>
      </div>
      <div class="hero-content">
        <div class="hero-text">
          <h1 class="hero-title">
            <span class="hero-title-line">联通数科</span>
            <span class="hero-title-line highlight">AIcoding</span>
            <span class="hero-title-line">智能基座</span>
          </h1>
          <p class="hero-subtitle">智能体控制平台用于扩展和管理您的AI</p>
          <div class="hero-buttons">
            <a href="#" class="btn-primary">免费开始试用 →</a>
            <a href="#" class="btn-secondary">预约实时演示 →</a>
          </div>
        </div>
      </div>
    </section>

    <!-- 主要内容 -->
    <main>
      <!-- Maximize ROI 部分 -->
      <section class="maximize-roi">
        <div class="container">
          <div class="section-content">
            <h2 class="section-title" style="color: #0066cc; font-size: 2.5rem; margin-bottom: 2rem; text-align: left; display: flex;">专为提升企业软件开发效率打造</h2>
            
            <div style="display: flex; flex-wrap: wrap; gap: 2rem; margin-bottom: 3rem;">
              <div style="flex: 1; min-width: 300px;">
                <p class="section-description" style="font-size: 1rem; line-height: 1.6; margin-bottom: 1.5rem; text-align: left; display: flex;">AI智能体的价值取决于您控制和优化它们的能力。联通数科AIcoding智能基座将您的整个智能体生态系统整合到一个控制平面中，让您能够了解正在发生的情况，管理智能体如何协同工作，并扩展为整个企业带来成果的内容。</p>
                
                <ul style="list-style: none; margin-bottom: 1rem;">
                  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
                    <span style="position: absolute; left: 0; color: #0066cc; font-weight: bold;">•</span>
                    <span style="text-align: left; display: flex; font-size: 0.875rem;">采用开放式设计，可与您已使用的智能体、工具和系统协同工作，无需强制您重建或替换它们。</span>
                  </li>
                  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
                    <span style="position: absolute; left: 0; color: #0066cc; font-weight: bold;">•</span>
                    <span style="text-align: left; display: flex; font-size: 0.875rem;">集成化，可连接企业内的工作流、数据和应用程序。</span>
                  </li>
                  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative; display: flex;">
                    <span style="position: absolute; left: 0; color: #0066cc; font-weight: bold;">•</span>
                    <span style="text-align: left; display: flex; font-size: 0.875rem;">值得信赖，内置安全性、治理和合规性。</span>
                  </li>
                  <li style="padding-left: 1.5rem; position: relative;">
                    <span style="position: absolute; left: 0; color: #0066cc; font-weight: bold;">•</span>
                    <span style="text-align: left; display: flex; font-size: 0.875rem;">混合型，您可以在最适合的地方运行AI——跨云端和本地环境。</span>
                  </li>
                </ul>
              </div>
              <div style="flex: 1; min-width: 300px; display: flex; justify-content: center; align-items: center;">
                <div class="video-container" style="width: 100%; max-width: 500px; height: 300px;">
                  <div class="video-content" style="position: relative; width: 100%; height: 100%; overflow: hidden;">
                    <video
                      src="/src/assets/sample-5s.mp4"
                      autoplay
                      muted
                      loop
                      playsinline
                      style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; object-fit: cover; display: block; border-radius: 0;"
                    ></video>
                  </div>
                </div>
              </div>
            </div>

            <!-- 底部卡片 -->
            <div style="display: flex; flex-wrap: wrap; gap: 1rem; align-items: flex-start;">
              <!-- 网络研讨会卡片 -->
              <div style="flex: 1; min-width: 300px; background-color: white; border-radius: 4px; overflow: hidden; border: 1px solid #e5e7eb; display: flex; height: 120px;">
                <div style="flex-shrink: 0; width: 120px; position: relative;">
                  <div style="position: absolute; top: 0; left: 0; background-color: white; color: #6b46c1; font-size: 0.5rem; font-weight: 600; padding: 2px 6px; border-radius: 4px 0 4px 0;">Webinar</div>
                  <div style="width: 100%; height: 100%; background-color: #6b46c1; overflow: hidden;">
                    <svg width="120" height="120" viewBox="0 0 120 120" fill="none" xmlns="http://www.w3.org/2000/svg">
                      <rect width="120" height="120" fill="#6b46c1"/>
                      <rect x="20" y="40" width="80" height="40" rx="2" fill="rgba(255,255,255,0.2)"/>
                      <circle cx="40" cy="50" r="4" fill="white"/>
                      <circle cx="80" cy="50" r="4" fill="white"/>
                      <rect x="30" y="75" width="60" height="10" rx="2" fill="white"/>
                    </svg>
                  </div>
                </div>
                <div style="flex: 1; padding: 0.75rem; display: flex; flex-direction: column; justify-content: space-between; height: 120px;">
                  <div>
                    <h3 style="font-size: 0.875rem; font-weight: 600; margin-bottom: 0.25rem; color: #333333; text-align: left;">即将举行的网络研讨会：AI互操作性战略</h3>
                    <p style="font-size: 0.75rem; color: #666666; margin-bottom: 0.5rem; text-align: left;">学习管理跨部门互联智能体生态系统的实用蓝图。</p>
                  </div>
                  <div style="display: flex; justify-content: flex-end;">
                    <a href="#" style="font-size: 0.875rem; color: #0066cc; text-decoration: none; font-weight: 500; display: flex; align-items: center;">
                      <svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg">
                        <path d="M6 2L14 8L6 14" stroke="#0066cc" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                      </svg>
                    </a>
                  </div>
                </div>
              </div>
              
              <!-- 报告卡片 -->
              <div style="flex: 1; min-width: 300px; background-color: white; border-radius: 4px; overflow: hidden; border: 1px solid #e5e7eb; display: flex; height: 120px;">
                <div style="flex-shrink: 0; width: 120px; position: relative;">
                  <div style="position: absolute; top: 0; left: 0; background-color: white; color: #9333ea; font-size: 0.5rem; font-weight: 600; padding: 2px 6px; border-radius: 4px 0 4px 0;">Report</div>
                  <div style="width: 100%; height: 100%; background-color: white; border: 1px solid #e5e7eb; overflow: hidden; display: flex; justify-content: center; align-items: center;">
                    <svg width="120" height="120" viewBox="0 0 120 120" fill="none" xmlns="http://www.w3.org/2000/svg">
                      <rect width="120" height="120" fill="white"/>
                      <text x="60" y="65" font-family="Arial" font-size="24" font-weight="bold" text-anchor="middle" fill="#000000">artne</text>
                    </svg>
                  </div>
                </div>
                <div style="flex: 1; padding: 0.75rem; display: flex; flex-direction: column; justify-content: space-between; height: 120px;">
                  <div>
                    <h3 style="font-size: 0.875rem; font-weight: 600; margin-bottom: 0.25rem; color: #333333; text-align: left;">2025年 Gartner 人工智能应用开发平台魔力象限</h3>
                    <p style="font-size: 0.75rem; color: #666666; margin-bottom: 0.5rem; text-align: left;">IBM 被评为"领导者"，彰显了我们为开发人员提供可信企业级 AI 的承诺。</p>
                  </div>
                  <div style="display: flex; justify-content: flex-end;">
                    <a href="#" style="font-size: 0.875rem; color: #0066cc; text-decoration: none; font-weight: 500; display: flex; align-items: center;">
                      <svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg">
                        <path d="M6 2L14 8L6 14" stroke="#0066cc" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                      </svg>
                    </a>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- 大规模运营AI智能体部分 -->
      <section class="operate-agents">
        <div class="container">
          <div class="section-content">
            <div style="display: flex; align-items: flex-start; margin-bottom: 2rem;">
              <h2 style="flex: 0 0 auto; font-size: 35px; font-weight: 300; color: #181818; margin: 0; padding-right: 2rem;">适用于任何企业的 AI 编排</h2>
              <p style="flex: 1; font-size: 14px; color: #4B5563; margin: 0; line-height: 1.5; text-align: left;">在整个企业中构建、部署和扩展AI智能体，确保高效完成工作。连接智能体、工作流和系统，实现端到端协调工作，内置安全性、开放性和控制能力。</p>
            </div>

            <!-- 操作流程图片 -->
            <div class="operation-flow-image">
              <img src="/src/assets/ScreenShot_2026-04-21_162827_130.png" alt="AI编排架构图" style="width: 100%; max-width: 1000px; height: auto; border-radius: 8px;" />
            </div>
            


            <!-- 功能卡片 -->
            <!-- 功能部分 -->
            <div style="margin-top: 3rem; display: flex; flex-direction: column; gap: 1rem;">
              <h2 style="font-size: 35px; font-weight: 300; color: #181818; margin: 0 0 1.5rem 0; text-align: left;">构建、编排和扩展 AI 智能体</h2>
              
              <div style="display: flex; gap: 2rem; align-items: flex-start;">
                <!-- 左侧可展开项目 -->
                <div style="flex: 1; display: flex; flex-direction: column; gap: 0; background: #fff;">
                  <div :style="{ padding: 0, cursor: 'pointer', position: 'relative', borderLeft: expandedItems.orchestration ? '2px solid #1E40AF' : '2px solid transparent', borderBottom: '1px solid #E5E7EB' }">
                    <div @click="toggleExpand('orchestration')" style="display: flex; justify-content: space-between; align-items: center; padding: 1rem 0.5rem; background: #fff;">
                      <h3 style="font-size: 18px; font-weight: 600; color: #1f1f1f; margin: 0;">多智能体编排</h3>
                      <span style="color: #6B7280; font-size: 0.875rem; transition: transform 0.3s ease;">{{ expandedItems.orchestration ? '↑' : '↓' }}</span>
                    </div>
                    <div v-if="expandedItems.orchestration" style="margin-top: 0; padding: 0 0.5rem 1rem 0.5rem; background: #fff;">
                      <p style="font-size: 14px; color: #4B5563; margin: 0 0 1rem 0; text-align: left;">通过编排将复杂变为清晰，并与任何 AI 智能体、助手、工作流程或数据协同工作，而这意味着无需淘汰和更换，也不会造成供应商锁定，从而提高整个企业的生产力。</p>
                      <a href="#" style="display: inline-block; color: #1E40AF; font-weight: 500; text-decoration: none; display: flex; align-items: center; font-size: 14px;">
                        管理您的智能体
                        <span style="margin-left: 0.5rem;">→</span>
                      </a>
                    </div>
                  </div>
                  
                  <div :style="{ padding: 0, cursor: 'pointer', position: 'relative', borderLeft: expandedItems.builder ? '2px solid #1E40AF' : '2px solid transparent', borderBottom: '1px solid #E5E7EB' }">
                    <div @click="toggleExpand('builder')" style="display: flex; justify-content: space-between; align-items: center; padding: 1rem 0.5rem; background: #fff;">
                      <h3 style="font-size: 18px; font-weight: 600; color: #1f1f1f; margin: 0;">AI 智能体与工具构建器</h3>
                      <span style="color: #6B7280; font-size: 0.875rem; transition: transform 0.3s ease;">{{ expandedItems.builder ? '↑' : '↓' }}</span>
                    </div>
                    <div v-if="expandedItems.builder" style="margin-top: 0; padding: 0 0.5rem 1rem 0.5rem; background: #fff;">
                      <p style="font-size: 14px; color: #4B5563; margin: 0 0 1rem 0; text-align: left;">借助AIcoding智能基座，可轻松构建利用企业工具和数据的无代码或专业代码智能体，因为智能体始于更智能的解决方案。</p>
                      <a href="#" style="display: inline-block; color: #1E40AF; font-weight: 500; text-decoration: none; display: flex; align-items: center; font-size: 14px;">
                        构建企业 AI 智能体
                        <span style="margin-left: 0.5rem;">→</span>
                      </a>
                    </div>
                  </div>
                  
                  <div :style="{ padding: 0, cursor: 'pointer', position: 'relative', borderLeft: expandedItems.prebuilt ? '2px solid #1E40AF' : '2px solid transparent', borderBottom: '1px solid #E5E7EB' }">
                    <div @click="toggleExpand('prebuilt')" style="display: flex; justify-content: space-between; align-items: center; padding: 1rem 0.5rem; background: #fff;">
                      <h3 style="font-size: 18px; font-weight: 600; color: #1f1f1f; margin: 0;">预构建智能体和工具</h3>
                      <span style="color: #6B7280; font-size: 0.875rem; transition: transform 0.3s ease;">{{ expandedItems.prebuilt ? '↑' : '↓' }}</span>
                    </div>
                    <div v-if="expandedItems.prebuilt" style="margin-top: 0; padding: 0 0.5rem 1rem 0.5rem; background: #fff;">
                      <p style="font-size: 14px; color: #4B5563; margin: 0 0 1rem 0; text-align: left;">借助 100 多个特定领域 AI 智能体和 400 多个预构建工具快速部署 AI，这些智能体和工具旨在适应您已在使用的应用程序和工作流程。智能启动，快速行动。</p>
                      <a href="#" style="display: inline-block; color: #1E40AF; font-weight: 500; text-decoration: none; display: flex; align-items: center; font-size: 14px;">
                        探索 Agent Catalog
                        <span style="margin-left: 0.5rem;">→</span>
                      </a>
                    </div>
                  </div>
                  
                  <div :style="{ padding: 0, cursor: 'pointer', position: 'relative', borderLeft: expandedItems.governance ? '2px solid #1E40AF' : '2px solid transparent', borderBottom: '1px solid #E5E7EB' }">
                    <div @click="toggleExpand('governance')" style="display: flex; justify-content: space-between; align-items: center; padding: 1rem 0.5rem; background: #fff;">
                      <h3 style="font-size: 18px; font-weight: 600; color: #1f1f1f; margin: 0;">治理与可观测性</h3>
                      <span style="color: #6B7280; font-size: 0.875rem; transition: transform 0.3s ease;">{{ expandedItems.governance ? '↑' : '↓' }}</span>
                    </div>
                    <div v-if="expandedItems.governance" style="margin-top: 0; padding: 0 0.5rem 1rem 0.5rem; background: #fff;">
                      <p style="font-size: 14px; color: #4B5563; margin: 0 0 1rem 0; text-align: left;">在安全至上的环境中通过集中化监督、内置防护机制与自动化策略执行来治理 AI 智能体，帮助确保 AI 规模化应用始终合规并与目标一致。</p>
                      <a href="#" style="display: inline-block; color: #1E40AF; font-weight: 500; text-decoration: none; display: flex; align-items: center; font-size: 14px;">
                        降低智能体风险
                        <span style="margin-left: 0.5rem;">→</span>
                      </a>
                    </div>
                  </div>
                </div>
                
                <!-- 右侧视频预览 -->
                <div style="flex: 1; max-width: 500px;">
                  <div style="background-color: #F9FAFB; border: 1px solid #E5E7EB; border-radius: 8px; overflow: hidden;">
                    <div style="position: relative; padding-top: 56.25%; background-color: #000;">
                      <video style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; object-fit: cover;" controls>
                        <source src="/src/assets/mixkit-computer-code-running-on-a-screen-10325-hd-ready.mp4" type="video/mp4">
                        您的浏览器不支持视频标签。
                      </video>
                    </div>
                    <div style="padding: 1rem;">
                      <p style="font-size: 0.875rem; color: #6B7280; margin: 0;">数科AI-coding智能基座的治理功能 (0:10 分钟)</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- 观看watsonx Orchestrate的实际应用 -->
      <section class="see-in-action">
        <div class="container">
          <div class="section-content">
            <h2 class="section-title" style="text-align: left; color: #1f1f1f; font-size: 35px; font-weight: 300;">观看AIcoding的实际应用</h2>
            <div class="video-container" style="position: relative; width: 100%; max-width: 800px; margin: 0 auto; border-radius: 8px; overflow: hidden; background: #f0f0f0;">
              <div class="demo-slider" style="position: relative; padding-top: 56.25%;">
                <img :src="demoImages[currentImageIndex]" :alt="demoTitles[currentImageIndex]" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; object-fit: cover; transition: opacity 0.3s ease;">
                <div class="demo-controls" style="position: absolute; bottom: 20px; right: 20px; display: flex; align-items: center; gap: 10px; background: rgba(0,0,0,0.7); padding: 10px 15px; border-radius: 20px;">
                  <span style="color: white; font-size: 14px;">{{ currentImageIndex + 1 }} / {{ demoImages.length }}</span>
                  <button @click="nextDemoImage" style="background: #1E40AF; color: white; border: none; width: 36px; height: 36px; border-radius: 50%; display: flex; align-items: center; justify-content: center; cursor: pointer; transition: background 0.3s ease;">
                    <span style="font-size: 16px; margin-left: 2px;">▶</span>
                  </button>
                </div>
              </div>
              <div class="demo-info" style="padding: 1rem; background: #fff;">
                <h3 style="font-size: 1rem; font-weight: 600; color: #1f1f1f; margin: 0 0 0.5rem 0;">{{ demoTitles[currentImageIndex] }}</h3>
                <p style="font-size: 0.875rem; color: #6B7280; margin: 0;">{{ demoDescriptions[currentImageIndex] }}</p>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- 利用编排式 AI 重塑工作方式 -->
      <section class="transform-work">
        <div class="container">
          <div class="section-content">
            <h2 class="section-title" style="font-size: 35px; font-weight: 300; color: #1f1f1f; margin: 0 0 3rem 0; text-align: left;">利用编排式 AI 重塑工作方式</h2>
            
            <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 2rem; margin-bottom: 3rem;">
              <!-- 客户服务 -->
              <div style="display: flex; flex-direction: column; gap: 0.5rem;">
                <div style="width: 100px; height: 100px; border-radius: 12px; background: #f0f4ff; display: flex; align-items: center; justify-content: center;">
                  <img src="/src/assets/1.png" alt="客户服务" style="width: 80px; height: 80px; object-fit: contain;" />
                </div>
                <h3 style="font-size: 16px; font-weight: 600; color: #1f1f1f; margin: 0; text-align: left;">客户服务</h3>
                <p style="font-size: 12px; color: #1f1f1f; margin: 0; text-align: left;">通过与现有系统无缝集成的企业级AI技术，跨渠道提供顺畅的支持体验。</p>
                <a href="#" style="display: inline-flex; align-items: center; color: #1E40AF; font-size: 0.875rem; font-weight: 500; text-decoration: none;">
                  减少支持流程中的摩擦
                  <span style="margin-left: 0.5rem;">→</span>
                </a>
              </div>
              
              <!-- 销售 -->
              <div style="display: flex; flex-direction: column; gap: 0.5rem;">
                <div style="width: 100px; height: 100px; border-radius: 12px; background: #f0f4ff; display: flex; align-items: center; justify-content: center;">
                  <img src="/src/assets/2.png" alt="销售" style="width: 80px; height: 80px; object-fit: contain;" />
                </div>
                <h3 style="font-size: 16px; font-weight: 600; color: #1f1f1f; margin: 0; text-align: left;">销售</h3>
                <p style="font-size: 12px; color: #1f1f1f; margin: 0; text-align: left;">利用智能体AI革新销售模式，统一工作流程，实现决策自动化，并跨工具和团队编排行动，让您的团队专注于成交而非点击。</p>
                <a href="#" style="display: inline-flex; align-items: center; color: #1E40AF; font-size: 0.875rem; font-weight: 500; text-decoration: none;">
                  利用智能体AI实现销售自动化
                  <span style="margin-left: 0.5rem;">→</span>
                </a>
              </div>
              
              <!-- 人力资源 -->
              <div style="display: flex; flex-direction: column; gap: 0.5rem;">
                <div style="width: 100px; height: 100px; border-radius: 12px; background: #f0f4ff; display: flex; align-items: center; justify-content: center;">
                  <img src="/src/assets/3.png" alt="人力资源" style="width: 80px; height: 80px; object-fit: contain;" />
                </div>
                <h3 style="font-size: 16px; font-weight: 600; color: #1f1f1f; margin: 0; text-align: left;">人力资源</h3>
                <p style="font-size: 12px; color: #1f1f1f; margin: 0; text-align: left;">通过可与现有系统无缝协作的企业级AI智能体，增强员工、经理和人力资源专业人员的能力。</p>
                <a href="#" style="display: inline-flex; align-items: center; color: #1E40AF; font-size: 0.875rem; font-weight: 500; text-decoration: none;">
                  自动执行复杂的人力资源任务
                  <span style="margin-left: 0.5rem;">→</span>
                </a>
              </div>
              
              <!-- 财务 -->
              <div style="display: flex; flex-direction: column; gap: 0.5rem;">
                <div style="width: 100px; height: 100px; border-radius: 12px; background: #f0f4ff; display: flex; align-items: center; justify-content: center;">
                  <img src="/src/assets/4.png" alt="财务" style="width: 80px; height: 80px; object-fit: contain;" />
                </div>
                <h3 style="font-size: 16px; font-weight: 600; color: #1f1f1f; margin: 0; text-align: left;">财务</h3>
                <p style="font-size: 12px; color: #1f1f1f; margin: 0; text-align: left;">无需代码，借助AI智能体赋能财务团队，提升工作效率、数据准确性与决策质量。</p>
                <a href="#" style="display: inline-flex; align-items: center; color: #1E40AF; font-size: 0.875rem; font-weight: 500; text-decoration: none;">
                  加速财务流程
                  <span style="margin-left: 0.5rem;">→</span>
                </a>
              </div>
              
              <!-- 采购 -->
              <div style="display: flex; flex-direction: column; gap: 0.5rem;">
                <div style="width: 100px; height: 100px; border-radius: 12px; background: #f0f4ff; display: flex; align-items: center; justify-content: center;">
                  <img src="/src/assets/5.png" alt="采购" style="width: 80px; height: 80px; object-fit: contain;" />
                </div>
                <h3 style="font-size: 16px; font-weight: 600; color: #1f1f1f; margin: 0; text-align: left;">采购</h3>
                <p style="font-size: 12px; color: #1f1f1f; margin: 0; text-align: left;">通过架构智能体连接全生态，提升供应链弹性并优化成本。</p>
                <a href="#" style="display: inline-flex; align-items: center; color: #1E40AF; font-size: 0.875rem; font-weight: 500; text-decoration: none;">
                  提高生产力和效率
                  <span style="margin-left: 0.5rem;">→</span>
                </a>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- 查看各行业的成果 -->
      <section class="industry-results">
        <div class="container">
          <div class="section-content">

            <h2 class="section-title" style="font-size: 35px; font-weight: 300; text-align: left; margin: 0 0 2rem 0; color: #1f1f1f;">查看各行业的成果</h2>
            
            <!-- 厂商导航 -->
            <div style="display: flex; gap: 1px; background: #E5E7EB; margin-bottom: 2rem; border-radius: 8px; overflow: hidden;">
              <div 
                v-for="company in companies" 
                :key="company.id"
                @click="selectCompany(company.id)"
                :style="{
                  flex: 1,
                  height: '100px',
                  background: selectedCompany === company.id ? '#fff' : '#F9FAFB',
                  borderBottom: selectedCompany === company.id ? '3px solid #1E40AF' : '3px solid transparent',
                  cursor: 'pointer',
                  transition: 'all 0.3s ease',
                  display: 'flex',
                  alignItems: 'center',
                  justifyContent: 'center'
                }"
              >
                <img :src="company.logo" :alt="company.name" :style="{
                  width: '100%',
                  height: '100%',
                  objectFit: 'contain'
                }" />
              </div>
            </div>
            
            <!-- UFC 内容 -->
            <div v-if="selectedCompany === 'ufc'" style="display: flex; gap: 3rem; align-items: flex-start; margin-bottom: 3rem;">
              <div style="flex: 1;">
                <h3 style="font-size: 24px; font-weight: 600; color: #1f1f1f; margin: 0 0 1rem 0; display: flex;">UFC</h3>
                <p style="font-size: 14px; color: #6B7280; margin: 0 0 2rem 0; line-height: 1.5; display: flex; text-align: left;">UFC与IBM密切合作，简化并扩展40多个现场赛事洞察分析生成功能，以提供快速、智能的内容。</p>
                <div style="display: flex; gap: 2rem; margin-bottom: 2rem;">
                  <div style="display: flex; flex-direction: column;">
                    <span style="font-size: 1.5rem; font-weight: 600; color: #1E40AF; margin-bottom: 0.5rem;">3x</span>
                    <span style="font-size: 12px; color: #6B7280;">洞察分析量预估增幅</span>
                  </div>
                  <div style="display: flex; flex-direction: column;">
                    <span style="font-size: 1.5rem; font-weight: 600; color: #1E40AF; margin-bottom: 0.5rem;">40%</span>
                    <span style="font-size: 12px; color: #6B7280;">查询生成时间预估降幅</span>
                  </div>
                </div>
                <a href="#" style="display: flex; align-items: center; color: #1E40AF; font-size: 14px; font-weight: 500; text-decoration: none;">
                  阅读成功案例
                  <span style="margin-left: 0.5rem;">→</span>
                </a>
              </div>
              <div style="flex: 1; max-width: 500px;">
                <img src="https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=UFC%20fighters%20with%20gloves%20touching%20fists%20in%20octagon%20arena&image_size=landscape_16_9" alt="UFC" style="width: 100%; height: auto; border-radius: 8px; object-fit: cover;" />
              </div>
            </div>

            <!-- Ferrari 内容 -->
            <div v-if="selectedCompany === 'ferrari'" style="display: flex; gap: 3rem; align-items: flex-start; margin-bottom: 3rem;">
              <div style="flex: 1;">
                <h3 style="font-size: 24px; font-weight: 600; color: #1f1f1f; margin: 0 0 1rem 0; display: flex;">Scuderia Ferrari HP</h3>
                <p style="font-size: 14px; color: #6B7280; margin: 0 0 2rem 0; line-height: 1.5; text-align: left;">Scuderia Ferrari HP如何通过IBM Granite模型提供实时赛事解说来提升车手体验，该模型可解读数百万数据点来进行深入的洞察分析。</p>
                <div style="display: flex; gap: 2rem; margin-bottom: 2rem;">
                  <div style="display: flex; flex-direction: column;">
                    <span style="font-size: 1.5rem; font-weight: 600; color: #1E40AF; margin-bottom: 0.5rem;">2X</span>
                    <span style="font-size: 12px; color: #6B7280;">每日活跃用户人数上升幅度</span>
                  </div>
                  <div style="display: flex; flex-direction: column;">
                    <span style="font-size: 1.5rem; font-weight: 600; color: #1E40AF; margin-bottom: 0.5rem;">35%</span>
                    <span style="font-size: 12px; color: #6B7280;">投入于应用程序的平均时间增加幅度</span>
                  </div>
                </div>
                <a href="#" style="display: flex; align-items: center; color: #1E40AF; font-size: 14px; font-weight: 500; text-decoration: none;">
                  阅读成功案例
                  <span style="margin-left: 0.5rem;">→</span>
                </a>
              </div>
              <div style="flex: 1; max-width: 500px;">
                <img src="https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=Ferrari%20F1%20race%20car%20with%20IBM%20logo%20on%20rear%20wing&image_size=landscape_16_9" alt="Ferrari" style="width: 100%; height: auto; border-radius: 8px; object-fit: cover;" />
              </div>
            </div>

            <!-- D&B 内容 -->
            <div v-if="selectedCompany === 'dnb'" style="display: flex; gap: 3rem; align-items: flex-start; margin-bottom: 3rem;">
              <div style="flex: 1;">
                <h3 style="font-size: 24px; font-weight: 600; color: #1f1f1f; margin: 0 0 1rem 0; display: flex;">Dun & Bradstreet</h3>
                <p style="font-size: 14px; color: #6B7280; margin: 0 0 2rem 0; line-height: 1.5; text-align: left;">Dun & Bradstreet通过AI驱动的供应链风险评估，将采购任务所花费的时间减少了20%。</p>
                <div style="display: flex; gap: 2rem; margin-bottom: 2rem;">
                  <div style="display: flex; flex-direction: column;">
                    <span style="font-size: 1.5rem; font-weight: 600; color: #1E40AF; margin-bottom: 0.5rem;">10%-20%</span>
                    <span style="font-size: 12px; color: #6B7280;">采购任务所需时间预计减少幅度</span>
                  </div>
                  <div style="display: flex; flex-direction: column;">
                    <span style="font-size: 1.5rem; font-weight: 600; color: #1E40AF; margin-bottom: 0.5rem;">360</span>
                    <span style="font-size: 12px; color: #6B7280;">度得分分析帮助供应商风险评估</span>
                  </div>
                </div>
                <a href="#" style="display: flex; align-items: center; color: #1E40AF; font-size: 14px; font-weight: 500; text-decoration: none;">
                  阅读成功案例
                  <span style="margin-left: 0.5rem;">→</span>
                </a>
              </div>
              <div style="flex: 1; max-width: 500px;">
                <img src="https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=Businessman%20in%20suit%20working%20on%20laptop%20in%20modern%20office&image_size=landscape_16_9" alt="D&B" style="width: 100%; height: auto; border-radius: 8px; object-fit: cover;" />
              </div>
            </div>

            <!-- IBM 内容 -->
            <div v-if="selectedCompany === 'ibm'" style="display: flex; gap: 3rem; align-items: flex-start; margin-bottom: 3rem;">
              <div style="flex: 1;">
                <h3 style="font-size: 24px; font-weight: 600; color: #1f1f1f; margin: 0 0 1rem 0; display: flex;">IBM</h3>
                <p style="font-size: 14px; color: #6B7280; margin: 0 0 2rem 0; line-height: 1.5; text-align: left;">IBM HR利用IBM watsonx Orchestrate提升了员工体验，在每年超过2000万次的HR请求中，有94%得到即时解决，让人力资源员工能够专注于战略性的高价值工作。</p>
                <div style="display: flex; gap: 2rem; margin-bottom: 2rem;">
                  <div style="display: flex; flex-direction: column;">
                    <span style="font-size: 1.5rem; font-weight: 600; color: #1E40AF; margin-bottom: 0.5rem;">94%</span>
                    <span style="font-size: 12px; color: #6B7280;">常见问题的解决率</span>
                  </div>
                  <div style="display: flex; flex-direction: column;">
                    <span style="font-size: 1.5rem; font-weight: 600; color: #1E40AF; margin-bottom: 0.5rem;">75%</span>
                    <span style="font-size: 12px; color: #6B7280;">2016年以来发起的支持工单减少幅度</span>
                  </div>
                </div>
                <a href="#" style="display: flex; align-items: center; color: #1E40AF; font-size: 14px; font-weight: 500; text-decoration: none;">
                  了解有关AskHR的更多信息
                  <span style="margin-left: 0.5rem;">→</span>
                </a>
              </div>
              <div style="flex: 1; max-width: 500px;">
                <img src="https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=HR%20related%20illustration%20with%20people%20icons%20and%20documents%20on%20purple%20background&image_size=landscape_16_9" alt="IBM" style="width: 100%; height: auto; border-radius: 8px; object-fit: cover;" />
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- 找到您需要的支持 -->
      <section class="find-support">
        <div class="container">
          <div class="section-content">
            <h2 class="section-title" style="font-size: 35px; font-weight: 300; text-align: left; margin: 0 0 1.5rem 0; color: #1f1f1f;">连接能为您的工作赋能的所有工具</h2>
            <div style="display: flex; gap: 3rem; align-items: center; margin-bottom: 3rem;">
              <div style="flex: 1;">
                <p style="font-size: 14px; color: #6B7280; margin: 0 0 2rem 0; line-height: 1.5; text-align: left;">通过将AIcoding智能基座与您的现有企业工具和工作流程集成，释放 AI 的更多价值。无缝连接智能体、应用程序和数据，在整个企业内自动执行工作、优化决策，并安全扩展编排。</p>
                <a href="#" style="display: flex; align-items: center; color: #1E40AF; font-size: 14px; font-weight: 500; text-decoration: none;">
                  了解有关AIcoding智能基座的更多信息
                  <span style="margin-left: 0.5rem;">→</span>
                </a>
              </div>
              <div style="flex: 1; max-width: 500px;">
                <img src="/src/assets/10.png" alt="集成示意图" style="width: 100%; height: auto; border-radius: 8px; object-fit: cover;" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 后续步骤 -->
      <section class="next-steps">
        <div class="container">
          <div class="section-content">
            <h2 class="section-title" style="font-size: 35px; font-weight: 300; text-align: left; margin: 0 0 0.5rem 0; color: #1f1f1f;">后续步骤</h2>
            <p style="font-size: 14px; color: #6B7280; margin: 0 0 1rem 0; line-height: 1.5; text-align: left;">全面掌控您的 AI 智能体生态系统。预约会议观看AIcoding智能基座实操演示。</p>
            <div style="display: flex; gap: 1rem; margin-bottom: 1rem;">
              <a href="#" style="display: inline-flex; align-items: center; padding: 0.75rem 1.5rem; background: #1E40AF; color: white; border-radius: 4px; text-decoration: none; font-weight: 500; width: 200px; height: 40px;">
                开始免费试用
                <span style="margin-left: 0.5rem;">→</span>
              </a>
              <a href="#" style="display: inline-flex; align-items: center; padding: 0.75rem 1.5rem; background: white; color: #1E40AF; border: 1px solid #1E40AF; border-radius: 4px; text-decoration: none; font-weight: 500; width: 200px; height: 40px;">
                预约实时演示
                <span style="margin-left: 0.5rem;">→</span>
              </a>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- 联通数科页脚 -->
    <footer style="background: #000; color: #fff; padding: 1rem 0;">
      <div class="container">
        <div style="display: flex; justify-content: space-between; align-items: center; font-size: 14px;">
          <div style="display: flex; gap: 2rem;">
            <a href="#" style="color: #ccc; text-decoration: none;">联系联通数科</a>
            <a href="#" style="color: #ccc; text-decoration: none;">隐私政策</a>
          </div>
          <div style="display: flex; gap: 2rem;">
            <a href="#" style="color: #ccc; text-decoration: none;">使用条款</a>
            <a href="#" style="color: #ccc; text-decoration: none;">无障碍访问</a>
          </div>
          <div style="color: #999;">
            沪ICP备XXX号
          </div>
        </div>
      </div>
    </footer>

  </div>
</template>

<style>
:root {
  --ibm-blue: #0066cc;
  --ibm-dark-blue: #003366;
  --ibm-light-blue: #e6f0fa;
  --ibm-gray: #f0f2f5;
  --ibm-dark-gray: #666666;
  --white: #ffffff;
  --text-dark: #333333;
  --text-medium: #666666;
  --border-light: #e5e7eb;
  --shadow-sm: 0 1px 3px 0 rgba(0, 0, 0, 0.1), 0 1px 2px 0 rgba(0, 0, 0, 0.06);
  --shadow-md: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: 'IBM Plex Sans', sans-serif;
  color: var(--text-dark);
  line-height: 1.6;
}

/* 容器 */
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
}

/* 应用容器 */
.app-container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

/* 导航栏 */
.navbar {
  background-color: var(--white);
  box-shadow: var(--shadow-sm);
  padding: 0.75rem 0;
}

.navbar-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.navbar-left {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.logo {
  height: 2rem;
}

.navbar-nav {
  display: none;
  gap: 0.25rem;
}

@media (min-width: 768px) {
  .navbar-nav {
    display: flex;
  }
}

.nav-link {
  padding: 0.5rem 0.75rem;
  font-size: 0.875rem;
  font-weight: 500;
  color: var(--text-dark);
  text-decoration: none;
  transition: color 0.2s ease-in-out;
}

.nav-link:hover {
  color: var(--ibm-blue);
}

.navbar-right {
  display: flex;
  gap: 1rem;
  align-items: center;
}

/* 按钮 */
.btn-primary {
  background-color: var(--ibm-blue);
  color: var(--white);
  padding: 0.5rem 1rem;
  border-radius: 0.375rem;
  text-decoration: none;
  font-weight: 500;
  transition: background-color 0.2s ease-in-out;
  display: inline-block;
  text-align: center;
}

.btn-primary:hover {
  background-color: var(--ibm-dark-blue);
}

.btn-secondary {
  border: 1px solid var(--ibm-blue);
  color: var(--ibm-blue);
  padding: 0.5rem 1rem;
  border-radius: 0.375rem;
  text-decoration: none;
  font-weight: 500;
  transition: background-color 0.2s ease-in-out;
  display: inline-block;
  text-align: center;
}

.btn-secondary:hover {
  background-color: var(--ibm-light-blue);
}

/* 面包屑导航 */
.breadcrumb {
  background-color: var(--ibm-gray);
  padding: 0.75rem 0;
}

.breadcrumb-content {
  display: flex;
  align-items: center;
  font-size: 0.875rem;
  color: var(--ibm-dark-gray);
}

.breadcrumb-link {
  color: var(--ibm-dark-gray);
  text-decoration: none;
  transition: color 0.2s ease-in-out;
}

.breadcrumb-link:hover {
  color: var(--ibm-blue);
}

.breadcrumb-separator {
  margin: 0 0.5rem;
}

.breadcrumb-current {
  color: var(--text-dark);
}

/* 英雄区域 */
.hero {
  position: relative;
  min-height: 500px;
  display: flex;
  align-items: center;
  padding: 0 2rem;
  overflow: hidden;
  background-color: white;
}

.hero-video-bg {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
}

.hero-video {
  width: 1124px;
  height: 100%;
  object-fit: cover;
  z-index: 1;
  box-shadow: none;
  margin-left: 0px;
  margin-right: 0px;
  text-align: justify;
}

.video-left-gradient {
  position: absolute;
  top: 0;
  left: 0;
  width: 70%;
  height: 100%;
  background: linear-gradient(90deg, rgba(255, 255, 255, 1) 0%, rgba(255, 255, 255, 0) 100%);
  z-index: 2;
}

.hero-content {
  max-width: 1200px;
  width: 100%;
  z-index: 3;
  position: relative;
  margin: 0 auto;
}

.hero-text {
  max-width: 600px;
  text-align: left;
}

.hero-title {
  font-size: 3rem;
  font-weight: 700;
  margin-bottom: 1.5rem;
  color: var(--ibm-dark-blue);
  text-shadow: 1px 1px 2px rgba(255, 255, 255, 0.8);
  line-height: 1.1;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.hero-title-line {
  display: block;
}

.hero-title-line.highlight {
  color: var(--ibm-blue);
  font-weight: 800;
}

.hero-subtitle {
  font-size: 1.25rem;
  margin-bottom: 2.5rem;
  color: var(--ibm-dark-gray);
  text-shadow: 1px 1px 2px rgba(255, 255, 255, 0.8);
  max-width: 500px;
}

.hero-buttons {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  margin-bottom: 0;
  justify-content: flex-start;
}

@media (min-width: 640px) {
  .hero-buttons {
    flex-direction: row;
  }
}

@media (max-width: 768px) {
  .hero-text {
    max-width: 100%;
    text-align: center;
  }
  
  .hero-title {
    font-size: 2.5rem;
  }
}

/* 标签导航 */
.tab-nav {
  background-color: var(--white);
  border-bottom: 1px solid var(--border-light);
}

.tab-nav-content {
  display: flex;
  overflow-x: auto;
  gap: 0.25rem;
}

.tab-link {
  padding: 0.75rem 1rem;
  font-weight: 500;
  color: var(--text-dark);
  text-decoration: none;
  transition: color 0.2s ease-in-out;
  white-space: nowrap;
}

.tab-link:hover {
  color: var(--ibm-blue);
}

.tab-active {
  padding: 0.75rem 1rem;
  font-weight: 500;
  color: var(--ibm-blue);
  text-decoration: none;
  border-bottom: 2px solid var(--ibm-blue);
  white-space: nowrap;
}

/* 主要内容 */
main {
  flex: 1;
}

/* 通用部分样式 */
.maximize-roi,
.see-in-action,
.industry-results,
.next-steps {
  background-color: var(--white);
  padding: 2rem 0;
}

.operate-agents,
.transform-work,
.find-support {
  background-color: var(--ibm-gray);
  padding: 4rem 0;
}

.section-content {
  max-width: 4xl;
  margin: 0 auto;
}

.section-title {
  font-size: 1.875rem;
  font-weight: 700;
  margin-bottom: 1.5rem;
  color: var(--ibm-dark-blue);
}

.section-description {
  font-size: 1.125rem;
  margin-bottom: 2rem;
  color: var(--ibm-dark-gray);
}

/* 特性列表 */
.feature-list {
  list-style: none;
  margin-bottom: 3rem;
}

.feature-item {
  display: flex;
  align-items: flex-start;
  margin-bottom: 1rem;
}

.feature-bullet {
  color: var(--ibm-blue);
  margin-right: 0.75rem;
  font-size: 1.25rem;
  line-height: 1.2;
}

/* 视频容器 */
.video-container {
  aspect-ratio: 16 / 9;
  background-color: #f3f4f6;
  border-radius: 0.5rem;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 2rem;
}

.video-content {
  text-align: center;
  padding: 2rem;
}

.video-title {
  font-size: 1.125rem;
  font-weight: 500;
  margin-bottom: 1rem;
  color: var(--text-dark);
}

.video-play-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 4rem;
  height: 4rem;
  background-color: var(--ibm-blue);
  border-radius: 50%;
  color: var(--white);
  cursor: pointer;
  transition: background-color 0.2s ease-in-out;
}

.video-play-button:hover {
  background-color: var(--ibm-dark-blue);
}

.video-play-button.small {
  width: 3rem;
  height: 3rem;
}

.play-icon {
  font-size: 1.5rem;
  margin-left: 0.25rem;
}

/* 功能卡片 */
.feature-cards {
  display: grid;
  grid-template-columns: 1fr;
  gap: 2rem;
  margin-bottom: 4rem;
}

@media (min-width: 768px) {
  .feature-cards {
    grid-template-columns: repeat(2, 1fr);
  }
}

.feature-card {
  background-color: var(--white);
  border: 1px solid var(--border-light);
  border-radius: 0.5rem;
  padding: 1.5rem;
  transition: box-shadow 0.2s ease-in-out;
}

.feature-card:hover {
  box-shadow: var(--shadow-md);
}

.feature-card-title {
  font-size: 1.5rem;
  font-weight: 600;
  margin-bottom: 1rem;
  color: var(--ibm-dark-blue);
}

.feature-card-description {
  margin-bottom: 1rem;
  color: var(--text-medium);
}

.feature-card-video {
  aspect-ratio: 16 / 9;
  background-color: #f3f4f6;
  border-radius: 0.5rem;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* 角色卡片 */
.role-cards {
  display: grid;
  grid-template-columns: 1fr;
  gap: 2rem;
  margin-bottom: 3rem;
}

@media (min-width: 768px) {
  .role-cards {
    grid-template-columns: repeat(2, 1fr);
  }
}

.role-card {
  background-color: var(--white);
  border: 1px solid var(--border-light);
  border-radius: 0.5rem;
  padding: 1.5rem;
  transition: box-shadow 0.2s ease-in-out;
}

.role-card:hover {
  box-shadow: var(--shadow-md);
}

.role-card-title {
  font-size: 1.25rem;
  font-weight: 600;
  margin-bottom: 0.5rem;
  color: var(--ibm-dark-blue);
}

.role-card-description {
  color: var(--text-medium);
}

/* 行业卡片 */
.industry-cards {
  display: grid;
  grid-template-columns: 1fr;
  gap: 2rem;
  margin-bottom: 3rem;
}

@media (min-width: 768px) {
  .industry-cards {
    grid-template-columns: repeat(3, 1fr);
  }
}

.industry-card {
  text-align: center;
}

.industry-card-logo {
  height: 4rem;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 1rem;
}

.industry-card-title {
  font-size: 1.25rem;
  font-weight: 600;
  margin-bottom: 0.5rem;
  color: var(--ibm-dark-blue);
}

.industry-card-description {
  color: var(--ibm-dark-gray);
}

/* 支持卡片 */
.support-cards {
  display: grid;
  grid-template-columns: 1fr;
  gap: 2rem;
}

@media (min-width: 768px) {
  .support-cards {
    grid-template-columns: repeat(2, 1fr);
  }
}

.support-card {
  background-color: var(--white);
  border: 1px solid var(--border-light);
  border-radius: 0.5rem;
  padding: 1.5rem;
  transition: box-shadow 0.2s ease-in-out;
}

.support-card:hover {
  box-shadow: var(--shadow-md);
}

.support-card-title {
  font-size: 1.25rem;
  font-weight: 600;
  margin-bottom: 1rem;
  color: var(--ibm-dark-blue);
}

.support-card-description {
  color: var(--ibm-dark-gray);
}

/* 后续步骤 */
.next-steps-card {
  background-color: var(--ibm-light-blue);
  border-radius: 0.5rem;
  padding: 2rem;
  text-align: center;
}

.next-steps-buttons {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  justify-content: center;
}

@media (min-width: 640px) {
  .next-steps-buttons {
    flex-direction: row;
  }
}

/* Get started card */
.get-started-card {
  display: flex;
  flex-direction: column;
  gap: 2rem;
  margin-top: 2rem;
  padding: 2rem;
  background-color: var(--white);
  border-radius: 0.5rem;
  box-shadow: var(--shadow-sm);
}

@media (min-width: 768px) {
  .get-started-card {
    flex-direction: row;
    align-items: center;
  }
}

.get-started-content {
  flex: 1;
}

.get-started-title {
  font-size: 1.5rem;
  font-weight: 600;
  margin-bottom: 1rem;
  color: var(--ibm-dark-blue);
}

.get-started-description {
  margin-bottom: 1.5rem;
  color: var(--ibm-dark-gray);
}

.get-started-image {
  flex-shrink: 0;
}

/* Operation flow image */
.operation-flow-image {
  margin: 2rem 0;
  display: flex;
  justify-content: center;
}

/* Black background video */
.black-bg-video {
  background-color: #000;
  color: var(--white);
  border-radius: 0.5rem;
  overflow: hidden;
  margin: 2rem 0;
}

.black-bg-content {
  padding: 3rem 2rem;
  text-align: center;
  position: relative;
}

.black-bg-title {
  font-size: 2rem;
  font-weight: 700;
  margin-bottom: 1rem;
}

.black-bg-subtitle {
  font-size: 1.25rem;
  margin-bottom: 2rem;
  opacity: 0.9;
}

.video-thumbnail {
  margin-top: 2rem;
  position: relative;
  display: inline-block;
}

/* UFC image */
.ufc-image {
  margin: 2rem 0;
  display: flex;
  justify-content: center;
}

/* 页脚 */
.footer {
  background-color: var(--ibm-dark-blue);
  color: var(--white);
  padding: 3rem 0;
}

.footer-content {
  display: grid;
  grid-template-columns: 1fr;
  gap: 2rem;
  margin-bottom: 2rem;
}

@media (min-width: 768px) {
  .footer-content {
    grid-template-columns: repeat(4, 1fr);
  }
}

.footer-column-title {
  font-size: 1.125rem;
  font-weight: 600;
  margin-bottom: 1rem;
}

.footer-links {
  list-style: none;
}

.footer-link {
  color: var(--white);
  text-decoration: none;
  margin-bottom: 0.5rem;
  display: block;
  transition: color 0.2s ease-in-out;
}

.footer-link:hover {
  color: var(--ibm-light-blue);
}

.footer-bottom {
  border-top: 1px solid rgba(255, 255, 255, 0.2);
  padding-top: 2rem;
  text-align: center;
}

.footer-copyright {
  font-size: 0.875rem;
  color: rgba(255, 255, 255, 0.7);
}
</style>