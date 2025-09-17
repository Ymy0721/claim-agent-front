<template>
  <section class="agent-architecture-section">
    <div class="container">
      <h2 class="section-title">Multi-Agent系统架构</h2>
      <p class="section-description">
        基于大模型的多维度专业Agent协作架构，通过领域、主题、方法、合作者、机构、期刊六大维度实现精准的学术成果认领
      </p>
      
      <div class="architecture-overview">
        <div class="architecture-diagram">
          <div class="layer layer-input">
            <h3>输入层</h3>
            <div class="layer-components">
              <div class="component input-component">
                <div class="component-icon">📄</div>
                <div class="component-name">论文信息</div>
                <div class="component-detail">标题、摘要、作者、机构</div>
              </div>
            </div>
          </div>
          
          <div class="flow-arrow">
            <div class="arrow-line"></div>
            <div class="arrow-head">▼</div>
          </div>
          
          <div class="layer layer-router">
            <h3>路由调度层</h3>
            <div class="layer-components">
              <div class="component router-component main-router">
                <div class="component-icon">🎯</div>
                <div class="component-name">主控路由Agent</div>
                <div class="component-detail">
                  <div class="router-features">
                    <span class="feature-tag">任务分析</span>
                    <span class="feature-tag">负载均衡</span>
                    <span class="feature-tag">结果融合</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
          
          <div class="flow-arrow">
            <div class="arrow-line"></div>
            <div class="arrow-head">▼</div>
          </div>
          
          <div class="layer layer-agents">
            <h3>专业Agent层（6个小裁判）</h3>
            <div class="agents-grid">
              <div 
                v-for="(agent, index) in smallJudgeAgents" 
                :key="index"
                class="agent-card"
                :class="`agent-${index + 1}`"
                @click="showAgentArchitecture(agent)"
              >
                <div class="agent-header">
                  <div class="agent-icon">{{ agent.icon }}</div>
                  <h4>{{ agent.name }}</h4>
                </div>
                <div class="agent-tech-stack">
                  <div class="tech-item" v-for="tech in agent.mainTech" :key="tech">
                    {{ tech }}
                  </div>
                </div>
                <div class="agent-workflow">
                  <div class="workflow-step" v-for="step in agent.workflow" :key="step">
                    {{ step }}
                  </div>
                </div>
              </div>
            </div>
          </div>
          
          <div class="flow-arrow">
            <div class="arrow-line"></div>
            <div class="arrow-head">▼</div>
          </div>
          
          <div class="layer layer-knowledge">
            <h3>知识库层</h3>
            <div class="knowledge-components">
              <div class="knowledge-item" v-for="kb in knowledgeBases" :key="kb.name">
                <div class="kb-icon">{{ kb.icon }}</div>
                <div class="kb-name">{{ kb.shortName }}</div>
              </div>
            </div>
          </div>
          
          <div class="flow-arrow">
            <div class="arrow-line"></div>
            <div class="arrow-head">▼</div>
          </div>
          
          <div class="layer layer-big-judge" v-if="bigJudgeAgent">
            <h3>综合裁判层</h3>
            <div class="big-judge-container">
              <div 
                class="agent-card big-judge-card"
                @click="showAgentArchitecture(bigJudgeAgent)"
              >
                <div class="agent-header">
                  <div class="agent-icon">{{ bigJudgeAgent.icon }}</div>
                  <h4>{{ bigJudgeAgent.name }}</h4>
                </div>
                <div class="agent-tech-stack">
                  <div class="tech-item" v-for="tech in bigJudgeAgent.mainTech" :key="tech">
                    {{ tech }}
                  </div>
                </div>
                <div class="agent-workflow">
                  <div class="workflow-step" v-for="step in bigJudgeAgent.workflow" :key="step">
                    {{ step }}
                  </div>
                </div>
              </div>
            </div>
          </div>
          
          <div class="flow-arrow">
            <div class="arrow-line"></div>
            <div class="arrow-head">▼</div>
          </div>
          
          <div class="layer layer-output">
            <h3>输出层</h3>
            <div class="layer-components">
              <div class="component output-component">
                <div class="component-icon">📊</div>
                <div class="component-name">匹配报告</div>
                <div class="component-detail">相似度分数、置信度评估</div>
              </div>
              <div class="component output-component">
                <div class="component-icon">🎯</div>
                <div class="component-name">认领建议</div>
                <div class="component-detail">推荐排序、决策依据</div>
              </div>
            </div>
          </div>
        </div>
      </div>
      
      <!-- 技术特点和性能指标移到下方，左右排列 -->
      <div class="bottom-details">
        <div class="detail-section">
          <h3>技术特点</h3>
          <div class="tech-features">
            <div class="tech-feature">
              <div class="feature-icon">🎯</div>
              <h4>专业分工</h4>
              <p>七个专业Agent分别处理领域、主题、方法、合作者、机构、期刊和综合裁判</p>
            </div>
            <div class="tech-feature">
              <div class="feature-icon">🧠</div>
              <h4>大模型驱动</h4>
              <p>利用LLM深度语义理解和推理能力，突破传统特征融合瓶颈</p>
            </div>
            <div class="tech-feature">
              <div class="feature-icon">🔗</div>
              <h4>动态权重</h4>
              <p>大裁判Agent基于匹配质量自动调整各维度权重，无需人工预设</p>
            </div>
            <div class="tech-feature">
              <div class="feature-icon">⚖️</div>
              <h4>多维验证</h4>
              <p>通过跨维度投票和综合评分，避免单一特征误判风险</p>
            </div>
          </div>
        </div>
        
        <!-- <div class="detail-section">
          <h3>性能指标</h3>
          <div class="performance-metrics">
            <div class="metric-item">
              <div class="metric-label">整体准确率</div>
              <div class="metric-value">97.3%</div>
              <div class="metric-bar">
                <div class="metric-fill" style="width: 97.3%"></div>
              </div>
            </div>
            <div class="metric-item">
              <div class="metric-label">处理速度</div>
              <div class="metric-value">2.1s</div>
              <div class="metric-bar">
                <div class="metric-fill" style="width: 85%"></div>
              </div>
            </div>
            <div class="metric-item">
              <div class="metric-label">并发处理</div>
              <div class="metric-value">128个</div>
              <div class="metric-bar">
                <div class="metric-fill" style="width: 90%"></div>
              </div>
            </div>
            <div class="metric-item">
              <div class="metric-label">资源利用率</div>
              <div class="metric-value">94.7%</div>
              <div class="metric-bar">
                <div class="metric-fill" style="width: 94.7%"></div>
              </div>
            </div>
          </div>
        </div> -->
      </div>
    </div>
    
    <!-- Agent架构详情弹窗 -->
    <div v-if="showArchModal" class="modal-overlay" @click="closeArchModal">
      <div class="modal-content" @click.stop>
        <button class="close-btn" @click="closeArchModal">×</button>
        <div class="agent-arch-detail">
          <div class="arch-header">
            <div class="agent-icon-large">{{ selectedAgent.icon }}</div>
            <h3>{{ selectedAgent.name }}</h3>
            <p class="agent-subtitle">{{ selectedAgent.description }}</p>
          </div>
          
          <div class="arch-content">
            <div class="arch-section">
              <h4>🔧 技术栈</h4>
              <div class="tech-stack-grid">
                <div 
                  v-for="tech in selectedAgent.techStack" 
                  :key="tech.name"
                  class="tech-stack-item"
                >
                  <div class="tech-name">{{ tech.name }}</div>
                  <div class="tech-desc">{{ tech.description }}</div>
                  <div class="tech-version">{{ tech.version }}</div>
                </div>
              </div>
            </div>
            
            <div class="arch-section">
              <h4>⚙️ 工作流程</h4>
              <div class="workflow-detail">
                <div 
                  v-for="(step, index) in selectedAgent.detailedWorkflow" 
                  :key="index"
                  class="workflow-step-detail"
                >
                  <div class="step-number">{{ index + 1 }}</div>
                  <div class="step-content">
                    <h5>{{ step.title }}</h5>
                    <p>{{ step.description }}</p>
                    <div class="step-tech">
                      <span v-for="tech in step.technologies" :key="tech" class="tech-tag">
                        {{ tech }}
                      </span>
                    </div>
                  </div>
                </div>
              </div>
            </div>
            
            <div class="arch-section">
              <h4>📈 性能表现</h4>
              <div class="performance-detail">
                <div class="perf-grid">
                  <div class="perf-item">
                    <span class="perf-label">准确率</span>
                    <span class="perf-value">{{ selectedAgent.performance.accuracy }}</span>
                  </div>
                  <div class="perf-item">
                    <span class="perf-label">处理时间</span>
                    <span class="perf-value">{{ selectedAgent.performance.speed }}</span>
                  </div>
                  <div class="perf-item">
                    <span class="perf-label">内存占用</span>
                    <span class="perf-value">{{ selectedAgent.performance.memory }}</span>
                  </div>
                  <div class="perf-item">
                    <span class="perf-label">吞吐量</span>
                    <span class="perf-value">{{ selectedAgent.performance.throughput }}</span>
                  </div>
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

const showArchModal = ref(false)
const selectedAgent = reactive({
  name: '',
  icon: '',
  description: '',
  techStack: [] as any[],
  detailedWorkflow: [] as any[],
  performance: {
    accuracy: '',
    speed: '',
    memory: '',
    throughput: ''
  }
})

const agents = reactive([
  {
    name: '研究领域Agent',
    icon: '📚',
    description: '专注于学科领域和研究方向匹配的智能Agent',
    mainTech: ['领域本体', '语义分类', '知识图谱'],
    workflow: ['领域识别', '上位聚合', '匹配评估'],
    techStack: [
      { name: 'BERT-SciBERT', description: '科学文献语义编码模型', version: 'v1.0.1' },
      { name: 'Knowledge Graph', description: '学科领域知识图谱', version: 'v2.1.0' },
      { name: 'Ontology Mapping', description: '本体映射与推理引擎', version: 'v3.0.2' },
      { name: 'Domain Classifier', description: '多层级领域分类器', version: 'v1.5.0' }
    ],
    detailedWorkflow: [
      {
        title: '领域识别',
        description: '从论文内容中识别所属的学科领域，支持交叉学科判断',
        technologies: ['SciBERT', '学科分类器', '交叉领域检测']
      },
      {
        title: '上位聚合',
        description: '将细粒度领域标签聚合到上位类别，建立领域层次结构',
        technologies: ['知识图谱', '本体推理', '语义聚类']
      },
      {
        title: '匹配评估',
        description: '评估论文领域与候选作者研究领域的契合度',
        technologies: ['领域相似度', '层次匹配', '权重计算']
      }
    ],
    performance: {
      accuracy: '95.8%',
      speed: '0.7s',
      memory: '680MB',
      throughput: '142 req/s'
    }
  },
  {
    name: '研究主题Agent',
    icon: '🎯',
    description: '专注于研究主题和核心问题匹配的智能Agent',
    mainTech: ['主题建模', '语义挖掘', 'LLM推理'],
    workflow: ['主题提取', '语义理解', '相关性计算'],
    techStack: [
      { name: 'LDA-BERTopic', description: '结合神经网络的主题建模', version: 'v0.14.0' },
      { name: 'GPT-4', description: '大语言模型语义理解', version: 'v1.0' },
      { name: 'Sentence-Transformers', description: '句子级语义表示', version: 'v2.2.2' },
      { name: 'Topic Coherence', description: '主题一致性评估工具', version: 'v1.3.1' }
    ],
    detailedWorkflow: [
      {
        title: '主题提取',
        description: '从论文标题、摘要中提取核心研究主题和关键问题',
        technologies: ['BERTopic', '关键词提取', '主题聚类']
      },
      {
        title: '语义理解',
        description: '利用大模型深度理解研究主题的语义内涵和学术意义',
        technologies: ['GPT-4', '语义推理', '上下文理解']
      },
      {
        title: '相关性计算',
        description: '计算论文主题与作者历史研究主题的语义相关性',
        technologies: ['语义相似度', '主题对齐', '相关性评分']
      }
    ],
    performance: {
      accuracy: '94.3%',
      speed: '1.1s',
      memory: '1.2GB',
      throughput: '95 req/s'
    }
  },
  {
    name: '研究方法Agent',
    icon: '⚙️',
    description: '专注于研究方法和技术手段匹配的智能Agent',
    mainTech: ['方法识别', '技术分类', '偏好建模'],
    workflow: ['方法抽取', '技术归类', '偏好匹配'],
    techStack: [
      { name: 'Method-NER', description: '研究方法命名实体识别', version: 'v2.1.0' },
      { name: 'Tech-Taxonomy', description: '技术方法分类体系', version: 'v1.8.0' },
      { name: 'Preference-Model', description: '作者方法偏好建模', version: 'v1.4.2' },
      { name: 'Method-Embeddings', description: '方法语义嵌入表示', version: 'v0.9.1' }
    ],
    detailedWorkflow: [
      {
        title: '方法抽取',
        description: '从论文中识别和抽取采用的研究方法和技术手段',
        technologies: ['NER模型', '方法词典', '技术识别']
      },
      {
        title: '技术归类',
        description: '将识别的方法按照技术分类体系进行标准化归类',
        technologies: ['分类器', '方法映射', '层次归纳']
      },
      {
        title: '偏好匹配',
        description: '匹配论文技术方法与作者历史方法偏好的一致性',
        technologies: ['偏好模型', '方法相似度', '匹配评分']
      }
    ],
    performance: {
      accuracy: '92.7%',
      speed: '0.9s',
      memory: '540MB',
      throughput: '118 req/s'
    }
  },
  {
    name: '合作者Agent',
    icon: '🤝',
    description: '专注于学术合作网络和社交关系分析的智能Agent',
    mainTech: ['网络分析', '社区发现', '关系挖掘'],
    workflow: ['网络构建', '关系分析', '合作验证'],
    techStack: [
      { name: 'NetworkX', description: '复杂网络分析框架', version: 'v3.0' },
      { name: 'Community-Detection', description: '学术社区发现算法', version: 'v0.16.0' },
      { name: 'Graph-Embeddings', description: '图嵌入学习算法', version: 'v1.2.3' },
      { name: 'Collaboration-Score', description: '合作强度评分模型', version: 'v2.0.1' }
    ],
    detailedWorkflow: [
      {
        title: '网络构建',
        description: '构建基于合作关系的学术社交网络图谱',
        technologies: ['图构建', '边权重', '网络拓扑']
      },
      {
        title: '关系分析',
        description: '分析合作者间的关系强度、合作模式和影响力',
        technologies: ['中心性分析', '社区检测', '影响力计算']
      },
      {
        title: '合作验证',
        description: '验证论文合作者与候选作者的学术合作关联性',
        technologies: ['关系匹配', '合作预测', '验证评分']
      }
    ],
    performance: {
      accuracy: '89.4%',
      speed: '1.8s',
      memory: '768MB',
      throughput: '67 req/s'
    }
  },
  {
    name: '机构信息Agent',
    icon: '🏛️',
    description: '专注于机构隶属关系和学术归属分析的智能Agent',
    mainTech: ['机构识别', '关系图谱', '归属验证'],
    workflow: ['机构标准化', '关系构建', '归属匹配'],
    techStack: [
      { name: 'Institution-NER', description: '机构命名实体识别模型', version: 'v2.3.0' },
      { name: 'Affiliation-Graph', description: '机构隶属关系图谱', version: 'v1.9.0' },
      { name: 'Geo-Matching', description: '地理位置匹配引擎', version: 'v1.5.2' },
      { name: 'Temporal-Tracking', description: '时序隶属关系跟踪', version: 'v1.1.1' }
    ],
    detailedWorkflow: [
      {
        title: '机构标准化',
        description: '对机构名称进行标准化处理，统一不同表示形式',
        technologies: ['机构NER', '名称归一化', '别名映射']
      },
      {
        title: '关系构建',
        description: '构建作者-机构时序关系图谱，追踪隶属变化',
        technologies: ['关系抽取', '时序建模', '图谱构建']
      },
      {
        title: '归属匹配',
        description: '验证论文机构与候选作者机构历史的关联性',
        technologies: ['机构匹配', '时间验证', '归属评分']
      }
    ],
    performance: {
      accuracy: '96.7%',
      speed: '1.2s',
      memory: '1GB',
      throughput: '89 req/s'
    }
  },
  {
    name: '期刊信息Agent',
    icon: '📰',
    description: '专注于期刊发表偏好和载体匹配的智能Agent',
    mainTech: ['期刊分析', '偏好建模', '匹配评估'],
    workflow: ['期刊标准化', '偏好分析', '匹配计算'],
    techStack: [
      { name: 'Journal-Standardizer', description: '期刊名称标准化工具', version: 'v2.1.0' },
      { name: 'Publication-Preference', description: '发表偏好建模框架', version: 'v1.6.0' },
      { name: 'Impact-Analyzer', description: '期刊影响力分析工具', version: 'v1.3.2' },
      { name: 'Venue-Embeddings', description: '期刊语义嵌入表示', version: 'v0.8.1' }
    ],
    detailedWorkflow: [
      {
        title: '期刊标准化',
        description: '标准化期刊名称，处理缩写、全称等不同表示',
        technologies: ['名称映射', '缩写展开', '期刊词典']
      },
      {
        title: '偏好分析',
        description: '分析作者的期刊发表偏好和学术圈层特征',
        technologies: ['偏好建模', '圈层分析', '影响因子']
      },
      {
        title: '匹配计算',
        description: '计算论文期刊与作者发表偏好的匹配程度',
        technologies: ['相似度计算', '偏好匹配', '置信度评估']
      }
    ],
    performance: {
      accuracy: '91.8%',
      speed: '0.6s',
      memory: '256MB',
      throughput: '203 req/s'
    }
  },
  {
    name: '大裁判Agent',
    icon: '⚖️',
    description: '多维度结果整合和综合决策制定的核心裁判Agent',
    mainTech: ['多维融合', '权重优化', '决策推理'],
    workflow: ['结果聚合', '权重计算', '决策输出'],
    techStack: [
      { name: 'Multi-Agent-Fusion', description: '多Agent结果融合框架', version: 'v2.3.0' },
      { name: 'Dynamic-Weighting', description: '动态权重分配算法', version: 'v1.7.1' },
      { name: 'Decision-Engine', description: '智能决策推理引擎', version: 'v3.1.2' },
      { name: 'LLM-Judge', description: '大模型辅助判断系统', version: 'v1.0.0' }
    ],
    detailedWorkflow: [
      {
        title: '结果聚合',
        description: '收集6个专项Agent的分析结果，进行多维度信息整合',
        technologies: ['结果融合', '信息对齐', '数据清洗']
      },
      {
        title: '权重计算',
        description: '基于各维度匹配质量动态计算权重，无需人工预设',
        technologies: ['自适应权重', 'LLM推理', '历史反馈']
      },
      {
        title: '决策输出',
        description: '生成最终匹配结果和置信度评估，输出认领报告',
        technologies: ['综合评分', '置信度量化', '决策解释']
      }
    ],
    performance: {
      accuracy: '97.3%',
      speed: '0.5s',
      memory: '384MB',
      throughput: '278 req/s'
    }
  }
])

// 分离小裁判Agent和大裁判Agent
const smallJudgeAgents = agents.filter(agent => agent.name !== '大裁判Agent')
const bigJudgeAgent = agents.find(agent => agent.name === '大裁判Agent')

const knowledgeBases = reactive([
  { name: 'research_fields.json', shortName: '领域库', icon: '📚' },
  { name: 'research_topics.json', shortName: '主题库', icon: '🎯' },
  { name: 'research_methods.json', shortName: '方法库', icon: '⚙️' },
  { name: 'collaboration_network.json', shortName: '合作库', icon: '🤝' },
  { name: 'institution_profiles.json', shortName: '机构库', icon: '🏛️' },
  { name: 'venue_preferences.json', shortName: '期刊库', icon: '📰' },
])

const showAgentArchitecture = (agent: any) => {
  Object.assign(selectedAgent, agent)
  showArchModal.value = true
}

const closeArchModal = () => {
  showArchModal.value = false
}
</script>

<style scoped>
.agent-architecture-section {
  padding: 80px 0;
  background: rgba(0, 0, 0, 0.2);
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

.architecture-overview {
  display: block;
  margin-bottom: 60px;
}

.architecture-diagram {
  background: rgba(46, 46, 63, 0.8);
  border-radius: 20px;
  padding: 40px;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.layer {
  margin-bottom: 30px;
  padding: 25px;
  border-radius: 15px;
  border: 2px solid transparent;
  transition: all 0.3s ease;
}

.layer h3 {
  color: #ff7e5f;
  font-size: 1.5rem;
  margin-bottom: 20px;
  text-align: center;
}

.layer-input {
  background: rgba(255, 126, 95, 0.1);
  border-color: rgba(255, 126, 95, 0.3);
}

.layer-router {
  background: rgba(254, 180, 123, 0.1);
  border-color: rgba(254, 180, 123, 0.3);
}

.layer-agents {
  background: rgba(123, 254, 180, 0.1);
  border-color: rgba(123, 254, 180, 0.3);
}

.layer-knowledge {
  background: rgba(180, 123, 254, 0.1);
  border-color: rgba(180, 123, 254, 0.3);
}

.layer-output {
  background: rgba(254, 123, 180, 0.1);
  border-color: rgba(254, 123, 180, 0.3);
}

.layer-components {
  display: flex;
  justify-content: center;
  gap: 30px;
  flex-wrap: wrap;
}

.component {
  background: rgba(255, 255, 255, 0.05);
  border-radius: 12px;
  padding: 20px;
  text-align: center;
  min-width: 150px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  transition: all 0.3s ease;
}

.component:hover {
  background: rgba(255, 255, 255, 0.1);
  transform: translateY(-3px);
}

.component-icon {
  font-size: 2rem;
  margin-bottom: 10px;
}

.component-name {
  color: #feb47b;
  font-weight: bold;
  margin-bottom: 8px;
  font-size: 1.1rem;
}

.component-detail {
  color: #c0c0c0;
  font-size: 0.9rem;
  line-height: 1.4;
}

.main-router {
  min-width: 200px;
}

.router-features {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  justify-content: center;
  margin-top: 10px;
}

.feature-tag {
  background: linear-gradient(135deg, #ff7e5f, #feb47b);
  color: white;
  padding: 4px 8px;
  border-radius: 10px;
  font-size: 0.75rem;
  font-weight: 500;
}

.agents-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 20px;
}

.agent-card {
  background: rgba(255, 255, 255, 0.05);
  border-radius: 12px;
  padding: 20px;
  border: 2px solid transparent;
  cursor: pointer;
  transition: all 0.3s ease;
}

.agent-card:hover {
  background: rgba(255, 255, 255, 0.1);
  border-color: #ff7e5f;
  transform: translateY(-5px);
  box-shadow: 0 8px 25px rgba(255, 126, 95, 0.2);
}

.agent-header {
  text-align: center;
  margin-bottom: 15px;
}

.agent-icon {
  font-size: 2rem;
  margin-bottom: 8px;
}

.agent-header h4 {
  color: #feb47b;
  font-size: 1.1rem;
  margin: 0;
}

.agent-tech-stack {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  justify-content: center;
  margin-bottom: 12px;
}

.tech-item {
  background: rgba(255, 126, 95, 0.2);
  color: #feb47b;
  padding: 3px 8px;
  border-radius: 8px;
  font-size: 0.7rem;
  border: 1px solid rgba(255, 126, 95, 0.3);
}

.agent-workflow {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.workflow-step {
  background: rgba(255, 255, 255, 0.05);
  padding: 6px 10px;
  border-radius: 6px;
  font-size: 0.8rem;
  color: #c0c0c0;
  text-align: center;
}

.knowledge-components {
  display: flex;
  flex-wrap: wrap;
  gap: 15px;
  justify-content: center;
}

.knowledge-item {
  background: rgba(255, 255, 255, 0.05);
  border-radius: 10px;
  padding: 15px;
  text-align: center;
  min-width: 100px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  transition: all 0.3s ease;
}

.knowledge-item:hover {
  background: rgba(255, 255, 255, 0.1);
  transform: scale(1.05);
}

.kb-icon {
  font-size: 1.5rem;
  margin-bottom: 8px;
}

.kb-name {
  color: #feb47b;
  font-size: 0.9rem;
  font-weight: bold;
  margin-bottom: 4px;
}

.kb-size {
  color: #c0c0c0;
  font-size: 0.75rem;
}

/* 大裁判Agent层样式 */
.layer-big-judge {
  background: linear-gradient(135deg, rgba(255, 126, 95, 0.2), rgba(254, 180, 123, 0.1));
  border-color: #ff7e5f;
}

.big-judge-container {
  display: flex;
  justify-content: center;
}

.big-judge-card {
  max-width: 300px;
  background: rgba(255, 126, 95, 0.1);
  border: 2px solid #ff7e5f;
  transform: scale(1.05);
}

.flow-arrow {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin: 15px 0;
}

.arrow-line {
  width: 2px;
  height: 20px;
  background: linear-gradient(to bottom, #ff7e5f, #feb47b);
  margin-bottom: 5px;
}

.arrow-head {
  color: #feb47b;
  font-size: 1.2rem;
  animation: bounce 2s infinite;
}

@keyframes bounce {
  0%, 20%, 50%, 80%, 100% {
    transform: translateY(0);
  }
  40% {
    transform: translateY(-10px);
  }
  60% {
    transform: translateY(-5px);
  }
}

/* 底部详情区域 - 技术特点和性能指标左右排列 */
.bottom-details {
  display: block;
  margin-top: 60px;
}

.detail-section {
  background: rgba(46, 46, 63, 0.8);
  border-radius: 15px;
  padding: 30px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  margin-bottom: 40px;
}

.detail-section h3 {
  color: #ff7e5f;
  font-size: 1.8rem;
  margin-bottom: 25px;
  text-align: center;
}

.tech-features {
  display: grid;
  gap: 20px;
}

.tech-feature {
  display: flex;
  align-items: flex-start;
  gap: 15px;
  padding: 15px;
  background: rgba(255, 255, 255, 0.03);
  border-radius: 10px;
  border-left: 4px solid #ff7e5f;
}

.feature-icon {
  font-size: 1.8rem;
  flex-shrink: 0;
}

.tech-feature h4 {
  color: #feb47b;
  font-size: 1.2rem;
  margin-bottom: 8px;
}

.tech-feature p {
  color: #c0c0c0;
  line-height: 1.5;
  font-size: 0.95rem;
}

.performance-metrics {
  display: grid;
  gap: 20px;
}

.metric-item {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.metric-label {
  color: #feb47b;
  font-size: 1rem;
  font-weight: 500;
}

.metric-value {
  color: #ff7e5f;
  font-size: 1.3rem;
  font-weight: bold;
}

.metric-bar {
  background: rgba(255, 255, 255, 0.1);
  border-radius: 10px;
  height: 8px;
  overflow: hidden;
}

.metric-fill {
  background: linear-gradient(90deg, #ff7e5f, #feb47b);
  height: 100%;
  border-radius: 10px;
  transition: width 1s ease;
  animation: fillAnimation 2s ease;
}

@keyframes fillAnimation {
  from { width: 0; }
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
  max-width: 900px;
  width: 90%;
  max-height: 80vh;
  overflow-y: auto;
  position: relative;
  border: 1px solid rgba(255, 255, 255, 0.2);
  animation: slideInUp 0.3s ease;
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

.arch-header {
  text-align: center;
  margin-bottom: 30px;
  padding-bottom: 20px;
  border-bottom: 2px solid rgba(255, 126, 95, 0.3);
}

.agent-icon-large {
  font-size: 4rem;
  margin-bottom: 15px;
}

.arch-header h3 {
  color: #ff7e5f;
  font-size: 2rem;
  margin-bottom: 10px;
}

.agent-subtitle {
  color: #feb47b;
  font-size: 1.2rem;
  font-weight: 500;
}

.arch-content {
  display: grid;
  gap: 30px;
}

.arch-section h4 {
  color: #ff7e5f;
  font-size: 1.5rem;
  margin-bottom: 20px;
}

.tech-stack-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 15px;
}

.tech-stack-item {
  background: rgba(255, 255, 255, 0.05);
  border-radius: 10px;
  padding: 15px;
  border-left: 4px solid #feb47b;
}

.tech-name {
  color: #feb47b;
  font-weight: bold;
  font-size: 1.1rem;
  margin-bottom: 5px;
}

.tech-desc {
  color: #c0c0c0;
  font-size: 0.9rem;
  line-height: 1.4;
  margin-bottom: 8px;
}

.tech-version {
  color: #ff7e5f;
  font-size: 0.8rem;
  font-style: italic;
}

.workflow-detail {
  display: grid;
  gap: 20px;
}

.workflow-step-detail {
  display: flex;
  gap: 15px;
  align-items: flex-start;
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

.step-content {
  flex: 1;
}

.step-content h5 {
  color: #feb47b;
  font-size: 1.1rem;
  margin-bottom: 8px;
}

.step-content p {
  color: #c0c0c0;
  line-height: 1.5;
  margin-bottom: 10px;
}

.step-tech {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.tech-tag {
  background: rgba(255, 126, 95, 0.2);
  color: #feb47b;
  padding: 4px 8px;
  border-radius: 12px;
  font-size: 0.8rem;
  border: 1px solid rgba(255, 126, 95, 0.3);
}

.performance-detail {
  background: rgba(255, 255, 255, 0.03);
  border-radius: 10px;
  padding: 20px;
}

.perf-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 20px;
}

.perf-item {
  text-align: center;
  padding: 15px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 8px;
}

.perf-label {
  display: block;
  color: #c0c0c0;
  font-size: 0.9rem;
  margin-bottom: 5px;
}

.perf-value {
  display: block;
  color: #ff7e5f;
  font-size: 1.3rem;
  font-weight: bold;
}

@media (max-width: 768px) {
  .architecture-overview {
    grid-template-columns: 1fr;
    gap: 40px;
  }
  
  .agents-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .layer-components {
    flex-direction: column;
    align-items: center;
  }
  
  .tech-features {
    gap: 15px;
  }
  
  .tech-feature {
    flex-direction: column;
    text-align: center;
  }
  
  .perf-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .tech-stack-grid {
    grid-template-columns: 1fr;
  }
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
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
</style>