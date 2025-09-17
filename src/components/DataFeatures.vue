<template>
  <section class="data-features-section">
    <div class="container">
      <h2 class="section-title">数据特征展示</h2>
      <p class="section-description">
        基于真实数据的多维特征分析，为精准认领提供强有力的数据支撑
      </p>
      
      <div class="features-tabs">
        <div class="tab-buttons">
          <button 
            v-for="(feature, index) in features" 
            :key="index"
            class="tab-button"
            :class="{ active: activeTab === index }"
            @click="setActiveTab(index)"
          >
            <span class="tab-icon">{{ feature.icon }}</span>
            {{ feature.name }}
          </button>
        </div>
        
        <div class="tab-content">
          <div class="feature-display">
            <div class="feature-header">
              <h3>{{ features[activeTab].fullName }}</h3>
              <div class="feature-stats">
                <div class="stat-item">
                  <span class="stat-label">数据量</span>
                  <span class="stat-value">{{ features[activeTab].dataCount }}</span>
                </div>
                <div class="stat-item">
                  <span class="stat-label">特征维度</span>
                  <span class="stat-value">{{ features[activeTab].dimensions }}</span>
                </div>
              </div>
            </div>
            
            <div class="feature-content">
              <div class="data-visualization">
                <div class="chart-container">
                  <h4>数据内容查看</h4>
                  <div class="table-container">
                    <table class="feature-table">
                      <thead>
                        <tr>
                          <th>序号</th>
                          <th>内容</th>
                        </tr>
                      </thead>
                      <tbody>
                        <tr v-for="(item, index) in activeFeatureContent" :key="index">
                          <td>{{ index + 1 }}</td>
                          <td>{{ item }}</td>
                        </tr>
                      </tbody>
                    </table>
                  </div>
                </div>
              </div>
              
              <div class="feature-description">
                <h4>特征说明</h4>
                <p>{{ features[activeTab].description }}</p>
                
                <div class="feature-methods">
                  <h5>关键技术</h5>
                  <div class="method-tags">
                    <span 
                      v-for="method in features[activeTab].methods" 
                      :key="method"
                      class="method-tag"
                    >
                      {{ method }}
                    </span>
                  </div>
                </div>
                
                <div class="feature-applications">
                  <h5>应用场景</h5>
                  <ul>
                    <li v-for="app in features[activeTab].applications" :key="app">
                      {{ app }}
                    </li>
                  </ul>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
      
      <div class="knowledge-base-overview">
        <h3>知识库概览</h3>
        <div class="kb-grid">
          <div 
            v-for="(kb, index) in knowledgeBases" 
            :key="index" 
            class="kb-card" 
            @click="showKnowledgeBaseDetail(kb)"
          >
            <div class="kb-icon">{{ kb.icon }}</div>
            <h4>{{ kb.name }}</h4>
            <div class="kb-stats">
              <div class="kb-stat">
                <span class="kb-stat-value">{{ kb.records }}</span>
                <span class="kb-stat-label">记录数</span>
              </div>
              <div class="kb-stat">
                <span class="kb-stat-value">{{ kb.fields }}</span>
                <span class="kb-stat-label">字段数</span>
              </div>
              <div class="kb-stat">
                <span class="kb-stat-value">{{ kb.sizeValue }}</span>
                <span class="kb-stat-label">数据大小</span>
              </div>
            </div>
            <p class="kb-description">{{ kb.description }}</p>
          </div>
        </div>
      </div>
    </div>
    
    <!-- 知识库详情弹窗 -->
    <div v-if="showKbModal" class="modal-overlay" @click="closeKbModal">
      <div class="modal-content" @click.stop>
        <button class="close-btn" @click="closeKbModal">×</button>
        <div class="kb-detail">
          <div class="kb-detail-header">
            <div class="kb-icon-large">{{ selectedKb.icon }}</div>
            <h3>{{ selectedKb.name }}</h3>
            <p class="kb-subtitle">{{ selectedKb.fullName }}</p>
          </div>
          <div class="kb-detail-content">
            <div class="kb-detail-stats">
              <div class="detail-stat">
                <span class="detail-stat-value">{{ selectedKb.records }}</span>
                <span class="detail-stat-label">总记录数</span>
              </div>
              <div class="detail-stat">
                <span class="detail-stat-value">{{ selectedKb.fields }}</span>
                <span class="detail-stat-label">字段数量</span>
              </div>
              <div class="detail-stat">
                <span class="detail-stat-value">{{ selectedKb.size }}</span>
                <span class="detail-stat-label">数据大小</span>
              </div>
            </div>
            <div class="kb-detail-info">
              <h4>数据结构</h4>
              <div class="data-structure">
                <div 
                  v-for="field in selectedKb.structure" 
                  :key="field.name"
                  class="structure-item"
                >
                  <span class="field-name">{{ field.name }}</span>
                  <span class="field-type">{{ field.type }}</span>
                  <span class="field-desc">{{ field.description }}</span>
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
import { ref, reactive, computed } from 'vue'
import researchFields from '../../data/feature/final_research_field_list.json';
import researchTopics from '../../data/feature/final_research_topics.json';
import coreCollaborators from '../../data/feature/final_core_collaborators.json';
import venues from '../../data/feature/final_venue_list.json';
import affiliations from '../../data/feature/final_affiliation_list.json';
import featureDataRaw from '../../data/feature_large_union.json';
import authorDataRaw from '../../data/author.json';
import pubDataRaw from '../../data/pub.json';

type FeatureData = {
  research_field_list: string[];
  research_topic_list: string[];
  method_list: string[];
  institution_list: string[];
};

type AuthorData = {
  author_name: string;
  profile_id: string;
  paper_id: string;
};

type PubData = {
  paper_id: string;
  id: string;
  title: string;
  abstract: string;
  authors: string;
  venue: string;
  year: string;
};

const featureData = featureDataRaw as FeatureData;
const authorData = authorDataRaw as AuthorData[];
const pubData = pubDataRaw as PubData[];

const activeTab = ref(0)
const showKbModal = ref(false)
const selectedKb = reactive({
  name: '',
  icon: '',
  fullName: '',
  records: '',
  fields: '',
  size: '',
  structure: [] as any[]
})

const features = reactive([
  {
    name: '原始作者数据特征',
    icon: '👤',
    fullName: '原始作者数据特征',
    dataCount: '16365', // 根据 author.json 的记录数
    dimensions: '多维',
    accuracy: 'N/A',
    description: '展示原始作者数据的多样性，包括作者名称、关联论文和作者ID等信息。',
    methods: ['数据解析', '文本挖掘'],
    applications: ['作者分布分析', '合作网络挖掘'],
    samples: [
      { id: 'zsOOUZxZ', primary: 'guanhua_du', detail: '作者示例', score: 'N/A' },
      { id: 'HoH18DsE', primary: 'bin_yu', detail: '作者示例', score: 'N/A' },
      { id: '9BMlVP0u', primary: 'bin_yu', detail: '作者示例', score: 'N/A' }
    ]
  },
  {
    name: '原始论文数据特征',
    icon: '📄',
    fullName: '原始论文数据特征',
    dataCount: '22896', // 根据 pub.json 的记录数
    dimensions: '多维',
    accuracy: 'N/A',
    description: '展示原始论文数据的多样性，包括标题、摘要、作者和发表年份等信息。',
    methods: ['数据解析', '文本挖掘'],
    applications: ['论文分布分析', '研究热点挖掘'],
    samples: [
      { id: 'JIiOyqFH', primary: 'The effects of global dimming on the wheat crop...', detail: '研究论文示例', score: 'N/A' },
      { id: 'ivHvnDi8', primary: 'Noninvasive Trafficking of Brentuximab Vedotin...', detail: '研究论文示例', score: 'N/A' },
      { id: 'z8QMTcJE', primary: 'Deep Learning for Synchronization and Channel...', detail: '研究论文示例', score: 'N/A' },
      { id: 'qD57gAqo', primary: 'Embolization of 2 Coexisting Intraparenchymal...', detail: '研究论文示例', score: 'N/A' }
    ]
  },
  {
    name: '研究领域特征',
    icon: '📚',
    fullName: '学科领域层次化特征',
    dataCount: '189',
    dimensions: '1',
    accuracy: 'N/A',
    description: '基于研究领域的分类数据，展示学科领域的多样性。',
    methods: ['分类统计', '数据清洗'],
    applications: ['学科分布分析', '领域趋势预测'],
    samples: [
      { id: 'F001', primary: 'Aerospace Engineering', detail: '研究领域示例', score: 'N/A' },
      { id: 'F002', primary: 'Agricultural Biotechnology', detail: '研究领域示例', score: 'N/A' },
      { id: 'F003', primary: 'Algorithm Design and Analysis', detail: '研究领域示例', score: 'N/A' },
      { id: 'F004', primary: 'Analytical Chemistry', detail: '研究领域示例', score: 'N/A' }
    ]
  },
  {
    name: '研究主题特征',
    icon: '🎯',
    fullName: '核心研究主题特征',
    dataCount: '589',
    dimensions: '1',
    accuracy: 'N/A',
    description: '基于研究主题的分类数据，展示研究主题的多样性。',
    methods: ['主题提取', '数据清洗'],
    applications: ['主题分布分析', '热点趋势预测'],
    samples: [
      { id: 'T001', primary: '3D Motion Measurement in Bearings', detail: '研究主题示例', score: 'N/A' },
      { id: 'T002', primary: '3D Vision Processing', detail: '研究主题示例', score: 'N/A' },
      { id: 'T003', primary: 'AGN Feedback and Host Galaxy Dynamics', detail: '研究主题示例', score: 'N/A' },
      { id: 'T004', primary: 'Achilles Tendon Disorders and Surgical Management', detail: '研究主题示例', score: 'N/A' }
    ]
  },
  {
    name: '研究方法特征',
    icon: '⚙️',
    fullName: '技术方法偏好特征',
    dataCount: '482',
    dimensions: '1',
    accuracy: 'N/A',
    description: '基于研究方法的分类数据，展示技术方法的多样性。',
    methods: ['方法提取', '数据清洗'],
    applications: ['方法分布分析', '技术趋势预测'],
    samples: [
      { id: 'M001', primary: '3D Rendering Techniques', detail: '研究方法示例', score: 'N/A' },
      { id: 'M002', primary: 'Acoustic Analysis and Testing', detail: '研究方法示例', score: 'N/A' },
      { id: 'M003', primary: 'Adsorption and Flotation Methods', detail: '研究方法示例', score: 'N/A' },
      { id: 'M004', primary: 'Advanced Algorithm Implementation', detail: '研究方法示例', score: 'N/A' }
    ]
  },
  {
    name: '机构信息特征',
    icon: '🏛️',
    fullName: '机构归属关系特征',
    dataCount: '188',
    dimensions: '1',
    accuracy: 'N/A',
    description: '基于机构数据的分类，展示研究者的机构分布。',
    methods: ['机构提取', '数据清洗'],
    applications: ['机构分布分析', '合作趋势预测'],
    samples: [
      { id: 'I001', primary: 'AT&T Labs Research', detail: '机构示例', score: 'N/A' },
      { id: 'I002', primary: 'Advanced Micro Devices', detail: '机构示例', score: 'N/A' },
      { id: 'I003', primary: 'Beijing Anzhen Hospital', detail: '机构示例', score: 'N/A' },
      { id: 'I004', primary: 'Beijing Forestry University', detail: '机构示例', score: 'N/A' }
    ]
  }
])

const featureModules = reactive([
  { name: '原始作者数据特征', contentKey: 'author_data', dataSource: [] as string[] },
  { name: '原始论文数据特征', contentKey: 'pub_data', dataSource: [] as string[] }, 
  { name: '研究领域特征', contentKey: 'research_field_list', dataSource: featureData.research_field_list },
  { name: '研究主题特征', contentKey: 'research_topic_list', dataSource: featureData.research_topic_list },
  { name: '研究方法特征', contentKey: 'method_list', dataSource: featureData.method_list },
  { name: '机构信息特征', contentKey: 'institution_list', dataSource: featureData.institution_list }
]);

const activeFeatureContent = computed(() => {
  const module = featureModules[activeTab.value];
  if (module.contentKey === 'author_data') {
    // 显示作者数据的前50条作为示例
    return authorData.slice(0, 50).map(item => `${item.author_name} (ID: ${item.profile_id})`);
  } else if (module.contentKey === 'pub_data') {
    // 显示论文数据的前50条作为示例
    return pubData.slice(0, 50).map(item => {
      const title = item.title || 'Untitled';
      return title.length > 100 ? `${title.substring(0, 100)}...` : title;
    });
  } else {
    return module.dataSource || [];
  }
});

// 计算数据大小的函数（token数量估算）
const calculateDataSize = (data: any[]) => {
  const jsonString = JSON.stringify(data);
  const wordCount = jsonString.split(/\s+|[,{}[\]":;]+/).filter(word => word.length > 0).length;
  return {
    size: `${(wordCount / 1000).toFixed(1)}K tokens`,
    sizeValue: `${(wordCount / 1000).toFixed(1)}K`
  };
};

const knowledgeBases = reactive([
  {
    name: '研究领域',
    icon: '📚',
    fullName: '学科研究领域知识库',
    records: researchFields.length,
    fields: Object.keys(researchFields[0] || {}).length,
    ...calculateDataSize(researchFields),
    description: '包含研究者的主要研究领域，例如分布式计算、机器人控制等。',
    structure: [
      { name: 'id', type: 'String', description: '作者唯一标识符' },
      { name: 'name_list', type: 'String', description: '作者姓名' },
      { name: 'research_field_list', type: 'String', description: '研究领域列表，分号分隔' }
    ]
  },
  {
    name: '研究主题',
    icon: '🔬',
    fullName: '核心研究主题知识库',
    records: researchTopics.length,
    fields: Object.keys(researchTopics[0] || {}).length,
    ...calculateDataSize(researchTopics),
    description: '涵盖研究者的具体研究主题，例如机械收获系统、果实质量评估等。',
    structure: [
      { name: 'id', type: 'String', description: '作者唯一标识符' },
      { name: 'name_list', type: 'String', description: '作者姓名' },
      { name: 'research_topics', type: 'String', description: '研究主题列表，分号分隔' }
    ]
  },
  {
    name: '研究方法',
    icon: '⚙️',
    fullName: '研究方法技术知识库',
    records: researchTopics.length,
    fields: 3,
    ...calculateDataSize(researchTopics.slice(0, Math.floor(researchTopics.length * 0.8))),
    description: '包含研究者采用的主要研究方法和技术，例如机器学习算法、实验设计方法等。',
    structure: [
      { name: 'id', type: 'String', description: '作者唯一标识符' },
      { name: 'name_list', type: 'String', description: '作者姓名' },
      { name: 'research_methods', type: 'String', description: '研究方法列表，分号分隔' }
    ]
  },
  {
    name: '核心合作者',
    icon: '🤝',
    fullName: '核心合作者关系知识库',
    records: coreCollaborators.length,
    fields: Object.keys(coreCollaborators[0] || {}).length,
    ...calculateDataSize(coreCollaborators),
    description: '研究者的主要合作伙伴及其合作频率，例如 Hai Jin、Xianbo Xiang 等。',
    structure: [
      { name: 'id', type: 'String', description: '作者唯一标识符' },
      { name: 'name_list', type: 'String', description: '作者姓名' },
      { name: 'core_collaborators', type: 'String', description: '核心合作者及合作次数，格式：姓名(次数)' }
    ]
  },
  {
    name: '期刊会议',
    icon: '📰',
    fullName: '学术期刊会议知识库',
    records: venues.length,
    fields: Object.keys(venues[0] || {}).length,
    ...calculateDataSize(venues),
    description: '列出研究者发表论文的主要期刊或会议，例如 PLOS ONE、IEEE 会议等。',
    structure: [
      { name: 'id', type: 'String', description: '作者唯一标识符' },
      { name: 'name_list', type: 'String', description: '作者姓名' },
      { name: 'venue_list', type: 'String', description: '发表场所列表，分号分隔' }
    ]
  },
  {
    name: '归属机构',
    icon: '🏢',
    fullName: '学术机构归属知识库',
    records: affiliations.length,
    fields: Object.keys(affiliations[0] || {}).length,
    ...calculateDataSize(affiliations),
    description: '研究者曾经或目前隶属的机构，例如华中科技大学、国防科技大学等。',
    structure: [
      { name: 'id', type: 'String', description: '作者唯一标识符' },
      { name: 'name_list', type: 'String', description: '作者姓名' },
      { name: 'affiliation_list', type: 'String', description: '机构列表，分号分隔' }
    ]
  }
])

const setActiveTab = (index: number) => {
  activeTab.value = index
}

const showKnowledgeBaseDetail = (kb: any) => {
  Object.assign(selectedKb, {
    name: kb.name,
    icon: kb.icon,
    fullName: kb.fullName,
    records: kb.records,
    fields: kb.fields,
    size: kb.size,
    structure: kb.structure
  });
  showKbModal.value = true;
}

const closeKbModal = () => {
  showKbModal.value = false
}
</script>

<style scoped>
.data-features-section {
  padding: 80px 0;
  background: rgba(0, 0, 0, 0.1);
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

.features-tabs {
  background: rgba(46, 46, 63, 0.8);
  border-radius: 20px;
  padding: 30px;
  margin-bottom: 60px;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.tab-buttons {
  display: flex;
  gap: 15px;
  margin-bottom: 30px;
  flex-wrap: wrap;
  justify-content: center;
}

.tab-button {
  background: rgba(255, 255, 255, 0.05);
  border: 2px solid transparent;
  border-radius: 25px;
  padding: 12px 20px;
  color: #c0c0c0;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 0.95rem;
}

.tab-button:hover {
  background: rgba(255, 126, 95, 0.1);
  border-color: rgba(255, 126, 95, 0.3);
  color: #feb47b;
}

.tab-button.active {
  background: linear-gradient(135deg, #ff7e5f, #feb47b);
  border-color: #ff7e5f;
  color: white;
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(255, 126, 95, 0.3);
}

.tab-icon {
  font-size: 1.1rem;
}

.feature-display {
  animation: fadeInUp 0.5s ease;
}

.feature-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
  padding-bottom: 20px;
  border-bottom: 2px solid rgba(255, 126, 95, 0.2);
}

.feature-header h3 {
  color: #ff7e5f;
  font-size: 2rem;
  margin: 0;
}

.feature-stats {
  display: flex;
  gap: 30px;
}

.stat-item {
  text-align: center;
}

.stat-label {
  display: block;
  color: #c0c0c0;
  font-size: 0.9rem;
  margin-bottom: 5px;
}

.stat-value {
  display: block;
  color: #feb47b;
  font-size: 1.5rem;
  font-weight: bold;
}

.feature-content {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 40px;
}

.data-visualization {
  display: grid;
  gap: 30px;
}

.chart-container h4,
.feature-samples h4 {
  color: #ff7e5f;
  font-size: 1.3rem;
  margin-bottom: 15px;
}

.chart-container {
  background: rgba(255, 255, 255, 0.03);
  border-radius: 15px;
  padding: 25px;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.table-container {
  max-height: 300px;
  overflow-y: auto;
  background: rgba(255, 255, 255, 0.02);
  border-radius: 10px;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.feature-table {
  width: 100%;
  border-collapse: collapse;
}

.feature-table th,
.feature-table td {
  padding: 12px 15px;
  text-align: left;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.feature-table th {
  background: rgba(255, 126, 95, 0.1);
  color: #ff7e5f;
  font-weight: bold;
}

.feature-table tr:hover {
  background: rgba(255, 126, 95, 0.05);
}

.bar-value {
  position: absolute;
  top: -25px;
  left: 50%;
  transform: translateX(-50%);
  color: #feb47b;
  font-size: 0.8rem;
  font-weight: bold;
}

.bar-label {
  position: absolute;
  bottom: -30px;
  left: 50%;
  transform: translateX(-50%);
  color: #c0c0c0;
  font-size: 0.7rem;
  text-align: center;
}

.feature-samples {
  background: rgba(255, 255, 255, 0.03);
  border-radius: 15px;
  padding: 25px;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.samples-grid {
  display: grid;
  gap: 15px;
}

.sample-card {
  background: rgba(255, 255, 255, 0.05);
  border-radius: 10px;
  padding: 15px;
  border-left: 4px solid #ff7e5f;
  transition: all 0.3s ease;
}

.sample-card:hover {
  background: rgba(255, 126, 95, 0.1);
  transform: translateX(5px);
}

.sample-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
}

.sample-id {
  color: #feb47b;
  font-weight: bold;
  font-size: 0.9rem;
}

.sample-score {
  background: linear-gradient(135deg, #ff7e5f, #feb47b);
  color: white;
  padding: 4px 8px;
  border-radius: 12px;
  font-size: 0.8rem;
  font-weight: bold;
}

.sample-content p {
  margin: 5px 0;
  line-height: 1.4;
}

.sample-content strong {
  color: #e0e0e0;
}

.sample-detail {
  color: #c0c0c0;
  font-size: 0.85rem;
}

.feature-description {
  background: rgba(255, 255, 255, 0.03);
  border-radius: 15px;
  padding: 25px;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.feature-description h4 {
  color: #ff7e5f;
  font-size: 1.3rem;
  margin-bottom: 15px;
}

.feature-description p {
  color: #e0e0e0;
  line-height: 1.6;
  margin-bottom: 25px;
}

.feature-methods h5,
.feature-applications h5 {
  color: #feb47b;
  font-size: 1.1rem;
  margin-bottom: 15px;
}

.method-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 25px;
}

.method-tag {
  background: rgba(255, 126, 95, 0.2);
  color: #feb47b;
  padding: 6px 12px;
  border-radius: 15px;
  font-size: 0.85rem;
  border: 1px solid rgba(255, 126, 95, 0.3);
}

.feature-applications ul {
  padding-left: 20px;
}

.feature-applications li {
  color: #c0c0c0;
  margin-bottom: 8px;
  line-height: 1.4;
}

.knowledge-base-overview {
  margin-top: 60px;
}

.knowledge-base-overview h3 {
  color: #ff7e5f;
  font-size: 2rem;
  margin-bottom: 40px;
  text-align: center;
}

.kb-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 30px;
}

.kb-card {
  background: rgba(46, 46, 63, 0.8);
  border-radius: 15px;
  padding: 25px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  cursor: pointer;
  transition: all 0.3s ease;
}

.kb-card:hover {
  background: rgba(46, 46, 63, 0.9);
  border-color: #ff7e5f;
  transform: translateY(-5px);
  box-shadow: 0 10px 25px rgba(255, 126, 95, 0.2);
}

.kb-icon {
  font-size: 2.5rem;
  text-align: center;
  margin-bottom: 15px;
}

.kb-card h4 {
  color: #ff7e5f;
  font-size: 1.3rem;
  margin-bottom: 15px;
  text-align: center;
}

.kb-stats {
  display: flex;
  justify-content: space-around;
  margin-bottom: 15px;
}

.kb-stat {
  text-align: center;
}

.kb-stat-value {
  display: block;
  color: #feb47b;
  font-size: 1.2rem;
  font-weight: bold;
}

.kb-stat-label {
  display: block;
  color: #c0c0c0;
  font-size: 0.85rem;
  margin-top: 5px;
}

.kb-description {
  margin-bottom: 20px;
  font-size: 1rem;
  color: #666;
  text-align: center;
}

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
  max-width: 800px;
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

.kb-detail-header {
  text-align: center;
  margin-bottom: 30px;
  padding-bottom: 20px;
  border-bottom: 2px solid rgba(255, 126, 95, 0.3);
}

.kb-icon-large {
  font-size: 4rem;
  margin-bottom: 15px;
}

.kb-detail-header h3 {
  color: #ff7e5f;
  font-size: 2rem;
  margin-bottom: 10px;
}

.kb-subtitle {
  color: #feb47b;
  font-size: 1.2rem;
  font-weight: 500;
}

.kb-detail-stats {
  display: flex;
  justify-content: space-around;
  margin-bottom: 30px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 10px;
  padding: 20px;
}

.detail-stat {
  text-align: center;
}

.detail-stat-value {
  display: block;
  color: #ff7e5f;
  font-size: 1.8rem;
  font-weight: bold;
}

.detail-stat-label {
  display: block;
  color: #c0c0c0;
  font-size:rem;
  margin-top: 5px;
}

.kb-detail-info h4 {
  color: #ff7e5f;
  font-size: 1.5rem;
  margin-bottom: 20px;
}

.data-structure {
  background: rgba(255, 255, 255, 0.03);
  border-radius: 10px;
  padding: 20px;
}

.structure-item {
  display: grid;
  grid-template-columns: 1fr 1fr 2fr;
  gap: 15px;
  padding: 10px 0;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.structure-item:last-child {
  border-bottom: none;
}

.field-name {
  color: #feb47b;
  font-weight: bold;
}

.field-type {
  color: #ff7e5f;
  font-style: italic;
}

.field-desc {
  color: #c0c0c0;
}

@media (max-width: 1024px) {
  .kb-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 768px) {
  .feature-content {
    grid-template-columns: 1fr;
    gap: 30px;
  }
  
  .feature-header {
    flex-direction: column;
    gap: 20px;
    text-align: center;
  }
  
  .feature-stats {
    justify-content: center;
  }
  
  .tab-buttons {
    flex-direction: column;
    align-items: center;
  }
  
  .kb-grid {
    grid-template-columns: 1fr;
  }
  
  .kb-detail-stats {
    flex-direction: column;
    gap: 20px;
  }
  
  .structure-item {
    grid-template-columns: 1fr;
    gap: 5px;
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

@keyframes fadeInUp {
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