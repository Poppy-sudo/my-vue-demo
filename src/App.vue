<template>
  <div :class="['app-container', { 'dark-theme': isDark }]">
    <!-- 登录/注册界面 -->
    <div v-if="!isLoggedIn" class="auth-container">
      <div class="auth-card glass-card">
        <h1>📝 超级待办</h1>
        <p class="auth-subtitle">登录以同步你的数据</p>
        
        <div class="auth-tabs">
          <button :class="['auth-tab', { active: authMode === 'login' }]" @click="authMode = 'login'">登录</button>
          <button :class="['auth-tab', { active: authMode === 'register' }]" @click="authMode = 'register'">注册</button>
        </div>

        <div v-if="authMode === 'login'">
          <el-input v-model="loginEmail" placeholder="邮箱" class="auth-input" />
          <el-input v-model="loginPassword" type="password" placeholder="密码" class="auth-input" @keyup.enter="login" />
          <el-button type="primary" class="auth-btn" @click="login">登录</el-button>
        </div>

        <div v-else>
          <el-input v-model="registerEmail" placeholder="邮箱" class="auth-input" />
          <el-input v-model="registerUsername" placeholder="用户名" class="auth-input" />
          <el-input v-model="registerPassword" type="password" placeholder="密码" class="auth-input" @keyup.enter="register" />
          <el-button type="primary" class="auth-btn" @click="register">注册</el-button>
        </div>

        <p class="auth-error" v-if="authError">{{ authError }}</p>
      </div>
    </div>

    <!-- 主应用界面 -->
    <div v-else>
      <!-- 顶部导航栏 -->
      <header class="app-header">
        <div class="header-bg-shapes">
          <div class="shape shape-1"></div>
          <div class="shape shape-2"></div>
          <div class="shape shape-3"></div>
        </div>
        <div class="header-content">
          <div class="header-top-row">
            <div class="logo-area">
              <el-icon :size="32"><List /></el-icon>
              <h1 class="app-title">超级待办事项</h1>
            </div>
            <div class="header-actions">
              <span class="user-email">{{ userEmail }}</span>
              <el-tooltip :content="voiceEnabled ? '关闭语音播报' : '开启语音播报'" placement="bottom">
                <button class="icon-btn" @click="toggleVoice">
                  <el-icon :size="20"><component :is="voiceEnabled ? 'Microphone' : 'Mute'" /></el-icon>
                </button>
              </el-tooltip>
              <el-tooltip content="导入/导出数据" placement="bottom">
                <button class="icon-btn" @click="showDataMenu = !showDataMenu">
                  <el-icon :size="20"><FolderOpened /></el-icon>
                </button>
              </el-tooltip>
              <div v-if="showDataMenu" class="data-dropdown glass-card">
                <button class="dropdown-item" @click="exportData">📤 导出 JSON</button>
                <label class="dropdown-item import-label">📥 导入 JSON
                  <input type="file" accept=".json" @change="importData" style="display:none" ref="fileInput" />
                </label>
              </div>
              <el-tooltip :content="isDark ? '切换到亮色主题' : '切换到暗色主题'" placement="bottom">
                <button class="icon-btn theme-btn" @click="toggleTheme">
                  <el-icon :size="20"><component :is="isDark ? 'Sunny' : 'Moon'" /></el-icon>
                </button>
              </el-tooltip>
              <el-tooltip content="退出登录" placement="bottom">
                <button class="icon-btn" @click="logout" style="background:rgba(239,68,68,0.3);">
                  <el-icon :size="20"><SwitchButton /></el-icon>
                </button>
              </el-tooltip>
            </div>
          </div>
          <p class="app-subtitle">高效管理你的每一天</p>
        </div>
      </header>

      <main class="main-content">
        <!-- 统计卡片 -->
        <div class="stats-dashboard">
          <div class="stat-card glass-card total">
            <div class="stat-icon-wrap"><el-icon :size="24"><Document /></el-icon></div>
            <div class="stat-body">
              <span class="stat-num">{{ todos.length }}</span>
              <span class="stat-label">总事项</span>
            </div>
          </div>
          <div class="stat-card glass-card done">
            <div class="stat-icon-wrap"><el-icon :size="24"><CircleCheckFilled /></el-icon></div>
            <div class="stat-body">
              <span class="stat-num">{{ completedCount }}</span>
              <span class="stat-label">已完成</span>
            </div>
          </div>
          <div class="stat-card glass-card pending">
            <div class="stat-icon-wrap"><el-icon :size="24"><Clock /></el-icon></div>
            <div class="stat-body">
              <span class="stat-num">{{ pendingCount }}</span>
              <span class="stat-label">进行中</span>
            </div>
          </div>
          <div class="stat-card glass-card time-card">
            <div class="stat-icon-wrap"><el-icon :size="24"><Timer /></el-icon></div>
            <div class="stat-body">
              <span class="stat-num">{{ totalTimeHours }}</span>
              <span class="stat-label">总计时(h)</span>
            </div>
          </div>
        </div>

        <!-- 筛选区域 -->
        <div class="filter-section glass-card">
          <div class="filter-row">
            <div class="category-tabs">
              <span v-for="cat in categories" :key="cat.value"
                :class="['tab-item', { active: activeCategory === cat.value }]"
                @click="activeCategory = cat.value">{{ cat.label }}</span>
            </div>
          </div>
          <div class="filter-row filter-row-bottom">
            <el-input v-model="searchKeyword" placeholder="搜索待办事项..." clearable :prefix-icon="Search" class="search-input" />
            <div class="priority-filters">
              <el-button v-for="p in priorityFilters" :key="p.value"
                :type="activePriority === p.value ? p.btnType : ''"
                :class="['priority-btn', { active: activePriority === p.value }]"
                size="default" round @click="activePriority = p.value">{{ p.label }}</el-button>
            </div>
            <el-select v-model="sortType" placeholder="排序方式" class="sort-select" size="default">
              <el-option label="创建时间（最新优先）" value="time-desc" />
              <el-option label="创建时间（最旧优先）" value="time-asc" />
              <el-option label="截止日期（最近优先）" value="deadline-asc" />
              <el-option label="截止日期（最远优先）" value="deadline-desc" />
              <el-option label="优先级（高→低）" value="priority-desc" />
              <el-option label="优先级（低→高）" value="priority-asc" />
            </el-select>
          </div>
          <div class="batch-actions" v-if="todos.length > 0">
            <el-checkbox v-model="selectAll" :indeterminate="isIndeterminate" @change="handleSelectAll">全选</el-checkbox>
            <span class="selected-count" v-if="selectedIds.length > 0">已选 {{ selectedIds.length }} 项</span>
            <el-button type="success" size="small" :disabled="selectedIds.length === 0" @click="batchComplete">
              <el-icon><CircleCheck /></el-icon>批量完成
            </el-button>
            <el-button type="danger" size="small" :disabled="selectedIds.length === 0" @click="batchDelete">
              <el-icon><Delete /></el-icon>批量删除
            </el-button>
            <el-button type="warning" size="small" :disabled="completedCount === 0" @click="clearCompleted">
              <el-icon><DeleteFilled /></el-icon>清除已完成
            </el-button>
          </div>
        </div>

        <!-- 待办列表 -->
        <div class="todo-list-area glass-card">
          <div class="add-todo-form">
            <el-input v-model="newTodoContent" placeholder="输入新的待办事项..." size="large" class="add-input" @keyup.enter="addTodo">
              <template #prepend>
                <el-select v-model="newTodoCategory" placeholder="分类" style="width:100px">
                  <el-option v-for="cat in categories.slice(1)" :key="cat.value" :label="cat.label" :value="cat.value" />
                </el-select>
              </template>
              <template #append>
                <el-select v-model="newTodoPriority" placeholder="优先级" style="width:100px">
                  <el-option label="高" value="high" />
                  <el-option label="中" value="medium" />
                  <el-option label="低" value="low" />
                </el-select>
              </template>
            </el-input>
            <div class="add-row">
              <el-date-picker v-model="newTodoDeadline" type="date" placeholder="截止日期（可选）"
                format="YYYY-MM-DD" value-format="YYYY-MM-DD" class="deadline-picker" />
              <el-button type="primary" size="large" class="add-btn" @click="addTodo">
                <el-icon><Plus /></el-icon>添加
              </el-button>
            </div>
          </div>

          <div v-if="filteredTodos.length === 0" class="empty-state">
            <el-icon :size="64"><FolderOpened /></el-icon>
            <p>暂无待办事项，添加一条吧~</p>
          </div>

          <TransitionGroup name="todo-list" tag="div" class="todo-items">
            <div v-for="todo in filteredTodos" :key="todo.id"
              :class="['todo-item glass-item', {
                completed: todo.completed,
                'timer-running': todo.timerStatus === 'running',
                'timer-paused': todo.timerStatus === 'paused',
              }]">
              <div class="todo-left">
                <el-checkbox :model-value="selectedIds.includes(todo.id)" @change="toggleSelect(todo.id)" />
                <el-checkbox :model-value="todo.completed" @change="toggleComplete(todo.id)" class="complete-checkbox" />
                <span :class="['priority-dot', 'priority-' + todo.priority]"></span>
              </div>
              <div class="todo-center" @dblclick="startEdit(todo)">
                <template v-if="editingId === todo.id">
                  <el-input v-model="editingContent" size="default" class="edit-input"
                    @keyup.enter="saveEdit(todo)" @blur="saveEdit(todo)" ref="editInputRef" />
                </template>
                <template v-else>
                  <span :class="['todo-content', { 'text-done': todo.completed }]">{{ todo.content }}</span>
                  <div class="todo-meta">
                    <el-tag :type="categoryTagType(todo.category)" size="small" effect="plain" class="category-tag">
                      {{ categoryLabel(todo.category) }}
                    </el-tag>
                    <span v-if="todo.deadline" :class="['deadline-text', { overdue: isOverdue(todo) }]">
                      <el-icon :size="14"><Calendar /></el-icon> {{ todo.deadline }}
                      <span v-if="isOverdue(todo)" class="overdue-badge">逾期</span>
                    </span>
                    <span v-if="todo.timerStatus === 'stopped' && todo.totalSeconds > 0" class="timer-display timer-stopped">
                      ✅ 已用时 {{ formatSeconds(todo.totalSeconds) }}
                    </span>
                    <span v-else-if="todo.timerStatus === 'running'" class="timer-display timer-running-text">
                      <span class="timer-blink"></span>⏳ 计时中 {{ formatSeconds(todo.currentSeconds) }}
                    </span>
                    <span v-else-if="todo.timerStatus === 'paused'" class="timer-display timer-paused-text">
                      ⏸️ 已暂停 {{ formatSeconds(todo.currentSeconds) }}
                    </span>
                  </div>
                </template>
              </div>
              <div class="todo-timer-controls">
                <el-tooltip content="开始计时 (25分钟)" placement="top" v-if="todo.timerStatus === 'idle' || todo.timerStatus === 'stopped'">
                  <button class="timer-btn timer-start" @click="startTimer(todo)">
                    <el-icon :size="16"><VideoPlay /></el-icon>
                  </button>
                </el-tooltip>
                <template v-if="todo.timerStatus === 'running'">
                  <el-tooltip content="暂停计时" placement="top">
                    <button class="timer-btn timer-pause" @click="pauseTimer(todo)">
                      <el-icon :size="16"><VideoPause /></el-icon>
                    </button>
                  </el-tooltip>
                  <el-tooltip content="停止计时" placement="top">
                    <button class="timer-btn timer-stop" @click="stopTimer(todo)">
                      <el-icon :size="16"><CloseBold /></el-icon>
                    </button>
                  </el-tooltip>
                </template>
                <template v-if="todo.timerStatus === 'paused'">
                  <el-tooltip content="继续计时" placement="top">
                    <button class="timer-btn timer-resume" @click="resumeTimer(todo)">
                      <el-icon :size="16"><VideoPlay /></el-icon>
                    </button>
                  </el-tooltip>
                  <el-tooltip content="停止计时" placement="top">
                    <button class="timer-btn timer-stop" @click="stopTimer(todo)">
                      <el-icon :size="16"><CloseBold /></el-icon>
                    </button>
                  </el-tooltip>
                </template>
              </div>
              <div class="todo-right">
                <el-tooltip content="编辑" placement="top">
                  <el-button type="primary" link :icon="Edit" @click="startEdit(todo)" />
                </el-tooltip>
                <el-tooltip content="删除" placement="top">
                  <el-button type="danger" link :icon="Delete" @click="deleteTodo(todo.id)" />
                </el-tooltip>
              </div>
            </div>
          </TransitionGroup>
        </div>
      </main>
    </div>
  </div>
</template>

<script>
/* eslint-disable */
import {
  Search, Plus, Edit, Delete, Calendar, List, Document,
  CircleCheckFilled, Clock, CircleCheck, DeleteFilled,
  FolderOpened, Timer, Sunny, Moon, Microphone, Mute,
  VideoPlay, VideoPause, CloseBold, SwitchButton,
} from '@element-plus/icons-vue'
import { createClient } from '@supabase/supabase-js'

// ========== Supabase 配置 ==========
const supabaseUrl = 'https://rdvnanaqhskclgfbwoxn.supabase.co'
const supabaseKey = 'sb_publishable_tZowF6IO9dZFeBC5gy5UEQ_70yUS0oX'
const supabase = createClient(supabaseUrl, supabaseKey)

export default {
  name: 'App',
  setup() {
    return {
      Search, Plus, Edit, Delete, Calendar, List, Document,
      CircleCheckFilled, Clock, CircleCheck, DeleteFilled,
      FolderOpened, Timer, Sunny, Moon, Microphone, Mute,
      VideoPlay, VideoPause, CloseBold, SwitchButton,
    }
  },
  data() {
    return {
      // ===== 登录状态 =====
      isLoggedIn: false,
      userEmail: '',
      userId: null,
      authMode: 'login',
      loginEmail: '',
      loginPassword: '',
      registerEmail: '',
      registerUsername: '',
      registerPassword: '',
      authError: '',

      // ===== 待办数据 =====
      todos: [],
      newTodoContent: '',
      newTodoCategory: 'work',
      newTodoPriority: 'medium',
      newTodoDeadline: null,
      activeCategory: 'all',
      activePriority: 'all',
      searchKeyword: '',
      sortType: 'time-desc',
      editingId: null,
      editingContent: '',
      selectedIds: [],
      selectAll: false,
      categories: [
        { value: 'all', label: '全部' },
        { value: 'work', label: '工作' },
        { value: 'study', label: '学习' },
        { value: 'life', label: '生活' },
        { value: 'sport', label: '运动' },
        { value: 'entertainment', label: '娱乐' },
      ],
      priorityFilters: [
        { value: 'all', label: '全部', btnType: '' },
        { value: 'high', label: '高优先级', btnType: 'danger' },
        { value: 'medium', label: '中优先级', btnType: 'warning' },
        { value: 'low', label: '低优先级', btnType: 'primary' },
      ],
      nextId: 1,
      isDark: false,
      voiceEnabled: true,
      showDataMenu: false,
      fileInput: null,
      loading: false,
    }
  },
  computed: {
    completedCount() { return this.todos.filter(t => t.completed).length },
    pendingCount() { return this.todos.filter(t => !t.completed).length },
    totalTimeHours() {
      const totalSec = this.todos.reduce((sum, t) => sum + (t.totalSeconds || 0), 0)
      return (totalSec / 3600).toFixed(1)
    },
    todayNewCount() {
      const today = new Date().toISOString().split('T')[0]
      return this.todos.filter(t => t.created_at && t.created_at.startsWith(today)).length
    },
    todayDoneCount() {
      const today = new Date().toISOString().split('T')[0]
      return this.todos.filter(t => t.completed && t.completed_at && t.completed_at.startsWith(today)).length
    },
    isIndeterminate() {
      return this.selectedIds.length > 0 && this.selectedIds.length < this.filteredTodos.length
    },
    filteredTodos() {
      let list = [...this.todos]
      if (this.activeCategory !== 'all') list = list.filter(t => t.category === this.activeCategory)
      if (this.activePriority !== 'all') list = list.filter(t => t.priority === this.activePriority)
      if (this.searchKeyword.trim()) {
        const kw = this.searchKeyword.trim().toLowerCase()
        list = list.filter(t => t.content.toLowerCase().includes(kw))
      }
      const pw = { high: 3, medium: 2, low: 1 }
      list.sort((a, b) => {
        switch (this.sortType) {
          case 'time-desc': return new Date(b.created_at) - new Date(a.created_at)
          case 'time-asc': return new Date(a.created_at) - new Date(b.created_at)
          case 'deadline-asc': return this.compareDeadline(a.deadline, b.deadline, true)
          case 'deadline-desc': return this.compareDeadline(b.deadline, a.deadline, true)
          case 'priority-desc': return pw[b.priority] - pw[a.priority]
          case 'priority-asc': return pw[a.priority] - pw[b.priority]
          default: return 0
        }
      })
      return list
    }
  },
  watch: {
    isDark: {
      immediate: true,
      handler(val) {
        document.documentElement.setAttribute('data-theme', val ? 'dark' : 'light')
      }
    }
  },
  methods: {
    // ========== 认证方法 ==========
    async login() {
      if (!this.loginEmail || !this.loginPassword) {
        this.authError = '请填写邮箱和密码'
        return
      }
      this.loading = true
      this.authError = ''
      try {
        const { data, error } = await supabase.auth.signInWithPassword({
          email: this.loginEmail,
          password: this.loginPassword,
        })
        if (error) throw error
        this.userEmail = data.user.email
        this.userId = data.user.id
        this.isLoggedIn = true
        this.authError = ''
        this.loadTodos()
        this.$message.success('登录成功！')
      } catch (err) {
        this.authError = err.message || '登录失败'
        this.$message.error(this.authError)
      }
      this.loading = false
    },
    async register() {
      if (!this.registerEmail || !this.registerPassword || !this.registerUsername) {
        this.authError = '请填写完整信息'
        return
      }
      this.loading = true
      this.authError = ''
      try {
        const { data, error } = await supabase.auth.signUp({
          email: this.registerEmail,
          password: this.registerPassword,
          options: {
            data: { username: this.registerUsername }
          }
        })
        if (error) throw error
        this.authError = '注册成功！请登录'
        this.$message.success('注册成功！请登录')
        this.authMode = 'login'
        this.loginEmail = this.registerEmail
        this.loginPassword = this.registerPassword
        this.registerEmail = ''
        this.registerUsername = ''
        this.registerPassword = ''
      } catch (err) {
        this.authError = err.message || '注册失败'
        this.$message.error(this.authError)
      }
      this.loading = false
    },
    async logout() {
      await supabase.auth.signOut()
      this.isLoggedIn = false
      this.userEmail = ''
      this.userId = null
      this.todos = []
      this.$message.success('已退出登录')
    },

    // ========== 加载待办 ==========
    async loadTodos() {
      if (!this.userId) return
      this.loading = true
      try {
        const { data, error } = await supabase
          .from('todos')
          .select('*')
          .eq('user_id', this.userId)
          .order('created_at', { ascending: false })
        if (error) throw error
        this.todos = data.map(t => ({
          ...t,
          timerStatus: t.timer_status || 'idle',
          currentSeconds: t.current_seconds || 1500,
          totalSeconds: t.total_seconds || 0,
        }))
        this.nextId = Math.max(0, ...this.todos.map(t => t.id)) + 1
      } catch (err) {
        this.$message.error('加载数据失败: ' + err.message)
      }
      this.loading = false
    },

    // ========== 待办 CRUD ==========
    async addTodo() {
      const content = this.newTodoContent.trim()
      if (!content) { this.$message.warning('请输入待办事项内容'); return }
      const newTodo = {
        user_id: this.userId,
        content,
        category: this.newTodoCategory,
        priority: this.newTodoPriority,
        deadline: this.newTodoDeadline || null,
        completed: false,
        timer_status: 'idle',
        current_seconds: 1500,
        total_seconds: 0,
      }
      try {
        const { data, error } = await supabase.from('todos').insert([newTodo]).select()
        if (error) throw error
        this.todos.unshift({
          ...data[0],
          timerStatus: 'idle',
          currentSeconds: 1500,
          totalSeconds: 0,
        })
        this.newTodoContent = ''
        this.newTodoDeadline = null
        this.speak('添加成功')
        this.$message.success('添加成功！')
      } catch (err) {
        this.$message.error('添加失败: ' + err.message)
      }
    },
    async deleteTodo(id) {
      const todo = this.todos.find(t => t.id === id)
      if (!todo) return
      this.$confirm(`确定要删除「${todo.content}」吗？`, '删除确认', {
        confirmButtonText: '确定', cancelButtonText: '取消', type: 'warning',
      }).then(async () => {
        try {
          const { error } = await supabase.from('todos').delete().eq('id', id)
          if (error) throw error
          this.todos = this.todos.filter(t => t.id !== id)
          this.selectedIds = this.selectedIds.filter(sid => sid !== id)
          this.$message.success('删除成功！')
        } catch (err) {
          this.$message.error('删除失败: ' + err.message)
        }
      }).catch(() => {})
    },
    async toggleComplete(id) {
      const todo = this.todos.find(t => t.id === id)
      if (!todo) return
      const newCompleted = !todo.completed
      const updateData = { completed: newCompleted }
      if (newCompleted) {
        updateData.completed_at = new Date().toISOString()
        if (todo.timerStatus === 'running' || todo.timerStatus === 'paused') {
          this.stopTimer(todo)
        }
        this.speak('太棒了，完成了一项任务！')
      } else {
        updateData.completed_at = null
      }
      try {
        const { error } = await supabase.from('todos').update(updateData).eq('id', id)
        if (error) throw error
        todo.completed = newCompleted
        todo.completed_at = updateData.completed_at
        this.$message.success(newCompleted ? '已完成！' : '已撤销完成')
      } catch (err) {
        this.$message.error('操作失败: ' + err.message)
      }
    },
    async saveEdit(todo) {
      if (this.editingId === null) return
      const newContent = this.editingContent.trim()
      if (newContent && newContent !== todo.content) {
        try {
          const { error } = await supabase.from('todos').update({ content: newContent }).eq('id', todo.id)
          if (error) throw error
          todo.content = newContent
          this.$message.success('修改成功！')
        } catch (err) {
          this.$message.error('修改失败: ' + err.message)
        }
      }
      this.editingId = null
      this.editingContent = ''
    },

    // ========== 计时器方法 ==========
    startTimer(todo) {
      if (todo.completed) { this.$message.warning('已完成的事项无法计时'); return }
      todo.timerStatus = 'running'
      if (todo.currentSeconds <= 0) todo.currentSeconds = 1500
      this._runTimer(todo)
      this.speak('计时开始，25分钟倒计时')
      this._updateTimerInDB(todo)
    },
    _runTimer(todo) {
      this._clearTimer(todo)
      todo._interval = setInterval(() => {
        if (todo.timerStatus !== 'running') { this._clearTimer(todo); return }
        if (todo.currentSeconds > 0) todo.currentSeconds--
        else todo.currentSeconds++
        if (todo.currentSeconds === 0 && todo.timerStatus === 'running') {
          this.speak('25分钟倒计时结束，请继续加油！')
        }
        // 每10秒保存一次计时状态到数据库
        if (todo.currentSeconds % 10 === 0) {
          this._updateTimerInDB(todo)
        }
      }, 1000)
    },
    pauseTimer(todo) {
      todo.timerStatus = 'paused'
      this._clearTimer(todo)
      this._updateTimerInDB(todo)
    },
    resumeTimer(todo) {
      todo.timerStatus = 'running'
      this._runTimer(todo)
      this._updateTimerInDB(todo)
    },
    stopTimer(todo) {
      const elapsed = 1500 - todo.currentSeconds
      if (elapsed > 0) todo.totalSeconds = (todo.totalSeconds || 0) + elapsed
      if (todo.currentSeconds <= 0) todo.totalSeconds = (todo.totalSeconds || 0) + 1500 + Math.abs(todo.currentSeconds)
      todo.timerStatus = 'stopped'
      todo.currentSeconds = 1500
      this._clearTimer(todo)
      this._updateTimerInDB(todo)
      this.speak(`计时结束，总用时 ${this.formatSeconds(todo.totalSeconds)}`)
      this.$message.success(`计时结束，总用时 ${this.formatSeconds(todo.totalSeconds)}`)
    },
    _clearTimer(todo) {
      if (todo._interval) {
        clearInterval(todo._interval)
        todo._interval = null
      }
    },
    async _updateTimerInDB(todo) {
      try {
        await supabase.from('todos').update({
          timer_status: todo.timerStatus,
          current_seconds: todo.currentSeconds,
          total_seconds: todo.totalSeconds,
        }).eq('id', todo.id)
      } catch (err) {
        // 静默失败，不打断用户操作
      }
    },

    // ========== 批量操作 ==========
    async batchComplete() {
      const ids = this.selectedIds
      this.todos.forEach(t => {
        if (ids.includes(t.id)) {
          t.completed = true
          t.completed_at = t.completed_at || new Date().toISOString()
          if (t.timerStatus === 'running' || t.timerStatus === 'paused') this.stopTimer(t)
        }
      })
      try {
        await supabase.from('todos').update({ completed: true, completed_at: new Date().toISOString() }).in('id', ids)
        this.$message.success(`已将 ${ids.length} 项标记为完成`)
        this.clearSelection()
      } catch (err) {
        this.$message.error('批量完成失败: ' + err.message)
      }
    },
    async batchDelete() {
      const ids = this.selectedIds
      this.$confirm(`确定要删除选中的 ${ids.length} 项吗？`, '批量删除', {
        confirmButtonText: '确定', cancelButtonText: '取消', type: 'warning',
      }).then(async () => {
        try {
          await supabase.from('todos').delete().in('id', ids)
          this.todos = this.todos.filter(t => !ids.includes(t.id))
          this.$message.success('批量删除成功！')
          this.clearSelection()
        } catch (err) {
          this.$message.error('批量删除失败: ' + err.message)
        }
      }).catch(() => {})
    },
    async clearCompleted() {
      const completedTodos = this.todos.filter(t => t.completed)
      if (completedTodos.length === 0) { this.$message.info('没有已完成的事项'); return }
      this.$confirm(`确定要清除所有已完成的事项（共 ${completedTodos.length} 项）吗？`, '清除已完成', {
        confirmButtonText: '确定', cancelButtonText: '取消', type: 'warning',
      }).then(async () => {
        try {
          const ids = completedTodos.map(t => t.id)
          await supabase.from('todos').delete().in('id', ids)
          this.todos = this.todos.filter(t => !t.completed)
          this.$message.success(`已清除 ${ids.length} 项已完成事项`)
        } catch (err) {
          this.$message.error('清除失败: ' + err.message)
        }
      }).catch(() => {})
    },

    // ========== 其他方法 ==========
    formatSeconds(totalSec) {
      const sec = Math.abs(totalSec)
      const m = Math.floor(sec / 60)
      const s = sec % 60
      return `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`
    },
    speak(text) {
      if (!this.voiceEnabled || !window.speechSynthesis) return
      const utterance = new SpeechSynthesisUtterance(text)
      utterance.lang = 'zh-CN'
      utterance.rate = 1.0
      window.speechSynthesis.cancel()
      window.speechSynthesis.speak(utterance)
    },
    toggleVoice() {
      this.voiceEnabled = !this.voiceEnabled
      this.$message.success(this.voiceEnabled ? '语音播报已开启' : '语音播报已关闭')
      if (this.voiceEnabled) this.speak('语音播报已开启')
    },
    toggleTheme() {
      this.isDark = !this.isDark
      this.$message.success(this.isDark ? '已切换到暗色主题 🌙' : '已切换到亮色主题 ☀️')
    },
    exportData() {
      this.showDataMenu = false
      const data = { todos: this.todos, exportTime: new Date().toISOString() }
      const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' })
      const url = URL.createObjectURL(blob)
      const a = document.createElement('a')
      a.href = url
      a.download = `todo-backup-${new Date().toISOString().split('T')[0]}.json`
      a.click()
      URL.revokeObjectURL(url)
      this.$message.success('数据导出成功！')
    },
    importData(event) {
      this.showDataMenu = false
      const file = event.target.files[0]
      if (!file) return
      const reader = new FileReader()
      reader.onload = (e) => {
        try {
          const data = JSON.parse(e.target.result)
          if (!data.todos || !Array.isArray(data.todos)) throw new Error('数据格式不正确')
          this.todos = data.todos.map(t => ({ ...t, _interval: null }))
          this.$message.success(`成功导入 ${this.todos.length} 条数据！`)
        } catch (err) {
          this.$message.error('文件格式不正确')
        }
      }
      reader.readAsText(file)
      event.target.value = ''
    },
    startEdit(todo) {
      this.editingId = todo.id
      this.editingContent = todo.content
      this.$nextTick(() => {
        const input = this.$refs.editInputRef
        if (input) { const el = Array.isArray(input) ? input[0] : input; el?.focus?.() }
      })
    },
    handleSelectAll(val) { this.selectedIds = val ? this.filteredTodos.map(t => t.id) : [] },
    toggleSelect(id) {
      const idx = this.selectedIds.indexOf(id)
      if (idx > -1) this.selectedIds.splice(idx, 1)
      else this.selectedIds.push(id)
      this.selectAll = this.selectedIds.length === this.filteredTodos.length
    },
    clearSelection() { this.selectedIds = []; this.selectAll = false },
    categoryLabel(value) { const cat = this.categories.find(c => c.value === value); return cat ? cat.label : value },
    categoryTagType(value) {
      const map = { work: '', study: 'success', life: 'warning', sport: 'danger', entertainment: 'info' }
      return map[value] || ''
    },
    isOverdue(todo) {
      if (todo.completed || !todo.deadline) return false
      const today = new Date()
      today.setHours(0, 0, 0, 0)
      return new Date(todo.deadline + 'T00:00:00') < today
    },
    compareDeadline(a, b, nullsLast) {
      if (!a && !b) return 0
      if (!a) return nullsLast ? 1 : -1
      if (!b) return nullsLast ? -1 : 1
      return new Date(a) - new Date(b)
    },
  },
  beforeUnmount() {
    this.todos.forEach(t => this._clearTimer(t))
  },
}
</script>

<style>
:root,
[data-theme='light'] {
  --bg-primary: #f0e6fa;
  --bg-secondary: #e8dff5;
  --bg-card: rgba(255, 255, 255, 0.65);
  --bg-card-hover: rgba(255, 255, 255, 0.85);
  --bg-item: rgba(255, 255, 255, 0.55);
  --bg-item-hover: rgba(255, 255, 255, 0.78);
  --bg-tabs: rgba(255, 255, 255, 0.5);
  --text-primary: #1e293b;
  --text-secondary: #64748b;
  --text-muted: #94a3b8;
  --border-color: rgba(255, 255, 255, 0.5);
  --shadow-sm: 0 2px 12px rgba(124, 58, 237, 0.06);
  --shadow-md: 0 8px 30px rgba(124, 58, 237, 0.10);
  --shadow-lg: 0 12px 40px rgba(124, 58, 237, 0.14);
  --header-gradient: linear-gradient(135deg, #7c3aed 0%, #8b5cf6 30%, #a78bfa 60%, #6366f1 100%);
  --glass-border: rgba(255, 255, 255, 0.4);
  --glass-bg: rgba(255, 255, 255, 0.45);
  --glass-backdrop: blur(16px) saturate(180%);
  --timer-running-glow: rgba(34, 197, 94, 0.15);
  --timer-paused-glow: rgba(251, 146, 60, 0.12);
}

[data-theme='dark'] {
  --bg-primary: #0f0a1a;
  --bg-secondary: #1a1028;
  --bg-card: rgba(30, 20, 50, 0.7);
  --bg-card-hover: rgba(40, 28, 60, 0.85);
  --bg-item: rgba(40, 28, 60, 0.55);
  --bg-item-hover: rgba(50, 36, 75, 0.78);
  --bg-tabs: rgba(40, 28, 60, 0.5);
  --text-primary: #e2e8f0;
  --text-secondary: #a0aec0;
  --text-muted: #64748b;
  --border-color: rgba(100, 80, 160, 0.35);
  --shadow-sm: 0 2px 12px rgba(0, 0, 0, 0.2);
  --shadow-md: 0 8px 30px rgba(0, 0, 0, 0.3);
  --shadow-lg: 0 12px 40px rgba(0, 0, 0, 0.4);
  --header-gradient: linear-gradient(135deg, #4c1d95 0%, #5b21b6 30%, #6d28d9 60%, #4338ca 100%);
  --glass-border: rgba(120, 100, 180, 0.3);
  --glass-bg: rgba(30, 20, 50, 0.45);
  --glass-backdrop: blur(16px) saturate(180%);
  --timer-running-glow: rgba(34, 197, 94, 0.2);
  --timer-paused-glow: rgba(251, 146, 60, 0.15);
}

* { margin: 0; padding: 0; box-sizing: border-box; }

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'PingFang SC',
    'Hiragino Sans GB', 'Microsoft YaHei', 'Helvetica Neue', Helvetica, Arial, sans-serif;
  background: linear-gradient(135deg, var(--bg-primary) 0%, var(--bg-secondary) 50%, #ede9fe 100%);
  min-height: 100vh;
  -webkit-font-smoothing: antialiased;
  transition: background 0.5s ease, color 0.5s ease;
  color: var(--text-primary);
}

[data-theme='dark'] body {
  background: linear-gradient(135deg, #0f0a1a 0%, #1a1028 40%, #0f0a20 100%);
}

.glass-card {
  background: var(--glass-bg);
  backdrop-filter: var(--glass-backdrop);
  -webkit-backdrop-filter: var(--glass-backdrop);
  border: 1px solid var(--glass-border);
  border-radius: 20px;
  box-shadow: var(--shadow-sm);
  transition: all 0.35s ease;
}
.glass-card:hover { box-shadow: var(--shadow-md); background: var(--bg-card-hover); }

.glass-item {
  background: var(--bg-item);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  border: 1px solid var(--glass-border);
  border-radius: 16px;
  transition: all 0.35s ease;
}
.glass-item:hover { background: var(--bg-item-hover); box-shadow: var(--shadow-sm); }

.app-header {
  background: var(--header-gradient);
  padding: 24px 20px 36px;
  position: relative;
  overflow: hidden;
  transition: background 0.5s ease;
}
.header-bg-shapes .shape { position: absolute; border-radius: 50%; background: rgba(255,255,255,0.05); }
.shape-1 { width: 350px; height: 350px; top: -40%; right: -8%; }
.shape-2 { width: 200px; height: 200px; bottom: -25%; left: -4%; }
.shape-3 { width: 120px; height: 120px; top: 20%; left: 30%; }

.header-content { max-width: 960px; margin: 0 auto; position: relative; z-index: 1; }
.header-top-row { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 12px; }
.logo-area { display: flex; align-items: center; gap: 10px; color: #fff; }
.app-title { font-size: 26px; font-weight: 700; letter-spacing: 2px; color: #fff; }
.header-actions { display: flex; align-items: center; gap: 8px; position: relative; }
.icon-btn {
  width: 40px; height: 40px; border-radius: 50%;
  border: 1px solid rgba(255,255,255,0.25);
  background: rgba(255,255,255,0.12);
  color: #fff; cursor: pointer;
  display: flex; align-items: center; justify-content: center;
  transition: all 0.3s ease; position: relative; backdrop-filter: blur(8px);
}
.icon-btn:hover { background: rgba(255,255,255,0.25); transform: scale(1.08); }
.user-email { color: #fff; font-size: 13px; opacity: 0.8; margin-right: 8px; }
.data-dropdown {
  position: absolute; top: 48px; right: 0; padding: 8px; z-index: 100;
  min-width: 150px; display: flex; flex-direction: column; gap: 2px;
}
.dropdown-item {
  padding: 10px 14px; border-radius: 10px; border: none;
  background: transparent; color: var(--text-primary);
  cursor: pointer; font-size: 13px; text-align: left;
  transition: all 0.2s; display: block;
}
.dropdown-item:hover { background: rgba(124,58,237,0.1); }
.app-subtitle { color: rgba(255,255,255,0.75); font-size: 14px; margin-top: 4px; margin-left: 42px; }

.main-content { max-width: 960px; margin: -18px auto 40px; padding: 0 20px; position: relative; z-index: 2; }
.stats-dashboard { display: grid; grid-template-columns: repeat(4, 1fr); gap: 12px; margin-bottom: 20px; }
.stat-card { padding: 16px 12px; display: flex; align-items: center; gap: 10px; cursor: default; }
.stat-card:hover { transform: translateY(-2px); }
.stat-icon-wrap { width: 44px; height: 44px; border-radius: 14px; display: flex; align-items: center; justify-content: center; flex-shrink: 0; }
.stat-card.total .stat-icon-wrap { background: linear-gradient(135deg, #e8e0ff, #ddd6fe); color: #7c3aed; }
.stat-card.done .stat-icon-wrap { background: linear-gradient(135deg, #d1fae5, #a7f3d0); color: #059669; }
.stat-card.pending .stat-icon-wrap { background: linear-gradient(135deg, #fef3c7, #fde68a); color: #d97706; }
.stat-card.time-card .stat-icon-wrap { background: linear-gradient(135deg, #dbeafe, #bfdbfe); color: #2563eb; }
.stat-body { display: flex; flex-direction: column; min-width: 0; }
.stat-num { font-size: 22px; font-weight: 700; color: var(--text-primary); line-height: 1.2; }
.stat-label { font-size: 11px; color: var(--text-muted); margin-top: 2px; }

.filter-section { padding: 18px 22px; margin-bottom: 18px; }
.filter-row { display: flex; align-items: center; gap: 12px; flex-wrap: wrap; }
.filter-row-bottom { margin-top: 14px; }
.category-tabs { display: flex; gap: 4px; background: var(--bg-tabs); border-radius: 12px; padding: 4px; backdrop-filter: blur(8px); }
.tab-item {
  padding: 7px 18px; border-radius: 10px; font-size: 13px;
  color: var(--text-secondary); cursor: pointer; transition: all 0.3s;
  font-weight: 500; white-space: nowrap; user-select: none;
}
.tab-item:hover { color: #7c3aed; background: rgba(124,58,237,0.06); }
.tab-item.active { background: linear-gradient(135deg, #7c3aed, #8b5cf6); color: #fff; box-shadow: 0 2px 10px rgba(124,58,237,0.35); }
.search-input { flex: 1; min-width: 180px; }
.search-input :deep(.el-input__wrapper) { border-radius: 12px; background: var(--bg-item); box-shadow: none; border: 1px solid var(--border-color); }
.search-input :deep(.el-input__wrapper:hover) { border-color: #c4b5fd; }
.search-input :deep(.el-input__wrapper.is-focus) { border-color: #7c3aed; box-shadow: 0 0 0 2px rgba(124,58,237,0.15); }
.priority-filters { display: flex; gap: 6px; }
.priority-btn { border-radius: 20px; font-size: 12px; }
.priority-btn.active { transform: scale(1.05); }
.sort-select { width: 200px; }
.sort-select :deep(.el-input__wrapper) { border-radius: 12px; background: var(--bg-item); }
.batch-actions { margin-top: 14px; padding-top: 14px; border-top: 1px solid var(--border-color); display: flex; align-items: center; gap: 10px; flex-wrap: wrap; }
.selected-count { font-size: 12px; color: #7c3aed; font-weight: 600; }

.todo-list-area { padding: 22px; }
.add-todo-form { margin-bottom: 18px; }
.add-input { margin-bottom: 10px; }
.add-input :deep(.el-input__wrapper) { border-radius: 12px; background: var(--bg-item); }
.add-input :deep(.el-input-group__prepend), .add-input :deep(.el-input-group__append) { border-radius: 12px 0 0 12px; background: var(--bg-tabs); }
.add-input :deep(.el-input-group__append) { border-radius: 0 12px 12px 0; }
.add-row { display: flex; gap: 10px; align-items: center; }
.deadline-picker { flex: 1; max-width: 240px; }
.deadline-picker :deep(.el-input__wrapper) { border-radius: 12px; background: var(--bg-item); }
.add-btn { border-radius: 14px; background: linear-gradient(135deg, #7c3aed, #8b5cf6); border: none; padding: 10px 26px; font-weight: 600; transition: all 0.3s; }
.add-btn:hover { background: linear-gradient(135deg, #6d28d9, #7c3aed); transform: translateY(-1px); box-shadow: 0 4px 18px rgba(124,58,237,0.4); }
.empty-state { text-align: center; padding: 50px 20px; color: var(--text-muted); }
.empty-state p { margin-top: 14px; font-size: 15px; }
.todo-items { display: flex; flex-direction: column; gap: 10px; }

.todo-item { display: flex; align-items: center; gap: 10px; padding: 14px 16px; }
.todo-item:hover { transform: translateX(3px); }
.todo-item.completed { opacity: 0.7; }
.todo-item.completed:hover { opacity: 0.85; }
.todo-item.timer-running { box-shadow: 0 0 20px var(--timer-running-glow), inset 0 0 0 1px rgba(34,197,94,0.25); }
.todo-item.timer-paused { box-shadow: 0 0 14px var(--timer-paused-glow), inset 0 0 0 1px rgba(251,146,60,0.2); }

.todo-left { display: flex; align-items: center; gap: 8px; flex-shrink: 0; }
.complete-checkbox :deep(.el-checkbox__inner) { width: 20px; height: 20px; border-radius: 6px; }
.complete-checkbox :deep(.el-checkbox__input.is-checked .el-checkbox__inner) { background: linear-gradient(135deg, #7c3aed, #8b5cf6); border-color: #7c3aed; }

.priority-dot { width: 10px; height: 10px; border-radius: 50%; flex-shrink: 0; }
.priority-high { background: #ef4444; box-shadow: 0 0 8px rgba(239,68,68,0.5); }
.priority-medium { background: #f59e0b; box-shadow: 0 0 8px rgba(245,158,11,0.5); }
.priority-low { background: #3b82f6; box-shadow: 0 0 8px rgba(59,130,246,0.5); }

.todo-center { flex: 1; min-width: 0; cursor: pointer; }
.todo-content { font-size: 14px; color: var(--text-primary); font-weight: 500; word-break: break-word; }
.text-done { text-decoration: line-through; color: var(--text-muted); }
.edit-input :deep(.el-input__wrapper) { border-radius: 8px; }
.todo-meta { display: flex; align-items: center; gap: 8px; margin-top: 5px; flex-wrap: wrap; }
.category-tag { border-radius: 8px; }
.deadline-text { font-size: 11px; color: var(--text-secondary); display: flex; align-items: center; gap: 3px; }
.deadline-text.overdue { color: #dc2626; font-weight: 600; }
.overdue-badge { background: #fef2f2; color: #dc2626; font-size: 10px; padding: 1px 5px; border-radius: 4px; margin-left: 2px; }
.timer-display { font-size: 11px; font-weight: 600; display: flex; align-items: center; gap: 4px; padding: 2px 8px; border-radius: 8px; }
.timer-stopped { background: rgba(34,197,94,0.08); color: #16a34a; }
.timer-running-text { background: rgba(34,197,94,0.1); color: #16a34a; }
.timer-paused-text { background: rgba(251,146,60,0.1); color: #ea580c; }
.timer-blink { width: 7px; height: 7px; border-radius: 50%; background: #22c55e; display: inline-block; animation: blink-dot 1s ease-in-out infinite; }
@keyframes blink-dot { 0%,100%{opacity:1} 50%{opacity:0.25} }

.todo-timer-controls { display: flex; gap: 4px; flex-shrink: 0; opacity: 0; transition: opacity 0.2s; }
.todo-item:hover .todo-timer-controls { opacity: 1; }
.todo-item.timer-running .todo-timer-controls,
.todo-item.timer-paused .todo-timer-controls { opacity: 1; }

.timer-btn { width: 30px; height: 30px; border-radius: 50%; border: none; cursor: pointer; display: flex; align-items: center; justify-content: center; transition: all 0.25s; color: #fff; }
.timer-btn:hover { transform: scale(1.12); }
.timer-start { background: #22c55e; }
.timer-pause { background: #f59e0b; }
.timer-resume { background: #3b82f6; }
.timer-stop { background: #ef4444; }

.todo-right { display: flex; gap: 2px; flex-shrink: 0; opacity: 0; transition: opacity 0.2s; }
.todo-item:hover .todo-right { opacity: 1; }

.todo-list-enter-active { transition: all 0.4s ease; }
.todo-list-leave-active { transition: all 0.3s ease; }
.todo-list-enter-from { opacity: 0; transform: translateX(-30px) scale(0.95); }
.todo-list-leave-to { opacity: 0; transform: translateX(30px) scale(0.95); }
.todo-list-move { transition: transform 0.35s ease; }

/* ===== 登录页面样式 ===== */
.auth-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  background: linear-gradient(135deg, #f0e6fa 0%, #e8dff5 50%, #ede9fe 100%);
  padding: 20px;
}
[data-theme='dark'] .auth-container {
  background: linear-gradient(135deg, #0f0a1a 0%, #1a1028 40%, #0f0a20 100%);
}
.auth-card {
  max-width: 420px;
  width: 100%;
  padding: 40px 32px;
  text-align: center;
}
.auth-card h1 { font-size: 28px; color: var(--text-primary); margin-bottom: 4px; }
.auth-subtitle { color: var(--text-muted); font-size: 14px; margin-bottom: 24px; }
.auth-tabs { display: flex; gap: 8px; margin-bottom: 24px; background: var(--bg-tabs); border-radius: 12px; padding: 4px; }
.auth-tab {
  flex: 1; padding: 10px; border: none; border-radius: 10px;
  background: transparent; color: var(--text-secondary);
  cursor: pointer; font-size: 15px; font-weight: 500;
  transition: all 0.3s ease;
}
.auth-tab.active { background: linear-gradient(135deg, #7c3aed, #8b5cf6); color: #fff; box-shadow: 0 2px 10px rgba(124,58,237,0.35); }
.auth-input { margin-bottom: 14px; }
.auth-input :deep(.el-input__wrapper) { border-radius: 12px; background: var(--bg-item); border: 1px solid var(--border-color); }
.auth-btn { width: 100%; margin-top: 8px; border-radius: 12px; background: linear-gradient(135deg, #7c3aed, #8b5cf6); border: none; padding: 14px; font-size: 16px; font-weight: 600; }
.auth-btn:hover { background: linear-gradient(135deg, #6d28d9, #7c3aed); box-shadow: 0 4px 18px rgba(124,58,237,0.4); }
.auth-error { color: #ef4444; font-size: 13px; margin-top: 12px; }

@media (max-width: 768px) {
  .stats-dashboard { grid-template-columns: repeat(2, 1fr); gap: 8px; }
  .stat-card { padding: 12px 10px; }
  .stat-num { font-size: 18px; }
  .app-title { font-size: 20px; }
  .filter-row { flex-direction: column; align-items: stretch; }
  .category-tabs { overflow-x: auto; justify-content: flex-start; }
  .tab-item { padding: 6px 12px; font-size: 12px; }
  .priority-filters { flex-wrap: wrap; }
  .sort-select { width: 100%; }
  .add-row { flex-direction: column; }
  .deadline-picker { max-width: 100%; width: 100%; }
  .todo-item { flex-wrap: wrap; gap: 6px; }
  .todo-right { opacity: 1; margin-left: auto; }
  .todo-timer-controls { opacity: 1; }
  .batch-actions { flex-wrap: wrap; gap: 6px; }
  .search-input { min-width: 100%; }
  .header-actions { flex-wrap: wrap; }
  .user-email { display: none; }
}
@media (max-width: 480px) {
  .stats-dashboard { grid-template-columns: repeat(2, 1fr); gap: 6px; }
  .app-header { padding: 18px 14px 28px; }
  .main-content { padding: 0 10px; }
  .filter-section { padding: 14px; }
  .todo-list-area { padding: 14px; }
  .header-top-row { flex-direction: column; align-items: flex-start; }
  .auth-card { padding: 28px 20px; }
}

[data-theme='dark'] .el-input__wrapper {
  background: rgba(40,28,60,0.5) !important;
  box-shadow: none !important;
  border: 1px solid rgba(120,100,180,0.3);
}
[data-theme='dark'] .el-input__inner { color: #e2e8f0; }
[data-theme='dark'] .el-select .el-input__wrapper { background: rgba(40,28,60,0.5) !important; }
[data-theme='dark'] .el-select-dropdown { background: #1e1432; border-color: rgba(120,100,180,0.3); }
[data-theme='dark'] .el-select-dropdown__item { color: #e2e8f0; }
[data-theme='dark'] .el-select-dropdown__item.hover,
[data-theme='dark'] .el-select-dropdown__item:hover { background: rgba(124,58,237,0.15); }
[data-theme='dark'] .el-message-box { background: #1e1432; border-color: rgba(120,100,180,0.3); }
[data-theme='dark'] .el-message-box__title,
[data-theme='dark'] .el-message-box__message { color: #e2e8f0; }
[data-theme='dark'] .el-checkbox__label { color: var(--text-primary); }
[data-theme='dark'] .el-button--default { background: rgba(40,28,60,0.6); border-color: rgba(120,100,180,0.3); color: #e2e8f0; }
</style>
