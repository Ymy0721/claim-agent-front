<template>
  <section class="demo-section">
    <div class="container">
      <h2 class="section-title">在线演示</h2>
      <p class="section-description">
        体验Multi-Agent学术成果认领系统的强大功能，实时查看智能分析过程
      </p>
      
      <div class="demo-interface">
        <div class="demo-input-panel">
          <h3>📝 输入论文信息</h3>
          <div class="input-group">
            <label>论文标题</label>
            <input 
              v-model="demoData.title" 
              type="text" 
              placeholder="请输入论文标题..."
              class="demo-input"
            >
          </div>
          
          <div class="input-group">
            <label>作者姓名</label>
            <input 
              v-model="demoData.authors" 
              type="text" 
              placeholder="请输入作者姓名（逗号分隔）..."
              class="demo-input"
            >
          </div>
          
          <div class="input-group">
            <label>机构信息</label>
            <input 
              v-model="demoData.affiliation" 
              type="text" 
              placeholder="请输入机构信息..."
              class="demo-input"
            >
          </div>
          
          <div class="input-group">
            <label>论文摘要</label>
            <textarea 
              v-model="demoData.abstract" 
              placeholder="请输入论文摘要..."
              class="demo-textarea"
              rows="4"
            ></textarea>
          </div>
          
          <div class="input-group">
            <label>关键词</label>
            <input 
              v-model="demoData.keywords" 
              type="text" 
              placeholder="请输入关键词（逗号分隔）..."
              class="demo-input"
            >
          </div>
          
          <div class="input-group">
            <label>发表场所</label>
            <input 
              v-model="demoData.venue" 
              type="text" 
              placeholder="请输入发表场所..."
              class="demo-input"
            >
          </div>
          
          <div class="input-group">
            <label>发表年份</label>
            <input 
              v-model="demoData.year" 
              type="number" 
              placeholder="请输入发表年份..."
              class="demo-input"
            >
          </div>
          
          <div class="demo-actions">
            <button 
              class="demo-btn primary"
              @click="startDemo"
              :disabled="isProcessing"
            >
              <span v-if="!isProcessing">🚀 开始分析</span>
              <span v-else>⏳ 分析中...</span>
            </button>
            <button 
              class="demo-btn secondary"
              @click="loadSampleData"
            >
              📋 加载样例
            </button>
            <button 
              class="demo-btn secondary"
              @click="clearData"
            >
              🗑️ 清空数据
            </button>
          </div>
        </div>
        
        <div class="demo-progress-panel">
          <h3>🔄 处理进度</h3>
          <div class="progress-container">
            <div class="overall-progress">
              <div class="progress-label">整体进度</div>
              <div class="progress-bar">
                <div 
                  class="progress-fill"
                  :style="{ width: overallProgress + '%' }"
                ></div>
              </div>
              <div class="progress-percent">{{ overallProgress }}%</div>
            </div>
            
            <div class="agent-progress-list">
              <div 
                v-for="(agent, index) in agentProgress" 
                :key="index"
                class="agent-progress-item"
                :class="{ active: agent.status === 'processing', completed: agent.status === 'completed' }"
              >
                <div class="agent-icon">{{ agent.icon }}</div>
                <div class="agent-info">
                  <div class="agent-name">{{ agent.name }}</div>
                  <div class="agent-status">{{ agent.statusText }}</div>
                </div>
                <div class="agent-score" v-if="agent.score">{{ agent.score }}</div>
                <div class="agent-indicator">
                  <div v-if="agent.status === 'waiting'" class="status-waiting">⏳</div>
                  <div v-else-if="agent.status === 'processing'" class="status-processing">⚡</div>
                  <div v-else-if="agent.status === 'completed'" class="status-completed">✅</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
      
      <div class="demo-results" v-if="showResults">
        <h3>📊 成果认领报告</h3>
        <div class="results-container">
          <div class="result-summary">
            <div class="summary-card" v-for="(candidate, index) in sampleResults.top5Candidates" :key="index">
              <div class="summary-icon">👤</div>
              <div class="summary-info">
                <div class="summary-label">作者ID: {{ candidate.authorId }}</div>
                <div class="summary-value">姓名: {{ candidate.name }}</div>
              </div>
            </div>
          </div>

          <div class="detailed-results">
            <h4>详细认领报告</h4>
            <div class="result-agents">
              <div v-for="(candidate, index) in sampleResults.top5Candidates" :key="index" class="result-agent">
                <div class="result-header">
                  <div class="result-icon">🔍</div>
                  <div class="result-name">作者: {{ candidate.name }}</div>
                </div>
                <div class="result-details">
                  <div class="result-analysis">名字匹配: {{ candidate.featureMatch.nameMatch }}</div>
                  <div class="result-analysis">合作者匹配: {{ candidate.featureMatch.collaboratorMatch }}</div>
                  <div class="result-analysis">研究方法匹配: {{ candidate.featureMatch.methodMatch }}</div>
                  <div class="result-analysis">核心特征唯一性: {{ candidate.featureMatch.uniqueness }}</div>
                  <div class="result-evidence">
                    <strong>选择理由：</strong>{{ candidate.reason }}
                  </div>
                </div>
              </div>
            </div>
          </div>
          
          <div class="recommendation">
            <h4>🎯 认领建议</h4>
            <div class="recommendation-content">
              <div class="recommendation-result">
                <div class="recommendation-icon">✅</div>
                <div class="recommendation-text">
                  <div class="recommendation-title">最终判定: {{ sampleResults.conclusion.finalJudgment }}</div>
                  <div class="recommendation-reason">核心标准: {{ sampleResults.conclusion.coreCriteria }}</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, reactive } from 'vue'

const isProcessing = ref(false)
const showResults = ref(false)
const overallProgress = ref(0)

const demoData = reactive({
  title: '',
  authors: '',
  affiliation: '',
  abstract: '',
  keywords: '',
  venue: '',
  year: null
})

const agentProgress = reactive([
  {
    name: '研究领域Agent',
    icon: '📚',
    status: 'waiting',
    statusText: '等待中...',
    score: ''
  },
  {
    name: '研究主题Agent',
    icon: '🎯',
    status: 'waiting',
    statusText: '等待中...',
    score: ''
  },
  {
    name: '研究方法Agent',
    icon: '⚙️',
    status: 'waiting',
    statusText: '等待中...',
    score: ''
  },
  {
    name: '合作者Agent',
    icon: '🤝',
    status: 'waiting',
    statusText: '等待中...',
    score: ''
  },
  {
    name: '机构信息Agent',
    icon: '🏛️',
    status: 'waiting',
    statusText: '等待中...',
    score: ''
  },
  {
    name: '期刊信息Agent',
    icon: '📰',
    status: 'waiting',
    statusText: '等待中...',
    score: ''
  },
  {
    name: '大裁判Agent',
    icon: '⚖️',
    status: 'waiting',
    statusText: '等待中...',
    score: ''
  }
])

const results = reactive({
  overallScore: '',
  confidence: '',
  processingTime: '',
  agentResults: [] as any[],
  recommendation: {
    type: '',
    icon: '',
    title: '',
    reason: '',
    confidenceScore: 0
  }
})

const sampleData = {
  title: "Network Lifetime of Application-Specific Randomly Deployed Wireless Sensor Networks in Arbitrary Sensor Density",
  authors: "Jing He, Yanchun Zhang, Yanchun Zhang, Guangyan Huang, Yong Shi",
  affiliation: "",
  abstract: "",
  keywords: [
    "mathematics",
    "wireless sensor networks",
    "wireless sensor networks",
    "computer networks",
    "routing protocols",
    "routing protocol",
    "computational modelin",
    "computer science",
    "wireless communication",
    "energy dissipation",
  ],
  venue: "ACIS-ICIS",
  year: 2007
};

const sampleResults = {
  reportSummary: "成果认领报告",
  top5Candidates: [
    {
      authorId: "8QRAj3mQ",
      name: "Yong Shi",
      featureMatch: {
        nameMatch: "完全匹配（论文中作者姓名“Yong Shi”与知识库记录一致）。",
        collaboratorMatch: "论文中“Yong Shi”与“Jing He,Yanchun Zhang,Guangyan Huang”存在合作关系，合作频率为7次（无法判断是否为研究领域相关，因合作次数可能包含非学科关联项目）。",
        methodMatch: "知识库中未记录其研究方法。",
        uniqueness: "无匹配项。"
      },
      reason: "虽研究兴趣和研究方法无法匹配，但“名字匹配优先”原则下，Yong Shi 是唯一与论文作者同名的个体。若推断其可能为合作者（如合作频率高），则优先性较高，但需进一步确认。"
    },
    {
      authorId: "phfjrsxB",
      name: "Yong Shi",
      featureMatch: {
        nameMatch: "完全匹配（论文中作者姓名“Yong Shi”与知识库记录一致，但ID重复，需确认是否为同一人）。",
        collaboratorMatch: "同上（合作频率为9次，可能为多领域合作）。",
        methodMatch: "无匹配项。",
        uniqueness: "无匹配项。"
      },
      reason: "同上述1，但基于“一个作者ID对应一个归属者”规则，若确认为同一人（ID重复可能为数据偏差），则需要排除重复。"
    },
    {
      authorId: "KQdoZHqE",
      name: "Ping Sun",
      featureMatch: {
        nameMatch: "部分匹配（“Ping Sun”与“Yong Shi”均未直接匹配）。",
        collaboratorMatch: "无关联。",
        methodMatch: "“Numerical Simulation and Computational Modeling”与论文关键词“computational modeling”高度匹配（相关度90%），且“Experimental Geomechanics”与“energy dissipation”存在弱相关（相关度30%）。",
        uniqueness: "无匹配项。"
      },
      reason: "研究方法与论文高度关联（尤其“computational modeling”），但名字匹配度低，故综合判断可能性次于姓名完全匹配者。"
    },
    {
      authorId: "45L3uGVz",
      name: "Yong Cao",
      featureMatch: {
        nameMatch: "无匹配。",
        collaboratorMatch: "无关联。",
        methodMatch: "“Energy Efficiency Evaluation and Performance Assessment”与“energy dissipation”存在语义关联（相关度70%），且“Mathematical Modeling and Simulation”与“computational modeling”相关（相关度60%）。",
        uniqueness: "无匹配项。"
      },
      reason: "研究方法部分契合论文，但未同时满足“computational modeling”和“energy dissipation”双重关键点（仅部分匹配）。"
    },
    {
      authorId: "iz7dOm5R",
      name: "Qin Zhang",
      featureMatch: {
        nameMatch: "部分匹配（“Zhang”与“Zheng Zhang”可能为同一人，但存在拼写差异）。",
        collaboratorMatch: "无关联。",
        methodMatch: "“Numerical Simulation”与“computational modeling”高度匹配（相关度65%），但未涉及“energy dissipation”相关研究（相关度20%）。",
        uniqueness: "无匹配项。"
      },
      reason: "研究方法中的“numerical simulation”与论文的关键技术（computational modeling）相关，但名字匹配度较低，且缺少“energy dissipation”这一核心方法。"
    }
  ],
  conclusion: {
    coreCriteria: "论文作者信息未在知识库中匹配到任何有效记录（机构字段为空，且无法根据姓名或学科关联找到对应作者）。",
    priorityPrinciple: "在“名字匹配优先”规则下，Yong Shi 是唯一与论文作者同名的个体，尽管理论上仍需确认其ID是否重复（用户原始信息中只包含一个Yong Shi，但合作者特征匹配结果中出现两个ID，可能为数据偏差）。",
    methodMatch: "知识库中未存在同时契合“computational modeling”和“energy dissipation”双重关键字的作者，故仅从方法关联性筛选Ping Sun、Yong Cao、Qin Zhang等。",
    topicRelevance: "论文主题涉及“网络寿命、无线传感器网络随机部署、能量耗散”等关键技术，但知识库中仅存在泛领域研究，无精准匹配。",
    finalJudgment: "前5位归属者中，Yong Shi（合作频率高）仍为唯一可能的候选者，但其研究领域与论文不一致；其他作者因研究方法或名字匹配度较低，优先级显著降低。"
  }
}

const loadSampleData = () => {
  Object.assign(demoData, sampleData)
}

const clearData = () => {
  Object.assign(demoData, {
    title: '',
    authors: '',
    affiliation: '',
    abstract: '',
    keywords: '',
    venue: '',
    year: null
  })
  resetProgress()
}

const resetProgress = () => {
  overallProgress.value = 0
  showResults.value = false
  agentProgress.forEach(agent => {
    agent.status = 'waiting'
    agent.statusText = '等待中...'
    agent.score = ''
  })
}

const startDemo = async () => {
  if (!demoData.title.trim()) {
    alert('请输入论文标题')
    return
  }
  
  isProcessing.value = true
  showResults.value = false
  resetProgress()
  
  // 模拟处理过程
  for (let i = 0; i < agentProgress.length; i++) {
    const agent = agentProgress[i]
    
    // 开始处理当前Agent
    agent.status = 'processing'
    agent.statusText = '分析中...'
    
    // 模拟处理时间
    await sleep(800 + Math.random() * 800)
    
    // 完成当前Agent
    agent.status = 'completed'
    agent.statusText = '已完成'
    agent.score = (85 + Math.random() * 15).toFixed(1) + '%'
    
    // 更新整体进度
    overallProgress.value = Math.round(((i + 1) / agentProgress.length) * 100)
    
    // 短暂停顿
    await sleep(200)
  }
  
  // 显示结果
  await sleep(500)
  Object.assign(results, sampleResults)
  showResults.value = true
  isProcessing.value = false
}

const sleep = (ms: number) => {
  return new Promise(resolve => setTimeout(resolve, ms))
}
</script>

<style scoped>
.demo-section {
  padding: 80px 0;
  background: rgba(0, 0, 0, 0.25);
}

.container {
  max-width: 1400px;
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

.demo-interface {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 40px;
  margin-bottom: 60px;
}

.demo-input-panel,
.demo-progress-panel {
  background: rgba(46, 46, 63, 0.8);
  border-radius: 20px;
  padding: 30px;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.demo-input-panel h3,
.demo-progress-panel h3 {
  color: #ff7e5f;
  font-size: 1.5rem;
  margin-bottom: 25px;
  text-align: center;
}

.input-group {
  margin-bottom: 20px;
}

.input-group label {
  display: block;
  color: #feb47b;
  font-size: 1rem;
  font-weight: 500;
  margin-bottom: 8px;
}

.demo-input,
.demo-textarea {
  width: 100%;
  background: rgba(255, 255, 255, 0.05);
  border: 2px solid rgba(255, 255, 255, 0.1);
  border-radius: 10px;
  padding: 12px 15px;
  color: #e0e0e0;
  font-size: 0.95rem;
  transition: all 0.3s ease;
  resize: vertical;
}

.demo-input:focus,
.demo-textarea:focus {
  outline: none;
  border-color: #ff7e5f;
  background: rgba(255, 255, 255, 0.08);
  box-shadow: 0 0 15px rgba(255, 126, 95, 0.2);
}

.demo-input::placeholder,
.demo-textarea::placeholder {
  color: #888;
}

.demo-actions {
  display: flex;
  gap: 15px;
  justify-content: center;
  margin-top: 30px;
}

.demo-btn {
  padding: 12px 24px;
  border: none;
  border-radius: 25px;
  font-size: 0.95rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 8px;
}

.demo-btn.primary {
  background: linear-gradient(135deg, #ff7e5f, #feb47b);
  color: white;
  box-shadow: 0 4px 15px rgba(255, 126, 95, 0.3);
}

.demo-btn.primary:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(255, 126, 95, 0.4);
}

.demo-btn.primary:disabled {
  opacity: 0.7;
  cursor: not-allowed;
  transform: none;
}

.demo-btn.secondary {
  background: rgba(255, 255, 255, 0.1);
  color: #feb47b;
  border: 2px solid rgba(255, 126, 95, 0.3);
}

.demo-btn.secondary:hover {
  background: rgba(255, 126, 95, 0.2);
  border-color: #ff7e5f;
}

.progress-container {
  display: flex;
  flex-direction: column;
  gap: 25px;
}

.overall-progress {
  display: flex;
  align-items: center;
  gap: 15px;
  padding: 20px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 12px;
}

.progress-label {
  color: #feb47b;
  font-weight: 500;
  min-width: 80px;
}

.progress-bar {
  flex: 1;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 10px;
  height: 12px;
  overflow: hidden;
}

.progress-fill {
  background: linear-gradient(90deg, #ff7e5f, #feb47b);
  height: 100%;
  border-radius: 10px;
  transition: width 0.5s ease;
}

.progress-percent {
  color: #ff7e5f;
  font-weight: bold;
  min-width: 50px;
  text-align: right;
}

.agent-progress-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.agent-progress-item {
  display: flex;
  align-items: center;
  gap: 15px;
  padding: 15px;
  background: rgba(255, 255, 255, 0.03);
  border-radius: 10px;
  border-left: 4px solid transparent;
  transition: all 0.3s ease;
}

.agent-progress-item.active {
  border-left-color: #ff7e5f;
  background: rgba(255, 126, 95, 0.1);
  transform: translateX(5px);
}

.agent-progress-item.completed {
  border-left-color: #4CAF50;
  background: rgba(76, 175, 80, 0.1);
}

.agent-icon {
  font-size: 1.5rem;
  min-width: 30px;
  text-align: center;
}

.agent-info {
  flex: 1;
}

.agent-name {
  color: #feb47b;
  font-weight: 500;
  margin-bottom: 4px;
}

.agent-status {
  color: #c0c0c0;
  font-size: 0.85rem;
}

.agent-score {
  color: #ff7e5f;
  font-weight: bold;
  font-size: 0.9rem;
  min-width: 60px;
  text-align: right;
}

.agent-indicator {
  min-width: 30px;
  text-align: center;
}

.status-waiting {
  opacity: 0.6;
}

.status-processing {
  animation: pulse 1s infinite;
}

.status-completed {
  color: #4CAF50;
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.5; }
}

.demo-results {
  background: rgba(46, 46, 63, 0.8);
  border-radius: 20px;
  padding: 30px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  animation: slideInUp 0.5s ease;
}

.demo-results h3 {
  color: #ff7e5f;
  font-size: 1.8rem;
  margin-bottom: 30px;
  text-align: center;
}

.results-container {
  display: grid;
  gap: 30px;
}

.result-summary {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.summary-card {
  background: rgba(255, 255, 255, 0.05);
  border-radius: 15px;
  padding: 25px;
  display: flex;
  align-items: center;
  gap: 20px;
  border: 2px solid transparent;
  transition: all 0.3s ease;
}

.summary-card:hover {
  border-color: #ff7e5f;
  transform: translateY(-3px);
  background: rgba(255, 255, 255, 0.08);
}

.summary-icon {
  font-size: 2.5rem;
}

.summary-label {
  color: #c0c0c0;
  font-size: 0.9rem;
  margin-bottom: 5px;
}

.summary-value {
  color: #ff7e5f;
  font-size: 1.8rem;
  font-weight: bold;
}

.detailed-results h4 {
  color: #feb47b;
  font-size: 1.4rem;
  margin-bottom: 20px;
}

.result-agents {
  display: grid;
  gap: 20px;
}

.result-agent {
  background: rgba(255, 255, 255, 0.03);
  border-radius: 12px;
  padding: 20px;
  border-left: 4px solid #ff7e5f;
}

.result-header {
  display: flex;
  align-items: center;
  gap: 15px;
  margin-bottom: 15px;
}

.result-icon {
  font-size: 1.5rem;
}

.result-name {
  color: #feb47b;
  font-weight: 500;
  flex: 1;
}

.result-score {
  color: #ff7e5f;
  font-weight: bold;
  font-size: 1.1rem;
}

.result-details {
  display: grid;
  gap: 10px;
}

.result-analysis {
  color: #e0e0e0;
  line-height: 1.5;
}

.result-evidence {
  color: #c0c0c0;
  font-size: 0.9rem;
  line-height: 1.4;
}

.result-evidence strong {
  color: #feb47b;
}

.recommendation h4 {
  color: #feb47b;
  font-size: 1.4rem;
  margin-bottom: 20px;
}

.recommendation-content {
  display: grid;
  gap: 20px;
}

.recommendation-result {
  display: flex;
  align-items: flex-start;
  gap: 20px;
  padding: 25px;
  border-radius: 15px;
  border: 2px solid transparent;
}

.recommendation-result.positive {
  background: rgba(76, 175, 80, 0.1);
  border-color: rgba(76, 175, 80, 0.3);
}

.recommendation-icon {
  font-size: 2.5rem;
}

.recommendation-title {
  color: #4CAF50;
  font-size: 1.3rem;
  font-weight: bold;
  margin-bottom: 8px;
}

.recommendation-reason {
  color: #e0e0e0;
  line-height: 1.5;
}

.confidence-bar {
  display: flex;
  align-items: center;
  gap: 15px;
  padding: 20px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 12px;
}

.confidence-label {
  color: #feb47b;
  font-weight: 500;
  min-width: 100px;
}

.confidence-meter {
  flex: 1;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 10px;
  height: 12px;
  overflow: hidden;
}

.confidence-fill {
  background: linear-gradient(90deg, #4CAF50, #8BC34A);
  height: 100%;
  border-radius: 10px;
  transition: width 1s ease;
}

.confidence-value {
  color: #4CAF50;
  font-weight: bold;
  min-width: 50px;
  text-align: right;
}

@media (max-width: 768px) {
  .demo-interface {
    grid-template-columns: 1fr;
    gap: 30px;
  }
  
  .result-summary {
    grid-template-columns: 1fr;
  }
  
  .demo-actions {
    flex-direction: column;
  }
  
  .overall-progress {
    flex-direction: column;
    gap: 10px;
    text-align: center;
  }
  
  .confidence-bar {
    flex-direction: column;
    gap: 10px;
    text-align: center;
  }
  
  .summary-card {
    flex-direction: column;
    text-align: center;
  }
  
  .recommendation-result {
    flex-direction: column;
    text-align: center;
  }
}

@keyframes slideInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>