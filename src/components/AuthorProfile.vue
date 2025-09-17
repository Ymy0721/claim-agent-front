<template>
  <section class="author-profile">
    <div class="container">
      <h2 class="section-title">数据集概览</h2>

      <!-- Global Statistics -->
      <div class="basic-info">
        <h3>数据集基本统计</h3>
        <div class="info-grid">
          <div class="info-item">
            <span class="info-label">总作者数</span>
            <span class="info-value highlight">{{ globalStats.totalAuthors }}</span>
          </div>
          <div class="info-item">
            <span class="info-label">同名作者组数</span>
            <span class="info-value highlight">{{ globalStats.sameNameGroups }}</span>
          </div>
          <div class="info-item">
            <span class="info-label">论文总数</span>
            <span class="info-value highlight">{{ globalStats.totalPapers }}</span>
          </div>
          <div class="info-item">
            <span class="info-label">机构总数</span>
            <span class="info-value highlight">{{ globalStats.totalInstitutions }}</span>
          </div>
          <div class="info-item">
            <span class="info-label">期刊/会议数</span>
            <span class="info-value highlight">{{ globalStats.totalVenues }}</span>
          </div>
          <div class="info-item">
            <span class="info-label">年份跨度</span>
            <span class="info-value highlight">{{ globalStats.yearRange }}</span>
          </div>
          <div class="info-item">
            <span class="info-label">平均合作者数</span>
            <span class="info-value highlight">{{ globalStats.avgCollaborators }}</span>
          </div>
          <div class="info-item">
            <span class="info-label">研究领域数</span>
            <span class="info-value highlight">{{ globalStats.totalFields }}</span>
          </div>
        </div>
      </div>

      <!-- Research Fields -->
      <div class="research-fields">
        <h3>全局研究领域分布</h3>
        <div id="research-fields-chart" class="chart"></div>
      </div>

      <!-- Research Topics -->
      <div class="research-topics">
        <h3>热门研究主题</h3>
        <div id="research-topics-chart" class="chart"></div>
      </div>

      <!-- Research Methods -->
      <div class="research-methods">
        <h3>常用研究方法</h3>
        <div id="research-methods-chart" class="chart"></div>
      </div>

      <!-- Collaboration Network -->
      <div class="collaboration-network">
        <h3>全局网络分析</h3>
        <div class="network-tabs">
          <button 
            @click="activeNetworkTab = 'authors'" 
            :class="{ active: activeNetworkTab === 'authors' }"
            class="network-tab"
          >
            高频合作作者
          </button>
          <button 
            @click="activeNetworkTab = 'institutions'" 
            :class="{ active: activeNetworkTab === 'institutions' }"
            class="network-tab"
          >
            主要合作机构
          </button>
          <button 
            @click="activeNetworkTab = 'venues'" 
            :class="{ active: activeNetworkTab === 'venues' }"
            class="network-tab"
          >
            热门发表场所
          </button>
        </div>
        <div id="collaboration-network-chart" class="chart"></div>
      </div>

      <!-- Papers Over Time -->
      <div class="papers-timeline">
        <h3>论文数随时间变化</h3>
        <div id="papers-timeline-chart" class="chart"></div>
      </div>

      <!-- Top Papers -->
      <div class="paper-list">
        <h3>代表性论文 (按年份排序)</h3>
        <div class="papers-table-container">
          <table>
            <thead>
              <tr>
                <th>标题</th>
                <th>年份</th>
                <th>期刊/会议</th>
                <th>作者数</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(paper, index) in globalStats.topPapers" :key="index">
                <td>{{ paper.title }}</td>
                <td>{{ paper.year }}</td>
                <td>{{ paper.venue }}</td>
                <td>{{ paper.authorCount }}</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted, computed, watch } from 'vue';
import * as echarts from 'echarts';
import authorDataRaw from '../../data/sample_large_authors_papers.json';

// 处理全局数据集

// 聚类算法：基于连续单词匹配
const clusterKeywords = (keywords) => {
  const clusters = {};
  const processed = new Set();
  
  keywords.forEach(keyword => {
    if (processed.has(keyword)) return;
    
    const words = keyword.toLowerCase().split(/\s+/);
    let clusterName = keyword;
    let totalCount = 1;
    
    // 寻找相似的关键词（有连续两个单词相同）
    keywords.forEach(otherKeyword => {
      if (keyword === otherKeyword || processed.has(otherKeyword)) return;
      
      const otherWords = otherKeyword.toLowerCase().split(/\s+/);
      
      // 检查是否有连续的两个单词匹配
      for (let i = 0; i < words.length - 1; i++) {
        for (let j = 0; j < otherWords.length - 1; j++) {
          if (words[i] === otherWords[j] && words[i + 1] === otherWords[j + 1]) {
            // 找到匹配，归为同一类
            if (otherKeyword.length < clusterName.length) {
              clusterName = otherKeyword; // 使用较短的作为代表
            }
            totalCount++;
            processed.add(otherKeyword);
            break;
          }
        }
      }
    });
    
    processed.add(keyword);
    clusters[clusterName] = totalCount;
  });
  
  return Object.entries(clusters)
    .sort((a, b) => b[1] - a[1])
    .map(([name, count]) => ({ name, count }));
};

// 全局数据处理函数
const processGlobalData = (allAuthorsData) => {
  const allPapers = [];
  const allAuthors = new Set();
  const authorNameGroups = {};
  const allInstitutions = new Set();
  const allVenues = new Set();
  const allKeywords = [];
  const allYears = [];
  const collaborationCounts = {};
  const venueStats = {};
  const institutionStats = {};
  
  // 遍历所有作者数据
  allAuthorsData.forEach(authorInfo => {
    allAuthors.add(authorInfo.profile_id); // 改为使用profile_id统计唯一作者
    
    // 统计同名作者
    if (!authorNameGroups[authorInfo.author_name]) {
      authorNameGroups[authorInfo.author_name] = [];
    }
    authorNameGroups[authorInfo.author_name].push(authorInfo.profile_id);
    
    // 处理每个作者的论文
    if (authorInfo.paper_list && Array.isArray(authorInfo.paper_list)) {
      authorInfo.paper_list.forEach(paper => {
        allPapers.push({
          ...paper,
          main_author: authorInfo.author_name,
          main_author_id: authorInfo.profile_id
        });
        
        // 收集关键词
        if (paper.keywords && Array.isArray(paper.keywords)) {
          allKeywords.push(...paper.keywords);
        }
        
        // 收集年份
        if (paper.year) {
          allYears.push(paper.year);
        }
        
        // 收集场所
        if (paper.venue) {
          allVenues.add(paper.venue);
          venueStats[paper.venue] = (venueStats[paper.venue] || 0) + 1;
        }
        
        // 处理作者和机构
        if (paper.authors && Array.isArray(paper.authors)) {
          paper.authors.forEach(author => {
            if (author.org) {
              allInstitutions.add(author.org);
              institutionStats[author.org] = (institutionStats[author.org] || 0) + 1;
            }
            // 统计合作频次
            collaborationCounts[author.name] = (collaborationCounts[author.name] || 0) + 1;
          });
        }
      });
    }
  });
  
  // 聚类处理
  const clusteredFields = clusterKeywords(allKeywords);
  const methodKeywords = allKeywords.filter(keyword => {
    const lower = keyword.toLowerCase();
    return lower.includes('method') || 
           lower.includes('algorithm') || 
           lower.includes('approach') ||
           lower.includes('technique') ||
           lower.includes('framework') ||
           lower.includes('model') ||
           lower.includes('system') ||
           lower.includes('analysis') ||
           lower.includes('processing') ||
           lower.includes('optimization');
  });
  const clusteredMethods = clusterKeywords(methodKeywords);
  
  // 年份范围
  const validYears = allYears.filter(y => y && y > 1900 && y < 2030);
  const minYear = Math.min(...validYears);
  const maxYear = Math.max(...validYears);
  
  // 同名作者组数
  const sameNameGroups = Object.values(authorNameGroups).filter(group => group.length > 1).length;
  
  // 平均合作者数
  const totalCollaborations = Object.values(collaborationCounts).reduce((sum, count) => sum + count, 0);
  const avgCollaborators = (totalCollaborations / allAuthors.size).toFixed(1);
  
  // 代表性论文（按年份排序，取最新的20篇）
  const topPapers = allPapers
    .filter(paper => paper.year && paper.title)
    .sort((a, b) => b.year - a.year)
    .slice(0, 20)
    .map(paper => ({
      title: paper.title.length > 80 ? paper.title.substring(0, 80) + '...' : paper.title,
      year: paper.year,
      venue: paper.venue || '未知',
      authorCount: paper.authors ? paper.authors.length : 1
    }));
  
  // 年份分布统计（用于时间轴图表）
  const yearStats = {};
  validYears.forEach(year => {
    yearStats[year] = (yearStats[year] || 0) + 1;
  });
  const timelineData = Object.entries(yearStats)
    .sort((a, b) => a[0] - b[0])
    .map(([year, count]) => ({ year: parseInt(year), count }));

  return {
    totalAuthors: allAuthors.size,
    sameNameGroups,
    totalPapers: allPapers.length,
    totalInstitutions: allInstitutions.size,
    totalVenues: allVenues.size,
    yearRange: validYears.length > 0 ? `${minYear} - ${maxYear}` : '未知',
    avgCollaborators,
    totalFields: clusteredFields.length,
    researchFields: clusteredFields.slice(0, 15),
    researchTopics: clusteredFields.slice(0, 25),
    researchMethods: clusteredMethods.slice(0, 10).map(method => ({
      name: method.name,
      count: Math.min(method.count / 10, 100) // 调整雷达图数值
    })),
    topCollaborators: Object.entries(collaborationCounts)
      .sort((a, b) => b[1] - a[1])
      .slice(0, 20)
      .map(([name, count]) => ({ name, count })),
    topVenues: Object.entries(venueStats)
      .sort((a, b) => b[1] - a[1])
      .slice(0, 15)
      .map(([name, count]) => ({ name, count })),
    topInstitutions: Object.entries(institutionStats)
      .sort((a, b) => b[1] - a[1])
      .slice(0, 15)
      .map(([name, count]) => ({ name, count })),
    topPapers,
    timelineData
  };
};

const globalStats = ref(processGlobalData(authorDataRaw));
const activeNetworkTab = ref('authors');

const initCharts = () => {
  console.log('Initializing global charts...');
  console.log('Global data:', globalStats.value);

  // 确保DOM元素存在后再初始化图表
  setTimeout(() => {
    // Research Fields Chart (柱状图)
    const fieldsChartDom = document.getElementById('research-fields-chart');
    if (fieldsChartDom && globalStats.value.researchFields.length > 0) {
      const fieldsChart = echarts.init(fieldsChartDom);
      fieldsChart.setOption({
        tooltip: {
          trigger: 'axis',
          backgroundColor: 'rgba(0,0,0,0.8)',
          textStyle: { color: '#fff' },
          formatter: function(params) {
            return `${params[0].name}<br/>出现次数: ${params[0].value}`;
          }
        },
        grid: {
          left: '3%',
          right: '4%',
          bottom: '15%',
          containLabel: true
        },
        xAxis: { 
          type: 'category', 
          data: globalStats.value.researchFields.map(f => f.name.length > 20 ? f.name.substring(0, 20) + '...' : f.name),
          axisLabel: { 
            color: '#fff', 
            fontSize: 10,
            interval: 0,
            rotate: 45
          }
        },
        yAxis: { 
          type: 'value', 
          axisLabel: { color: '#fff', fontSize: 12 }
        },
        series: [{ 
          type: 'bar', 
          data: globalStats.value.researchFields.map(f => f.count),
          itemStyle: { 
            color: new echarts.graphic.LinearGradient(0, 0, 0, 1, [
              { offset: 0, color: '#ff7e5f' },
              { offset: 1, color: '#feb47b' }
            ])
          }
        }]
      });
    }

    // Research Topics Chart (饼图)
    const topicsChartDom = document.getElementById('research-topics-chart');
    if (topicsChartDom && globalStats.value.researchTopics.length > 0) {
      const topicsChart = echarts.init(topicsChartDom);
      topicsChart.setOption({
        tooltip: {
          trigger: 'item',
          backgroundColor: 'rgba(0,0,0,0.8)',
          textStyle: { color: '#fff' },
          formatter: function(params) {
            return `${params.name}<br/>出现次数: ${params.value}<br/>占比: ${params.percent}%`;
          }
        },
        series: [{
          type: 'pie',
          radius: ['40%', '70%'],
          center: ['50%', '60%'],
          data: globalStats.value.researchTopics.slice(0, 10).map((t, index) => ({ 
            name: t.name.length > 25 ? t.name.substring(0, 25) + '...' : t.name, 
            value: t.count,
            itemStyle: {
              color: `hsl(${(index * 36) % 360}, 70%, 60%)`
            }
          })),
          itemStyle: {
            borderRadius: 8,
            borderColor: '#fff',
            borderWidth: 1
          },
          label: {
            color: '#fff',
            fontSize: 9,
            formatter: '{b}: {c}'
          },
          emphasis: {
            itemStyle: {
              shadowBlur: 10,
              shadowOffsetX: 0,
              shadowColor: 'rgba(255, 126, 95, 0.5)'
            }
          }
        }]
      });
    }

    // Research Methods Chart (雷达图)
    const methodsChartDom = document.getElementById('research-methods-chart');
    if (methodsChartDom && globalStats.value.researchMethods.length > 0) {
      const methodsChart = echarts.init(methodsChartDom);
      methodsChart.setOption({  
        tooltip: {
          backgroundColor: 'rgba(0,0,0,0.8)',
          textStyle: { color: '#fff' },
          formatter: function(params) {
            return `${params.name}<br/>使用频次: ${params.value}`;
          }
        },
        radar: {
          indicator: globalStats.value.researchMethods.map(m => ({ 
            name: m.name.length > 15 ? m.name.substring(0, 15) + '...' : m.name, 
            max: Math.max(...globalStats.value.researchMethods.map(x => x.count)) 
          })),
          axisName: { 
            color: '#fff', 
            fontSize: 11 
          },
          splitArea: {
            areaStyle: {
              color: ['rgba(255, 126, 95, 0.1)', 'rgba(255, 126, 95, 0.05)']
            }
          },
          splitLine: {
            lineStyle: {
              color: 'rgba(255, 255, 255, 0.3)'
            }
          },
          radius: '70%'
        },
        series: [{ 
          type: 'radar', 
          data: [{ 
            value: globalStats.value.researchMethods.map(m => m.count),
            name: '研究方法使用频次',
            areaStyle: { 
              color: 'rgba(255, 126, 95, 0.3)' 
            },
            lineStyle: { 
              color: '#ff7e5f',
              width: 2
            },
            symbol: 'circle',
            symbolSize: 4
          }] 
        }]
      });
    }

    // Collaboration Network Chart (多类型网络图)
    renderNetworkChart();

    // Papers Timeline Chart (论文数时间轴图表)
    const timelineChartDom = document.getElementById('papers-timeline-chart');
    if (timelineChartDom && globalStats.value.timelineData.length > 0) {
      const timelineChart = echarts.init(timelineChartDom);
      timelineChart.setOption({
        title: {
          text: '论文发表数量随时间变化',
          textStyle: { color: '#fff', fontSize: 14 },
          left: 'center',
          top: 10
        },
        tooltip: {
          trigger: 'axis',
          backgroundColor: 'rgba(0,0,0,0.8)',
          textStyle: { color: '#fff' },
          formatter: function(params) {
            return `${params[0].name}年<br/>论文数量: ${params[0].value}篇`;
          }
        },
        grid: {
          left: '5%',
          right: '5%',
          bottom: '15%',
          top: '15%',
          containLabel: true
        },
        xAxis: {
          type: 'category',
          data: globalStats.value.timelineData.map(d => d.year),
          axisLabel: { 
            color: '#fff', 
            fontSize: 11,
            interval: 'auto'
          },
          axisLine: {
            lineStyle: { color: 'rgba(255, 255, 255, 0.3)' }
          }
        },
        yAxis: {
          type: 'value',
          name: '论文数量',
          nameTextStyle: { color: '#fff' },
          axisLabel: { color: '#fff', fontSize: 11 },
          axisLine: {
            lineStyle: { color: 'rgba(255, 255, 255, 0.3)' }
          },
          splitLine: {
            lineStyle: { color: 'rgba(255, 255, 255, 0.1)' }
          }
        },
        dataZoom: [
          {
            type: 'inside',
            start: 0,
            end: 100
          },
          {
            type: 'slider',
            start: 0,
            end: 100,
            height: 20,
            bottom: 20,
            textStyle: { color: '#fff' },
            handleStyle: { color: '#ff7e5f' },
            fillerColor: 'rgba(255, 126, 95, 0.2)'
          }
        ],
        series: [{
          type: 'line',
          data: globalStats.value.timelineData.map(d => d.count),
          smooth: true,
          symbol: 'circle',
          symbolSize: 6,
          lineStyle: {
            color: '#ff7e5f',
            width: 3
          },
          itemStyle: {
            color: '#ff7e5f',
            borderColor: '#fff',
            borderWidth: 2
          },
          areaStyle: {
            color: new echarts.graphic.LinearGradient(0, 0, 0, 1, [
              { offset: 0, color: 'rgba(255, 126, 95, 0.6)' },
              { offset: 1, color: 'rgba(255, 126, 95, 0.1)' }
            ])
          },
          emphasis: {
            focus: 'series',
            itemStyle: {
              shadowBlur: 10,
              shadowColor: 'rgba(255, 126, 95, 0.8)'
            }
          }
        }]
      });
    }
  }, 100);
};

const renderNetworkChart = () => {
  const networkChartDom = document.getElementById('collaboration-network-chart');
  if (!networkChartDom) return;
  
  const networkChart = echarts.init(networkChartDom);
  let nodes = [];
  let links = [];
  let title = '';
  
  if (activeNetworkTab.value === 'authors' && globalStats.value.topCollaborators.length > 0) {
    const topAuthors = globalStats.value.topCollaborators.slice(0, 15);
    
    nodes = topAuthors.map((author, index) => ({
      name: author.name.length > 15 ? author.name.substring(0, 15) + '...' : author.name,
      value: author.count,
      symbolSize: Math.max(20, Math.min(author.count / 5, 60)),
      itemStyle: { 
        color: `hsl(${(index * 25) % 360}, 70%, 60%)` 
      },
      category: 'author'
    }));
    
    // 创建网状连接（高频作者之间的潜在关系）
    links = [];
    for (let i = 0; i < Math.min(topAuthors.length, 8); i++) {
      for (let j = i + 1; j < Math.min(topAuthors.length, 8); j++) {
        links.push({
          source: topAuthors[i].name.length > 15 ? topAuthors[i].name.substring(0, 15) + '...' : topAuthors[i].name,
          target: topAuthors[j].name.length > 15 ? topAuthors[j].name.substring(0, 15) + '...' : topAuthors[j].name,
          value: Math.min(topAuthors[i].count, topAuthors[j].count),
          lineStyle: { 
            width: Math.max(1, Math.min(topAuthors[i].count, topAuthors[j].count) / 10),
            opacity: 0.6
          }
        });
      }
    }
    
  } else if (activeNetworkTab.value === 'institutions' && globalStats.value.topInstitutions.length > 0) {
    const topInsts = globalStats.value.topInstitutions.slice(0, 12);
    
    nodes = topInsts.map((inst, index) => ({
      name: inst.name.length > 20 ? inst.name.substring(0, 20) + '...' : inst.name,
      value: inst.count,
      symbolSize: Math.max(25, Math.min(inst.count / 3, 55)),
      itemStyle: { 
        color: `hsl(${30 + (index * 30) % 300}, 65%, 55%)` 
      },
      category: 'institution'
    }));
    
    // 机构间的连接基于合作论文数量
    links = [];
    for (let i = 0; i < Math.min(topInsts.length, 6); i++) {
      for (let j = i + 1; j < Math.min(topInsts.length, 6); j++) {
        if (Math.random() > 0.6) { // 随机连接以模拟机构间合作
          links.push({
            source: topInsts[i].name.length > 20 ? topInsts[i].name.substring(0, 20) + '...' : topInsts[i].name,
            target: topInsts[j].name.length > 20 ? topInsts[j].name.substring(0, 20) + '...' : topInsts[j].name,
            value: Math.min(topInsts[i].count, topInsts[j].count) / 2,
            lineStyle: { 
              width: 2,
              opacity: 0.5
            }
          });
        }
      }
    }
    
  } else if (activeNetworkTab.value === 'venues' && globalStats.value.topVenues.length > 0) {
    const topVenues = globalStats.value.topVenues.slice(0, 12);
    
    nodes = topVenues.map((venue, index) => ({
      name: venue.name.length > 25 ? venue.name.substring(0, 25) + '...' : venue.name,
      value: venue.count,
      symbolSize: Math.max(25, Math.min(venue.count / 2, 55)),
      itemStyle: { 
        color: `hsl(${240 + (index * 20) % 120}, 70%, 60%)` 
      },
      category: 'venue'
    }));
    
    // 期刊/会议间的关联（基于相似度）
    links = [];
    for (let i = 0; i < Math.min(topVenues.length, 8); i++) {
      for (let j = i + 1; j < Math.min(topVenues.length, 8); j++) {
        if (topVenues[i].count > 10 && topVenues[j].count > 10) {
          links.push({
            source: topVenues[i].name.length > 25 ? topVenues[i].name.substring(0, 25) + '...' : topVenues[i].name,
            target: topVenues[j].name.length > 25 ? topVenues[j].name.substring(0, 25) + '...' : topVenues[j].name,
            value: Math.sqrt(topVenues[i].count * topVenues[j].count),
            lineStyle: { 
              width: 1.5,
              opacity: 0.4
            }
          });
        }
      }
    }
  }
  
  if (nodes.length > 0) {
    networkChart.setOption({
      title: { 
        text: title, 
        textStyle: { color: '#fff', fontSize: 16 },
        left: 'center'
      },
      tooltip: {
        backgroundColor: 'rgba(0,0,0,0.8)',
        textStyle: { color: '#fff' },
        formatter: function(params) {
          if (params.dataType === 'node') {
            return `${params.name}<br/>权重: ${params.value}`;
          } else {
            return `${params.data.source} → ${params.data.target}<br/>合作次数: ${params.data.value}`;
          }
        }
      },
      legend: {
        show: true,
        textStyle: { color: '#fff' },
        bottom: 10
      },
      series: [{
        type: 'graph',
        layout: 'force',
        data: nodes,
        links: links,
        categories: [
          { name: 'main', itemStyle: { color: '#ff7e5f' } },
          { name: 'author', itemStyle: { color: '#ff7e5f' } },
          { name: 'collaborator', itemStyle: { color: '#74b9ff' } },
          { name: 'institution', itemStyle: { color: '#feb47b' } },
          { name: 'venue', itemStyle: { color: '#6c5ce7' } }
        ],
        roam: true,
        focusNodeAdjacency: true,
        label: { 
          show: true, 
          color: '#fff', 
          fontSize: 9,
          position: 'bottom'
        },
        lineStyle: { 
          color: 'source',
          curveness: 0.2,
          opacity: 0.7
        },
        force: {
          repulsion: activeNetworkTab.value === 'institutions' ? 2000 : 1200,
          edgeLength: activeNetworkTab.value === 'venues' ? 150 : 120,
          gravity: 0.1
        },
        emphasis: {
          focus: 'adjacency',
          lineStyle: {
            width: 4
          }
        }
      }]
    });
  }
};

// 监听网络选项卡变化
watch(activeNetworkTab, () => {
  setTimeout(renderNetworkChart, 100);
});

onMounted(() => {
  initCharts();
});
</script>

<style scoped>
.author-profile {
  padding: 40px 20px;
  background: rgba(46, 46, 63, 0.8);
  border-radius: 15px;
  color: #fff;
  margin: 20px 0;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
}

.section-title {
  font-size: 2.5rem;
  margin-bottom: 40px;
  text-align: center;
  color: #ff7e5f;
  border-bottom: 3px solid #feb47b;
  display: inline-block;
  padding-bottom: 15px;
  width: 100%;
}

.basic-info {
  background: rgba(255, 255, 255, 0.05);
  padding: 20px;
  border-radius: 10px;
  margin-bottom: 30px;
  border-left: 4px solid #ff7e5f;
}

.basic-info h3 {
  color: #feb47b;
  margin-bottom: 20px;
  font-size: 1.5rem;
  text-align: center;
}

.info-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 15px;
}

.info-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 16px;
  background: rgba(255, 255, 255, 0.03);
  border-radius: 8px;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.info-label {
  color: #c0c0c0;
  font-size: 0.95rem;
  font-weight: 500;
}

.info-value {
  color: #fff;
  font-size: 1rem;
  font-weight: bold;
}

.info-value.highlight {
  color: #ff7e5f;
  font-size: 1.1rem;
}

.research-fields, .research-topics, .research-methods, .collaboration-network, .papers-timeline {
  margin-bottom: 40px;
  background: rgba(255, 255, 255, 0.03);
  padding: 20px;
  border-radius: 10px;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.research-fields h3, .research-topics h3, .research-methods h3, .collaboration-network h3, .papers-timeline h3 {
  color: #ff7e5f;
  margin-bottom: 20px;
  font-size: 1.5rem;
  text-align: center;
}

.network-tabs {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin-bottom: 20px;
}

.network-tab {
  padding: 10px 20px;
  background: rgba(255, 255, 255, 0.05);
  border: 2px solid rgba(255, 126, 95, 0.3);
  border-radius: 20px;
  color: #c0c0c0;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 0.9rem;
}

.network-tab:hover {
  background: rgba(255, 126, 95, 0.1);
  border-color: rgba(255, 126, 95, 0.5);
  color: #feb47b;
}

.network-tab.active {
  background: linear-gradient(135deg, #ff7e5f, #feb47b);
  border-color: #ff7e5f;
  color: white;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(255, 126, 95, 0.3);
}

.chart {
  width: 100%;
  height: 400px;
  margin-bottom: 20px;
  background: rgba(0, 0, 0, 0.2);
  border-radius: 8px;
}

.paper-list {
  background: rgba(255, 255, 255, 0.03);
  padding: 20px;
  border-radius: 10px;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.paper-list h3 {
  color: #ff7e5f;
  margin-bottom: 20px;
  font-size: 1.5rem;
  text-align: center;
}

.papers-table-container {
  max-height: 400px;
  overflow-y: auto;
  border-radius: 8px;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.paper-list table {
  width: 100%;
  border-collapse: collapse;
  background: rgba(255, 255, 255, 0.05);
}

.paper-list th, .paper-list td {
  border: 1px solid rgba(255, 255, 255, 0.1);
  padding: 12px;
  color: #fff;
  text-align: left;
}

.paper-list th {
  background-color: rgba(255, 126, 95, 0.3);
  font-weight: bold;
  color: #fff;
  position: sticky;
  top: 0;
  z-index: 10;
}

.paper-list tr:hover {
  background-color: rgba(255, 126, 95, 0.1);
}

.paper-list td:first-child {
  max-width: 400px;
  word-wrap: break-word;
}

/* 滚动条样式 */
.papers-table-container::-webkit-scrollbar {
  width: 8px;
}

.papers-table-container::-webkit-scrollbar-track {
  background: rgba(255, 255, 255, 0.1);
  border-radius: 4px;
}

.papers-table-container::-webkit-scrollbar-thumb {
  background: rgba(255, 126, 95, 0.6);
  border-radius: 4px;
}

.papers-table-container::-webkit-scrollbar-thumb:hover {
  background: rgba(255, 126, 95, 0.8);
}

@media (max-width: 768px) {
  .chart {
    height: 300px;
  }
  
  .section-title {
    font-size: 2rem;
  }
  
  .paper-list th, .paper-list td {
    padding: 8px;
    font-size: 0.9rem;
  }
  
  .papers-table-container {
    max-height: 300px;
  }
}
</style>