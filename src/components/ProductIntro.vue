<template>
  <section class="product-intro">
    <div class="container">
      <div class="intro-grid">
        <div class="intro-text">
          <h2 class="section-title">产品简介</h2>
          <p class="intro-description">
            <strong>智识领航</strong>是基于多智能体（Multi-Agent）协同架构的科研成果认领系统，
            专门解决学术界"同名异人"和"同人异名"的身份歧义难题。
          </p>
          
          <!-- 核心挑战与特性并排布局 -->
          <div class="challenge-features-grid">
            <!-- 核心挑战模块 -->
            <div class="problem-showcase">
              <h3>核心挑战</h3>
              <div class="challenge-cards">
                <div class="challenge-card same-person" @click="showChallengeDetail('samePerson')">
                  <h4>同人异名</h4>
                  <p>同一作者的多种姓名表达</p>
                  <div class="examples">
                    <span class="name-tag">潘单凌</span>
                    <span class="name-tag">Pan Shan Ling</span>
                    <span class="name-tag">Pan S.L.</span>
                  </div>
                </div>
                <div class="challenge-card different-person" @click="showChallengeDetail('differentPerson')">
                  <h4>同名异人</h4>
                  <p>不同研究者共享相同姓名</p>
                  <div class="examples">
                    <span class="name-tag">王伟 (AI领域)</span>
                    <span class="name-tag">王伟 (生物学)</span>
                    <span class="name-tag">王伟 (物理学)</span>
                  </div>
                </div>
              </div>
            </div>
            
            <!-- 产品特性列表 -->
            <div class="feature-list">
              <div class="feature-item" v-for="(feature, index) in features" :key="index">
                <div class="feature-icon">{{ feature.icon }}</div>
                <div class="feature-content">
                  <h3>{{ feature.title }}</h3>
                  <p>{{ feature.description }}</p>
                </div>
              </div>
            </div>
          </div>

          <!-- 动态GIF展示 -->
          <div class="gif-section">
            <img src="/data/成果认领.gif" alt="成果认领动态演示" class="intro-gif" />
          </div>
        </div>
        <!-- 横向排列，右侧可留空或后续补充视觉内容 -->
        <div class="intro-visual"></div>
      </div>
    </div>
    
    <!-- 挑战详情弹窗 -->
    <div v-if="showModal" class="modal-overlay" @click="closeModal">
      <div class="modal-content" @click.stop>
        <button class="close-btn" @click="closeModal">×</button>
        <h3>{{ modalData.title }}</h3>
        <p>{{ modalData.description }}</p>
        <div class="modal-examples">
          <p><strong>具体示例：</strong></p>
          <ul>
            <li v-for="example in modalData.examples" :key="example">{{ example }}</li>
          </ul>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, reactive } from 'vue'


const features = reactive([
  {
    icon: '🤖',
    title: '多智能体协同',
    description: '通过6个小裁判Agent + 1个大裁判Agent分工协作，实现多维度特征匹配与验证'
  },
  {
    icon: '🎯',
    title: '精准身份识别',
    description: '融合领域、主题、方法、合作者、机构、期刊等六大维度特征，精确区分同名作者'
  },
  {
    icon: '⚡',
    title: '高效处理',
    description: '基于RAG检索与LLM推理，快速处理大规模学术数据认领任务'
  },
  {
    icon: '📊',
    title: '可视化分析',
    description: '提供直观的匹配结果展示与置信度分析，辅助人工审核决策'
  }
])



const showModal = ref(false)
const modalData = reactive({
  title: '',
  description: '',
  examples: [] as string[]
})

const challengeDetails = {
  samePerson: {
    title: '同人异名挑战',
    description: '同一位研究者由于姓名书写格式、缩写习惯或音译差异导致的多个名称变体问题。这种现象在国际学术交流中尤为常见，会导致同一作者的学术成果被错误分散。',
    examples: [
      '中文姓名与英文音译：张三 → Zhang San, Zang San',
      '英文缩写形式：John Smith → J. Smith, J.S.',
      '姓名顺序差异：Li Wei → Wei Li',
      '特殊字符处理：José María → Jose Maria'
    ]
  },
  differentPerson: {
    title: '同名异人挑战',
    description: '不同的研究者共享相同或相似的姓名，特别是在高频姓名（如中文的"王伟"、"李娜"等）情况下。如果不加以区分，会导致不同作者的学术成果被错误合并。',
    examples: [
      '高频中文姓名：王伟（计算机）vs 王伟（医学）',
      '常见英文姓名：John Smith（物理）vs John Smith（化学）',
      '跨国同名：Zhang Wei（中国）vs Zhang Wei（新加坡）',
      '同机构同名：李明（清华AI实验室）vs 李明（清华材料系）'
    ]
  }
}

const showChallengeDetail = (type: keyof typeof challengeDetails) => {
  const detail = challengeDetails[type]
  modalData.title = detail.title
  modalData.description = detail.description
  modalData.examples = detail.examples
  showModal.value = true
}

const closeModal = () => {
  showModal.value = false
}
</script>

<style scoped>
.product-intro {
  padding: 80px 0;
  background: rgba(0, 0, 0, 0.1);
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 40px;
}

.intro-grid {
  display: flex;
  flex-direction: row;
  gap: 60px;
  align-items: flex-start;
}
/* 动态GIF样式 */
.gif-section {
  text-align: center;
  margin: 32px 0 0 0;
}
/* 让gif图自适应屏幕，最大宽度420px，移动端最大100% */
/* 放大gif图最大宽度到520px */
.intro-gif {
  display: block;
  width: 100%;
  max-width: 1200px; /* 与.container一致 */
  height: auto;
  border: 4px solid #ff7e5f;
  border-radius: 10px;
  box-shadow: 0 4px 16px rgba(255, 126, 95, 0.15);
  /* 去除动画效果 */
  margin: 0 auto;
}

@media (max-width: 600px) {
  .intro-gif {
    max-width: 100%;
  }
}
@keyframes pulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.04); }
}

.section-title {
  color: #ff7e5f;
  font-size: 2.5rem;
  margin-bottom: 30px;
  border-bottom: 3px solid #feb47b;
  padding-bottom: 15px;
  display: inline-block;
}

.intro-description {
  font-size: 1.2rem;
  line-height: 1.8;
  margin-bottom: 40px;
  color: #e0e0e0;
}

/* 核心挑战与特性并排布局 */
.challenge-features-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 40px;
  margin-top: 40px;
  align-items: start;
}

.feature-list {
  display: grid;
  gap: 20px;
}

.feature-item {
  display: flex;
  align-items: flex-start;
  gap: 15px;
  padding: 20px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 10px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  transition: all 0.3s ease;
  animation: slideInLeft 0.6s ease-out;
}

.feature-item:hover {
  transform: translateX(10px);
  background: rgba(255, 255, 255, 0.08);
}

.feature-icon {
  font-size: 2rem;
  flex-shrink: 0;
}

.feature-content h3 {
  color: #feb47b;
  margin-bottom: 8px;
  font-size: 1.2rem;
}

.feature-content p {
  color: #c0c0c0;
  line-height: 1.6;
}

.intro-visual {
  animation: slideInRight 0.6s ease-out;
}

/* 核心挑战模块样式调整 */
.problem-showcase {
  background: rgba(46, 46, 63, 0.8);
  border-radius: 12px;
  padding: 20px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  width: 100%;
  box-sizing: border-box;
  height: 100%; /* 与右侧特性列表高度一致 */
}

.problem-showcase h3 {
  color: #ff7e5f;
  font-size: 1.8rem;
  margin-bottom: 25px;
  text-align: center;
}

.challenge-cards {
  display: grid;
  gap: 20px;
}

.challenge-card h4 {
  font-size: 1.3rem;
  margin-bottom: 10px;
}

.challenge-card p {
  font-size: 1rem;
  margin-bottom: 15px;
}

.challenge-card {
  background: rgba(255, 255, 255, 0.05);
  border-radius: 10px;
  padding: 20px;
  cursor: pointer;
  transition: all 0.3s ease;
  border: 2px solid transparent;
}

.challenge-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
}

.challenge-card.same-person {
  border-color: #4CAF50;
}

.challenge-card.same-person:hover {
  border-color: #66BB6A;
  background: rgba(76, 175, 80, 0.1);
}

.challenge-card.different-person {
  border-color: #FF5722;
}

.challenge-card.different-person:hover {
  border-color: #FF7043;
  background: rgba(255, 87, 34, 0.1);
}

.challenge-card h4 {
  color: #feb47b;
  margin-bottom: 10px;
  font-size: 1.3rem;
}

.challenge-card p {
  color: #c0c0c0;
  margin-bottom: 15px;
  line-height: 1.5;
}

.examples {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.name-tag {
  background: rgba(255, 126, 95, 0.2);
  color: #feb47b;
  padding: 4px 8px;
  border-radius: 15px;
  font-size: 0.85rem;
  border: 1px solid rgba(255, 126, 95, 0.3);
}

/* 弹窗样式 */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  animation: fadeIn 0.3s ease;
}

.modal-content {
  background: #2e2e3f;
  border-radius: 15px;
  padding: 30px;
  max-width: 600px;
  width: 90%;
  max-height: 80vh;
  overflow-y: auto;
  position: relative;
  border: 1px solid rgba(255, 255, 255, 0.2);
  animation: slideInDown 0.3s ease;
}

@keyframes slideInDown {
  from {
    opacity: 0;
    transform: translateY(-50px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.close-btn {
  position: absolute;
  top: 15px;
  right: 20px;
  background: none;
  border: none;
  font-size: 2rem;
  color: #ff7e5f;
  cursor: pointer;
  transition: color 0.3s ease;
}

.close-btn:hover {
  color: #feb47b;
}

.modal-content h3 {
  color: #ff7e5f;
  font-size: 1.8rem;
  margin-bottom: 20px;
}

.modal-content p {
  color: #e0e0e0;
  line-height: 1.6;
  margin-bottom: 20px;
}

.modal-examples ul {
  padding-left: 20px;
}

.modal-examples li {
  color: #c0c0c0;
  margin-bottom: 8px;
  line-height: 1.5;
}

@media (max-width: 768px) {
  .intro-grid {
    grid-template-columns: 1fr;
    gap: 40px;
  }
  
  .challenge-features-grid {
    grid-template-columns: 1fr;
    gap: 30px;
  }
  
  .section-title {
    font-size: 2rem;
  }
  
  .intro-description {
    font-size: 1.1rem;
  }
  
  .feature-item {
    flex-direction: column;
    text-align: center;
  }
  
  .challenge-cards {
    grid-template-columns: 1fr;
  }
  
  .problem-showcase {
    height: auto;
  }
}
</style>