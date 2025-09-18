<template>
  <div>
    <!-- 悬浮球 -->
    <div 
      v-if="!isExpanded" 
      class="floating-ball"
      @click="toggleExpand"
    >
      AI
    </div>

    <!-- 展开的AI助手界面 -->
    <div v-if="isExpanded" class="ai-container">
      <div class="ai-header">
        <span>AI助手</span>
        <i class="el-icon-close" @click="toggleExpand"></i>
      </div>
      
      <div class="chat-container">
        <div 
          v-for="(message, index) in messages" 
          :key="index"
          :class="['message', message.type]"
        >
          <div class="message-content">
            <div v-if="message.type === 'received' && message.content.type === 'chart-list'">
              <p>请选择需要分析的图表：</p>
              <el-checkbox-group v-model="selectedCharts" @change="handleChartSelection">
                <div v-for="chart in message.content.charts" :key="chart.id" class="chart-checkbox">
                  <el-checkbox :label="chart.id">
                    {{ chart.title }}
                  </el-checkbox>
                </div>
              </el-checkbox-group>
            </div>
            <div v-else-if="message.type === 'received' && message.content.type === 'location-result'">
              <el-table :data="message.content.results" style="width: 100%">
                <el-table-column prop="title" label="图表标题"></el-table-column>
                <el-table-column prop="location" label="位置"></el-table-column>
                <el-table-column label="操作">
                  <template slot-scope="scope">
                    <el-button 
                      size="mini" 
                      @click="goToChart(scope.row.path)"
                    >
                      查看
                    </el-button>
                  </template>
                </el-table-column>
              </el-table>
            </div>
            <div v-else>
              {{ message.content }}
            </div>
          </div>
        </div>
      </div>
      
      <!-- 显示已选择的图表 -->
      <div v-if="selectedChartTitles.length > 0" class="selected-charts">
        <div class="selected-charts-header">已选择的图表：</div>
        <div class="selected-charts-list">
          <el-tag 
            v-for="(title, index) in selectedChartTitles" 
            :key="index" 
            closable
            @close="removeSelectedChart(title)"
            size="small"
            type="primary"
            style="margin: 2px;"
          >
            {{ title }}
          </el-tag>
        </div>
      </div>
      
      <div class="input-container">
        <el-input
          type="textarea"
          :rows="3"
          placeholder="请输入问题..."
          v-model="inputMessage">
        </el-input>
        <div style="margin-top: 10px;">
          <el-button 
            type="primary" 
            @click="sendMessage"
            style="float: right;"
          >
            发送
          </el-button>
          <el-button 
            @click="requestDataAnalysis"
          >
            数据分析
          </el-button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'FloatingAI',
  data() {
    return {
      isExpanded: false,
      inputMessage: '',
      selectedCharts: [],
      selectedChartTitles: [],
      chartList: [],
      messages: [
        { 
          type: 'received', 
          content: '您好，我是AI助手，有什么我可以帮您的吗？' 
        }
      ]
    }
  },
  methods: {
    toggleExpand() {
      this.isExpanded = !this.isExpanded
    },
    sendMessage() {
      if (!this.inputMessage.trim()) return
      
      // 添加用户消息
      this.messages.push({
        type: 'sent',
        content: this.inputMessage
      })
      
      // 处理特定查询
      const userMessage = this.inputMessage.toLowerCase()
      this.inputMessage = ''
      
      // 检查是否是位置查询
      if (userMessage.includes('在哪') || userMessage.includes('在哪里') || userMessage.includes('位置')) {
        this.handleLocationQuery(userMessage)
        return
      }
      
      // 普通回复
      setTimeout(() => {
        let reply = '我收到了您的消息："'+ this.inputMessage + '"。作为AI助手，我可以帮助您解答问题、分析数据等。'
        
        if (userMessage.includes('你好') || userMessage.includes('您好')) {
          reply = '您好！很高兴为您服务。我可以帮您解答各种问题。'
        } else if (userMessage.includes('数据')) {
          reply = '关于数据分析，我可以帮您分析各种类型的数据。您可以上传JSON数据让我帮您分析。'
        } else if (userMessage.includes('帮助')) {
          reply = '我是AI助手，可以帮助您解答问题、分析数据等。您可以问我任何问题！'
        }
        
        this.messages.push({
          type: 'received',
          content: reply
        })
      }, 500)
    },
    requestDataAnalysis() {
      // 发送数据分析请求
      this.messages.push({
        type: 'sent',
        content: '数据分析'
      })
      
      // 返回可选择的图表列表
      setTimeout(() => {
        this.chartList = [
          { id: 'page1-table1', title: '页面1-产品信息表', page: '页面1' },
          { id: 'page1-table2', title: '页面1-员工信息表', page: '页面1' },
          { id: 'page1-table3', title: '页面1-订单信息表', page: '页面1' },
          { id: 'page2-chart1', title: '页面2-月度销售额', page: '页面2' },
          { id: 'page2-chart2', title: '页面2-部门人数统计', page: '页面2' },
          { id: 'page2-chart3', title: '页面2-产品类别销量', page: '页面2' },
          { id: 'page3-chart1', title: '页面3-网站访问量趋势', page: '页面3' },
          { id: 'page3-chart2', title: '页面3-用户活跃度', page: '页面3' },
          { id: 'page3-chart3', title: '页面3-收入增长趋势', page: '页面3' }
        ];
        
        const chartListContent = {
          type: 'chart-list',
          charts: this.chartList
        }
        
        this.messages.push({
          type: 'received',
          content: chartListContent
        })
      }, 500)
    },
    handleChartSelection() {
      // 更新已选择的图表标题
      this.selectedChartTitles = this.selectedCharts.map(chartId => {
        const chart = this.chartList.find(c => c.id === chartId);
        return chart ? chart.title : chartId;
      });
    },
    removeSelectedChart(title) {
      // 从已选择列表中移除图表
      const chart = this.chartList.find(c => c.title === title);
      if (chart) {
        const index = this.selectedCharts.indexOf(chart.id);
        if (index > -1) {
          this.selectedCharts.splice(index, 1);
        }
      }
      
      // 更新已选择的图表标题
      const titleIndex = this.selectedChartTitles.indexOf(title);
      if (titleIndex > -1) {
        this.selectedChartTitles.splice(titleIndex, 1);
      }
    },
    handleLocationQuery(query) {
      // 处理位置查询
      const charts = [
        { title: '产品信息表', location: '页面1', path: '/page1' },
        { title: '员工信息表', location: '页面1', path: '/page1' },
        { title: '订单信息表', location: '页面1', path: '/page1' },
        { title: '月度销售额', location: '页面2', path: '/page2' },
        { title: '部门人数统计', location: '页面2', path: '/page2' },
        { title: '产品类别销量', location: '页面2', path: '/page2' },
        { title: '网站访问量趋势', location: '页面3', path: '/page3' },
        { title: '用户活跃度', location: '页面3', path: '/page3' },
        { title: '收入增长趋势', location: '页面3', path: '/page3' }
      ]
    },
    goToChart(path) {
      // 跳转到指定页面
      this.$router.push(path)
      this.toggleExpand()
    }
  }
}
</script>

<style scoped>
.floating-ball {
  position: fixed;
  bottom: 50px;
  right: 50px;
  width: 60px;
  height: 60px;
  background-color: #409EFF;
  border-radius: 50%;
  display: flex;
  justify-content: center;
  align-items: center;
  color: white;
  font-size: 20px;
  font-weight: bold;
  cursor: pointer;
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.3);
  z-index: 1000;
}

.ai-container {
  position: fixed;
  bottom: 50px;
  right: 50px;
  width: 400px;
  height: 550px;
  background-color: white;
  border-radius: 10px;
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.3);
  display: flex;
  flex-direction: column;
  z-index: 1000;
}

.ai-header {
  height: 50px;
  background-color: #409EFF;
  color: white;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 20px;
  border-top-left-radius: 10px;
  border-top-right-radius: 10px;
}

.ai-header .el-icon-close {
  cursor: pointer;
  font-size: 20px;
}

.chat-container {
  flex: 1;
  padding: 15px;
  overflow-y: auto;
}

.message {
  margin-bottom: 15px;
}

.message.sent {
  text-align: right;
}

.message.received {
  text-align: left;
}

.message-content {
  display: inline-block;
  padding: 10px;
  border-radius: 5px;
  max-width: 80%;
}

.message.sent .message-content {
  background-color: #409EFF;
  color: white;
}

.message.received .message-content {
  background-color: #f0f0f0;
  color: #333;
}

.chart-checkbox {
  margin: 5px 0;
}

.selected-charts {
  border-top: 1px solid #eee;
  padding: 10px 15px 0 15px;
  background-color: #f9f9f9;
}

.selected-charts-header {
  font-size: 14px;
  color: #666;
  margin-bottom: 5px;
}

.input-container {
  padding: 15px;
  border-top: 1px solid #eee;
}
</style>