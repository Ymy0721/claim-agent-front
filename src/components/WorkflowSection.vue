<template>
  <section class="workflow-section">
    <div class="container">
      <h2 class="section-title">Multi-Agent工作流程</h2>
      <p class="section-description">
        基于6个专业小裁判Agent + 1个大裁判Agent的协同工作机制，通过多维度特征分析实现精准的学术成果认领
      </p>
      
      <div class="workflow-container vertical-layout">
        <div class="workflow-diagram">
          <div class="center-node">
            <div class="main-agent">
              <div class="agent-icon">🎯</div>
              <div class="agent-name">主控路由Agent</div>
              <div class="agent-desc">任务调度与分发</div>
            </div>
          </div>
          <div class="agent-circle">
            <div 
              v-for="(agent, index) in agents" 
              :key="index"
              class="agent-node"
              :class="`agent-${index + 1}`"
              @click="showAgentDetail(agent)"
              @mouseenter="highlightAgent(index)"
              @mouseleave="unhighlightAgent"
            >
              <div class="agent-icon">{{ agent.icon }}</div>
              <div class="agent-name">{{ agent.name }}</div>
              <div class="agent-feature">{{ agent.feature }}</div>
            </div>
          </div>
          <!-- 连接线 -->
          <svg class="connection-lines" viewBox="0 0 400 400">
            <g v-for="index in agents.length" :key="`line-${index - 1}`">
              <line
                :x1="200" :y1="200"
                :x2="getAgentPosition(index - 1).x"
                :y2="getAgentPosition(index - 1).y"
                :class="['connection-line', highlightedAgent === index - 1 ? 'highlighted' : '']"
                stroke="#feb47b"
                stroke-width="2"
                stroke-dasharray="5,5"
              >
                <animate 
                  attributeName="stroke-dashoffset" 
                  values="0;10" 
                  dur="1s" 
                  repeatCount="indefinite"
                />
              </line>
            </g>
          </svg>
        </div>
        <div class="workflow-steps">
          <h3>工作流程步骤</h3>
          <div class="steps-list">
            <div 
              v-for="(step, index) in workflowSteps" 
              :key="index"
              class="step-item"
              :class="{ active: activeStep === index }"
              @click="setActiveStep(index)"
            >
              <div class="step-number">{{ index + 1 }}</div>
              <div class="step-content">
                <h4>{{ step.title }}</h4>
                <p>{{ step.description }}</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
    
    <!-- Agent详情弹窗 -->
    <div v-if="showAgentModal" class="modal-overlay" @click="closeAgentModal">
      <div class="modal-content" @click.stop>
        <button class="close-btn" @click="closeAgentModal">×</button>
        <div class="agent-detail">
          <div class="agent-header">
            <div class="agent-icon-large">{{ selectedAgent.icon }}</div>
            <h3>{{ selectedAgent.name }}</h3>
            <p class="agent-subtitle">{{ selectedAgent.feature }}</p>
          </div>
          <div class="agent-info">
            <h4>主要功能</h4>
            <p>{{ selectedAgent.description }}</p>
            <h4>关键技术</h4>
            <ul>
              <li v-for="tech in selectedAgent.technologies" :key="tech">{{ tech }}</li>
            </ul>
            <h4>知识库支持</h4>
            <div class="knowledge-base">
              <span class="kb-tag">{{ selectedAgent.knowledgeBase }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, reactive, onMounted, onUnmounted } from 'vue'

const agents = reactive([
  {
    name: '研究领域Agent',
    icon: '📚',
    feature: '学科领域匹配分析',
    description: '专注于学科领域和研究方向匹配，通过领域本体和知识图谱实现精准领域识别',
    technologies: ['SciBERT语义编码', '学科知识图谱', '本体映射推理', '多层级领域分类'],
    knowledgeBase: '研究领域知识库'
  },
  {
    name: '研究主题Agent',
    icon: '🎯',
    feature: '核心主题深度分析',
    description: '专注于研究主题和核心问题匹配，利用大模型深度理解研究主题的语义内涵',
    technologies: ['BERTopic主题建模', 'GPT-4语义理解', '主题相关性计算', '语义推理分析'],
    knowledgeBase: '研究主题知识库'
  },
  {
    name: '研究方法Agent',
    icon: '⚙️',
    feature: '技术方法偏好匹配',
    description: '专注于研究方法和技术手段匹配，识别作者的方法偏好和技术路线特征',
    technologies: ['方法NER识别', '技术分类体系', '方法偏好建模', '技术相似度计算'],
    knowledgeBase: '研究方法知识库'
  },
  {
    name: '合作者Agent',
    icon: '🤝',
    feature: '学术合作网络分析',
    description: '专注于学术合作网络和社交关系分析，构建作者的学术社交图谱',
    technologies: ['复杂网络分析', '社区发现算法', '图嵌入学习', '合作强度评分'],
    knowledgeBase: '合作网络知识库'
  },
  {
    name: '机构信息Agent',
    icon: '🏛️',
    feature: '机构归属关系验证',
    description: '专注于机构隶属关系和学术归属分析，追踪作者的机构变迁历史',
    technologies: ['机构NER识别', '隶属关系图谱', '时序关系跟踪', '地理位置匹配'],
    knowledgeBase: '机构档案知识库'
  },
  {
    name: '期刊信息Agent',
    icon: '📰',
    feature: '期刊发表偏好分析',
    description: '专注于期刊发表偏好和载体匹配分析，识别作者的学术圈层特征',
    technologies: ['期刊标准化处理', '发表偏好建模', '影响力分析', '期刊语义嵌入'],
    knowledgeBase: '期刊偏好知识库'
  }
])

const workflowSteps = reactive([
  {
    title: '论文输入',
    description: '系统接收待认领的论文信息，包括标题、摘要、作者姓名、机构等基础数据'
  },
  {
    title: '主控调度',
    description: '主控路由Agent分析任务类型，将任务分发给6个专业小裁判Agent'
  },
  {
    title: '多维特征分析',
    description: '6个小裁判Agent分别从领域、主题、方法、合作者、机构、期刊维度进行专精分析'
  },
  {
    title: '知识库检索',
    description: '各Agent基于ReAct框架调用知识库，利用LLM语义理解进行精准检索'
  },
  {
    title: '单维度裁决',
    description: '每个小裁判Agent在各自维度内输出TopN候选作者及匹配依据'
  },
  {
    title: '大裁判整合',
    description: '大裁判Agent通过加权融合和跨维度投票，生成最终认领结果和置信度评估'
  }
])

const highlightedAgent = ref(-1)
const activeStep = ref(0)
const showAgentModal = ref(false)
const selectedAgent = reactive({
  name: '',
  icon: '',
  feature: '',
  description: '',
  technologies: [] as string[],
  knowledgeBase: ''
})

const getAgentPosition = (index: number) => {
  const angle = (index * 60 - 90) * Math.PI / 180 // 从顶部开始，每60度一个
  const radius = 120
  return {
    x: 200 + radius * Math.cos(angle),
    y: 200 + radius * Math.sin(angle)
  }
}

const highlightAgent = (index: number) => {
  highlightedAgent.value = index
}

const unhighlightAgent = () => {
  highlightedAgent.value = -1
}

const setActiveStep = (index: number) => {
  activeStep.value = index
}

const showAgentDetail = (agent: any) => {
  Object.assign(selectedAgent, agent)
  showAgentModal.value = true
}

const closeAgentModal = () => {
  showAgentModal.value = false
}

// 自动播放步骤
let stepInterval: any = null

const startAutoPlay = () => {
  stepInterval = setInterval(() => {
    activeStep.value = (activeStep.value + 1) % workflowSteps.length
  }, 3000)
}

const stopAutoPlay = () => {
  if (stepInterval) {
    clearInterval(stepInterval)
    stepInterval = null
  }
}

// 组件挂载时开始自动播放
onMounted(() => {
  startAutoPlay()
})

// 组件卸载时停止自动播放
onUnmounted(() => {
  stopAutoPlay()
})
</script>

<style scoped>
.workflow-section {
  padding: 80px 0;
  background: rgba(0, 0, 0, 0.15);
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 40px;
}

.section-title {
  color: #ff7e5f;
  font-size: 2.5rem;
  margin-bottom: 20px;
  text-align: center;
  border-bottom: 3px solid #feb47b;
  padding-bottom: 15px;
  display: inline-block;
  width: 100%;
}

.section-description {
  text-align: center;
  font-size: 1.2rem;
  color: #e0e0e0;
  margin-bottom: 60px;
  line-height: 1.6;
}


.workflow-container {
  display: flex;
  flex-direction: row;
  gap: 60px;
  align-items: flex-start;
}

.workflow-container.vertical-layout {
  flex-direction: column;
  gap: 40px;
  align-items: center;
}

.workflow-diagram {
  position: relative;
  width: 400px;
  height: 400px;
  margin: 0 auto;
}

.connection-lines {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}

.connection-line {
  opacity: 0.6;
  transition: all 0.3s ease;
}

.connection-line.highlighted {
  opacity: 1;
  stroke-width: 3;
  stroke: #ff7e5f;
}

.center-node {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  z-index: 10;
}

.main-agent {
  background: linear-gradient(135deg, #ff7e5f, #feb47b);
  border-radius: 50%;
  width: 120px;
  height: 120px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: white;
  box-shadow: 0 8px 25px rgba(255, 126, 95, 0.4);
  animation: pulse 2s infinite;
}

.main-agent .agent-icon {
  font-size: 2rem;
  margin-bottom: 5px;
}

.main-agent .agent-name {
  font-size: 0.9rem;
  font-weight: bold;
  text-align: center;
  margin-bottom: 2px;
}

.main-agent .agent-desc {
  font-size: 0.7rem;
  text-align: center;
  opacity: 0.9;
}

.agent-circle {
  position: relative;
  width: 100%;
  height: 100%;
}

.agent-node {
  position: absolute;
  width: 90px;
  height: 90px;
  background: rgba(46, 46, 63, 0.9);
  border: 2px solid #feb47b;
  border-radius: 50%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.3s ease;
  backdrop-filter: blur(10px);
}

.agent-node:hover {
  transform: scale(1.1);
  background: rgba(255, 126, 95, 0.2);
  border-color: #ff7e5f;
  box-shadow: 0 5px 20px rgba(255, 126, 95, 0.3);
}

.agent-node .agent-icon {
  font-size: 1.5rem;
  margin-bottom: 4px;
}

.agent-node .agent-name {
  font-size: 0.65rem;
  font-weight: bold;
  color: #feb47b;
  text-align: center;
  line-height: 1.1;
  margin-bottom: 2px;
}

.agent-node .agent-feature {
  font-size: 0.55rem;
  color: #c0c0c0;
  text-align: center;
  line-height: 1;
}

/* 为每个Agent设置位置 */
.agent-1 { top: 10px; left: 50%; transform: translateX(-50%); }
.agent-2 { top: 25%; right: 10px; }
.agent-3 { bottom: 25%; right: 10px; }
.agent-4 { bottom: 10px; left: 50%; transform: translateX(-50%); }
.agent-5 { bottom: 25%; left: 10px; }
.agent-6 { top: 25%; left: 10px; }

.workflow-steps {
  background: rgba(46, 46, 63, 0.8);
  border-radius: 15px;
  padding: 30px;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.workflow-steps h3 {
  color: #ff7e5f;
  font-size: 1.8rem;
  margin-bottom: 25px;
  text-align: center;
}

.steps-list {
  display: grid;
  gap: 15px;
}

.step-item {
  display: flex;
  align-items: flex-start;
  gap: 15px;
  padding: 15px;
  border-radius: 10px;
  border: 2px solid transparent;
  cursor: pointer;
  transition: all 0.3s ease;
  background: rgba(255, 255, 255, 0.03);
}

.step-item:hover {
  background: rgba(255, 255, 255, 0.08);
  border-color: rgba(255, 126, 95, 0.3);
}

.step-item.active {
  background: rgba(255, 126, 95, 0.1);
  border-color: #ff7e5f;
  transform: translateX(10px);
}

.step-number {
  background: linear-gradient(135deg, #ff7e5f, #feb47b);
  color: white;
  width: 30px;
  height: 30px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  flex-shrink: 0;
}

.step-content h4 {
  color: #feb47b;
  margin-bottom: 8px;
  font-size: 1.1rem;
}

.step-content p {
  color: #c0c0c0;
  line-height: 1.5;
  font-size: 0.95rem;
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
  max-width: 700px;
  width: 90%;
  max-height: 80vh;
  overflow-y: auto;
  position: relative;
  border: 1px solid rgba(255, 255, 255, 0.2);
  animation: slideInUp 0.3s ease;
}

@keyframes slideInUp {
  from {
    opacity: 0;
    transform: translateY(50px);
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

.agent-header {
  text-align: center;
  margin-bottom: 30px;
  padding-bottom: 20px;
  border-bottom: 2px solid rgba(255, 126, 95, 0.3);
}

.agent-icon-large {
  font-size: 4rem;
  margin-bottom: 15px;
}

.agent-header h3 {
  color: #ff7e5f;
  font-size: 2rem;
  margin-bottom: 10px;
}

.agent-subtitle {
  color: #feb47b;
  font-size: 1.2rem;
  font-weight: 500;
}

.agent-info h4 {
  color: #ff7e5f;
  font-size: 1.3rem;
  margin: 20px 0 10px 0;
}

.agent-info p {
  color: #e0e0e0;
  line-height: 1.6;
  margin-bottom: 15px;
}

.agent-info ul {
  padding-left: 20px;
  margin-bottom: 15px;
}

.agent-info li {
  color: #c0c0c0;
  margin-bottom: 8px;
  line-height: 1.5;
}

.knowledge-base {
  margin-top: 10px;
}

.kb-tag {
  background: linear-gradient(90deg, #ff7e5f, #feb47b);
  color: white;
  padding: 8px 16px;
  border-radius: 20px;
  font-size: 0.9rem;
  font-weight: 500;
}

@media (max-width: 768px) {
  .workflow-container {
    grid-template-columns: 1fr;
    gap: 40px;
  }
  
  .workflow-diagram {
    width: 300px;
    height: 300px;
  }
  
  .main-agent {
    width: 80px;
    height: 80px;
  }
  
  .main-agent .agent-icon {
    font-size: 1.5rem;
  }
  
  .main-agent .agent-name {
    font-size: 0.7rem;
  }
  
  .agent-node {
    width: 60px;
    height: 60px;
  }
  
  .agent-node .agent-name {
    font-size: 0.55rem;
  }
  
  .agent-node .agent-feature {
    display: none;
  }
}
</style>