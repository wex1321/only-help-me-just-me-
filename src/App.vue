<template>
  <div class="app">

    <!-- شاشة البداية -->
    <transition name="splash-fade">
      <div v-if="showSplash" class="splash">
        <div class="splash-glow-purple"></div>
        <div class="splash-glow-teal"></div>
        <div class="scanline"></div>
        <div class="splash-content">
          <div class="splash-logo">
            <div class="logo-ring ring1"></div>
            <div class="logo-ring ring2"></div>
            <div class="logo-ring ring3"></div>
            <div class="logo-icon">&lt;/&gt;</div>
          </div>
          <div class="splash-title">CODE VISION</div>
          <div class="splash-sub">مترجم الكود إلى مشاهد مرئية</div>
          <div class="splash-bar">
            <div class="splash-fill" :style="{ width: loadPct + '%' }"></div>
          </div>
          <div class="splash-pct">{{ Math.round(loadPct) }}%</div>
        </div>
      </div>
    </transition>

    <!-- التطبيق الرئيسي -->
    <transition name="app-fade">
      <div v-if="!showSplash" class="main-app">
        <div class="glow-purple"></div>
        <div class="glow-teal"></div>
        <div class="scanline"></div>

        <!-- شريط العنوان -->
        <div class="titlebar">
          <div class="dots">
            <span class="dot" style="background:#F09595"></span>
            <span class="dot" style="background:#EF9F27"></span>
            <span class="dot" style="background:#5DCAA5"></span>
          </div>
          <span class="app-title">CODE VISION</span>
          <div class="titlebar-tabs">
            <span class="ttab" :class="{ton: activeTab==='editor'}" @click="activeTab='editor'">المحرر</span>
            <span class="ttab" :class="{ton: activeTab==='compare'}" @click="activeTab='compare'">مقارنة</span>
            <span class="ttab" :class="{ton: activeTab==='challenges'}" @click="activeTab='challenges'">تحديات</span>
          </div>
          <span class="app-ver">v0.1.0</span>
        </div>

        <!-- الجسم -->
        <div class="body">

          <!-- الشريط الجانبي -->
          <div class="sidebar">
            <div class="s-label">ملفات</div>
            <div v-for="f in files" :key="f.name" class="s-item"
              :class="{ active: activeFile === f.name }"
              @click="activeFile = f.name">
              <span class="s-dot" :style="{ background: f.color }"></span>
              {{ f.name }}
            </div>

            <div class="s-divider"></div>
            <div class="s-label">أمثلة</div>
            <div v-for="e in examples" :key="e.name" class="s-item"
              :class="{ active: activeExample === e.name }"
              @click="loadExample(e.name)">
              <span class="s-dot" :style="{ background: e.color }"></span>
              <span>{{ e.name }}</span>
              <span class="e-badge" :style="{ background: e.color + '22', color: e.color }">{{ e.lang }}</span>
            </div>

            <div class="s-divider"></div>
            <div class="s-label">الميزات</div>
            <div class="s-item" @click="showAI = !showAI">
              <span class="s-dot" style="background:#D85A30"></span>
              مساعد الذكاء
            </div>
          </div>

          <!-- المحتوى الرئيسي -->
          <div class="main">

            <!-- تبويب المحرر -->
            <div v-if="activeTab === 'editor'" class="tab-content">
              <div class="editor-box">
                <div class="editor-tabs">
                  <span class="etab active">{{ activeFile }}</span>
                  <span class="etab">output</span>
                  <span class="etab">memory</span>
                  <div class="run-btn" @click="runCode">
                    <span class="run-dot"></span>
                    تشغيل
                  </div>
                </div>
                <div class="editor-body">
                  <div class="line-nums">
                    <span v-for="n in codeLines" :key="n"
                      :class="{ 'ln-active': n-1 === currentStep }">{{ n }}</span>
                  </div>
                  <textarea class="code-input" v-model="code"
                    placeholder="اكتب الكود هنا..." spellcheck="false"
                    @input="updateLines"></textarea>
                </div>
              </div>

              <div class="panels">
                <div class="panel panel-teal">
                  <div class="panel-title" style="color:#5DCAA5">المتغيرات</div>
                  <transition-group name="var-anim" tag="div">
                    <div v-for="v in variables" :key="v.name" class="var-row">
                      <span class="var-name">{{ v.name }}</span>
                      <span class="var-val" :class="{ changed: v.changed }">{{ v.value }}</span>
                    </div>
                  </transition-group>
                  <div v-if="variables.length === 0" class="empty-msg">لا توجد متغيرات بعد</div>
                </div>
                <div class="panel panel-amber">
                  <div class="panel-title" style="color:#EF9F27">تقدم التنفيذ</div>
                  <div class="progress-row">
                    <span class="step-txt">خطوة {{ currentStep }} / {{ totalSteps }}</span>
                    <div class="progress-track">
                      <div class="progress-fill" :style="{ width: progressPct + '%' }"></div>
                    </div>
                  </div>
                  <div class="current-line">{{ currentDesc }}</div>
                </div>
              </div>

              <!-- لوحة الأنيميشن -->
              <div class="anim-panel" v-if="activeExample">
                <div class="anim-title">المشهد المرئي — {{ activeExample }}</div>
                <div class="anim-stage">

                  <!-- حلقة for -->
                  <div v-if="activeExample === 'حلقة for'" class="anim-for">
                    <div class="robot-track">
                      <div class="robot" :style="{ left: (currentStep * 18) + '%' }">
                        <div class="robot-head">&lt;/&gt;</div>
                        <div class="robot-body"></div>
                        <div class="robot-bubble" v-if="currentStep > 0">i={{ currentStep }}</div>
                      </div>
                      <div v-for="n in 5" :key="n" class="track-step"
                        :class="{ 'ts-done': n <= currentStep, 'ts-active': n === currentStep + 1 }">
                        <div class="ts-num">{{ n }}</div>
                      </div>
                    </div>
                    <div class="output-log">
                      <span class="log-label">output:</span>
                      <span v-for="n in currentStep" :key="n" class="log-num">{{ n }}</span>
                    </div>
                  </div>

                  <!-- دالة -->
                  <div v-else-if="activeExample === 'دالة recursive'" class="anim-fn">
                    <div v-for="(frame, idx) in callStack" :key="idx" class="stack-frame"
                      :class="{ 'frame-active': idx === callStack.length - 1 }"
                      :style="{ marginLeft: idx * 20 + 'px' }">
                      <span class="frame-name">{{ frame.name }}</span>
                      <span class="frame-val">n={{ frame.n }} → {{ frame.result }}</span>
                    </div>
                    <div class="stack-label">Call Stack</div>
                  </div>

                  <!-- مصفوفة -->
                  <div v-else-if="activeExample === 'مصفوفة وبحث'" class="anim-arr">
                    <div class="arr-row">
                      <div v-for="(val, idx) in arrValues" :key="idx" class="arr-box"
                        :class="{
                          'arr-active': idx === currentStep - 1,
                          'arr-done': idx < currentStep - 1,
                          'arr-found': arrFound && idx === arrFoundIdx
                        }">
                        <div class="arr-idx">[{{ idx }}]</div>
                        <div class="arr-val">{{ val }}</div>
                      </div>
                    </div>
                    <div class="arr-pointer" v-if="currentStep > 0">
                      <span class="ptr-arrow" :style="{ marginLeft: ((currentStep-1) * 64) + 'px' }">▲</span>
                    </div>
                    <div class="search-status">
                      <span v-if="arrFound" style="color:#5DCAA5">تم إيجاد {{ searchTarget }} في الموقع [{{ arrFoundIdx }}]</span>
                      <span v-else style="color:#EF9F27">البحث عن {{ searchTarget }}...</span>
                    </div>
                  </div>

                  <!-- شرط if -->
                  <div v-else-if="activeExample === 'شرط if'" class="anim-if">
                    <div class="if-road">
                      <div class="if-car" :style="{ top: currentStep * 52 + 'px' }">🚗</div>
                      <div v-for="(cond, idx) in ifConditions" :key="idx" class="if-node"
                        :class="{
                          'node-pass': currentStep > idx && cond.result,
                          'node-fail': currentStep > idx && !cond.result,
                          'node-active': currentStep === idx + 1
                        }">
                        <span class="node-cond">{{ cond.label }}</span>
                        <span class="node-result" v-if="currentStep > idx">{{ cond.result ? '✓' : '✗' }}</span>
                      </div>
                      <div class="if-outcome" v-if="currentStep >= ifConditions.length">
                        <span style="color:#5DCAA5">{{ ifOutcome }}</span>
                      </div>
                    </div>
                  </div>

                  <!-- فرز فقاعي -->
                  <div v-else-if="activeExample === 'فرز فقاعي'" class="anim-sort">
                    <div class="sort-bars">
                      <div v-for="(val, idx) in sortArr" :key="idx" class="sort-bar"
                        :class="{
                          'bar-active': idx === sortI || idx === sortI + 1,
                          'bar-sorted': idx >= sortArr.length - sortPass
                        }"
                        :style="{ height: (val * 8) + 'px' }">
                        <span class="bar-val">{{ val }}</span>
                      </div>
                    </div>
                    <div class="sort-info">تمريرة {{ sortPass }} — مقارنة [{{ sortI }}] و [{{ sortI+1 }}]</div>
                  </div>

                  <!-- متكرر فيبوناتشي -->
                  <div v-else-if="activeExample === 'فيبوناتشي'" class="anim-fib">
                    <div class="fib-row">
                      <div v-for="(val, idx) in fibSeq" :key="idx" class="fib-box"
                        :class="{ 'fib-active': idx === fibSeq.length - 1 }">
                        <div class="fib-idx">F({{ idx }})</div>
                        <div class="fib-val">{{ val }}</div>
                      </div>
                    </div>
                    <div class="fib-formula" v-if="fibSeq.length >= 3">
                      F({{ fibSeq.length-1 }}) = F({{ fibSeq.length-2 }}) + F({{ fibSeq.length-3 }}) = {{ fibSeq[fibSeq.length-2] }} + {{ fibSeq[fibSeq.length-3] }} = {{ fibSeq[fibSeq.length-1] }}
                    </div>
                  </div>

                  <!-- مكدس Stack -->
                  <div v-else-if="activeExample === 'مكدس Stack'" class="anim-stack">
                    <div class="stack-visual">
                      <div class="stack-tower">
                        <transition-group name="stack-item">
                          <div v-for="(item, idx) in stackItems" :key="item.id" class="stack-block"
                            :class="{ 'stack-top': idx === stackItems.length - 1 }">
                            {{ item.val }}
                          </div>
                        </transition-group>
                        <div class="stack-base">Stack</div>
                      </div>
                      <div class="stack-ops">
                        <div class="op-log" v-for="(op, idx) in stackOps" :key="idx"
                          :class="op.type === 'push' ? 'op-push' : 'op-pop'">
                          {{ op.type === 'push' ? '⬆ push' : '⬇ pop' }}({{ op.val }})
                        </div>
                      </div>
                    </div>
                  </div>

                  <div v-else class="anim-placeholder">اختر مثالاً لرؤية الأنيميشن</div>
                </div>
              </div>

              <div class="controls">
                <button class="btn" @click="goStart">⏮</button>
                <button class="btn" @click="goPrev">←</button>
                <button class="btn play" @click="togglePlay">{{ playing ? '⏸' : '▶' }}</button>
                <button class="btn" @click="goNext">→</button>
                <button class="btn" @click="goEnd">⏭</button>
                <span class="speed-label">السرعة</span>
                <input type="range" min="1" max="5" v-model="speed" class="speed-slider" />
                <span class="speed-val">×{{ speed }}</span>
              </div>
            </div>

            <!-- تبويب المقارنة -->
            <div v-if="activeTab === 'compare'" class="tab-content">
              <div class="compare-header">مقارنة خوارزميتين جنباً لجنب</div>
              <div class="compare-grid">
                <div class="compare-box">
                  <div class="compare-title" style="color:#7F77DD">خوارزمية أ — Bubble Sort</div>
                  <div class="compare-anim">
                    <div class="sort-bars mini">
                      <div v-for="(val, idx) in bubbleArr" :key="idx" class="sort-bar"
                        :class="{ 'bar-active': idx === compareStep }"
                        :style="{ height: (val * 6) + 'px' }">
                        <span class="bar-val small">{{ val }}</span>
                      </div>
                    </div>
                  </div>
                  <div class="compare-stat">عمليات: {{ bubbleOps }}</div>
                </div>
                <div class="compare-vs">VS</div>
                <div class="compare-box">
                  <div class="compare-title" style="color:#5DCAA5">خوارزمية ب — Quick Sort</div>
                  <div class="compare-anim">
                    <div class="sort-bars mini">
                      <div v-for="(val, idx) in quickArr" :key="idx" class="sort-bar"
                        :class="{ 'bar-active': idx === Math.floor(compareStep/2) }"
                        :style="{ height: (val * 6) + 'px', background: '#5DCAA5' }">
                        <span class="bar-val small">{{ val }}</span>
                      </div>
                    </div>
                  </div>
                  <div class="compare-stat">عمليات: {{ quickOps }}</div>
                </div>
              </div>
              <button class="big-btn" @click="runCompare">{{ compareRunning ? '⏸ إيقاف' : '▶ تشغيل المقارنة' }}</button>
              <div class="compare-result" v-if="compareStep > 5">
                <span style="color:#5DCAA5">Quick Sort أسرع بـ {{ Math.round((bubbleOps/quickOps)*10)/10 }}x</span>
              </div>
            </div>

            <!-- تبويب التحديات -->
            <div v-if="activeTab === 'challenges'" class="tab-content">
              <div class="challenges-header">
                <span>تحديات اليوم</span>
                <span class="points-badge">{{ totalPoints }} نقطة</span>
              </div>
              <div class="challenge-list">
                <div v-for="c in challenges" :key="c.id" class="challenge-card"
                  :class="{ solved: c.solved }"
                  @click="selectChallenge(c)">
                  <div class="c-top">
                    <span class="c-title">{{ c.title }}</span>
                    <span class="c-badge" :style="{ background: c.color + '22', color: c.color }">{{ c.level }}</span>
                    <span class="c-pts">+{{ c.pts }} نقطة</span>
                  </div>
                  <div class="c-desc">{{ c.desc }}</div>
                  <div class="c-example">
                    <code>{{ c.example }}</code>
                  </div>
                  <div class="c-solved" v-if="c.solved">✓ تم الحل</div>
                </div>
              </div>
            </div>

          </div>

          <!-- لوحة الذكاء الاصطناعي -->
          <transition name="ai-slide">
            <div v-if="showAI" class="ai-panel">
              <div class="ai-title">مساعد الذكاء</div>
              <div class="ai-messages" ref="aiMessages">
                <div v-for="(msg, idx) in aiChat" :key="idx"
                  class="ai-msg" :class="{ 'ai-user': msg.role === 'user' }">
                  {{ msg.text }}
                </div>
              </div>
              <div class="ai-input-row">
                <input class="ai-input" v-model="aiQuestion"
                  placeholder="اسأل عن الكود..."
                  @keyup.enter="askAI" />
                <button class="ai-send" @click="askAI">←</button>
              </div>
            </div>
          </transition>

        </div>
      </div>
    </transition>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, watch, nextTick } from 'vue'

const showSplash = ref(true)
const loadPct = ref(0)
const activeTab = ref('editor')
const activeFile = ref('main.py')
const activeExample = ref('')
const code = ref('')
const playing = ref(false)
const speed = ref(2)
const currentStep = ref(0)
const totalSteps = ref(0)
const currentDesc = ref('اختر مثالاً أو اكتب الكود')
const codeLines = ref(1)
const showAI = ref(false)
const aiQuestion = ref('')
const aiMessages = ref(null)
const aiChat = ref([
  { role: 'ai', text: 'مرحباً! اسألني عن أي خطوة في الكود وسأشرح لك.' }
])

// أنيميشن الأمثلة
const arrValues = ref([3, 7, 1, 9, 4, 2, 8])
const arrFound = ref(false)
const arrFoundIdx = ref(-1)
const searchTarget = ref(9)
const callStack = ref<any[]>([])
const ifConditions = ref([
  { label: 'score >= 90', result: false },
  { label: 'score >= 70', result: true },
])
const ifOutcome = ref('جيد')
const sortArr = ref([5, 3, 8, 1, 9, 2, 7, 4])
const sortI = ref(0)
const sortPass = ref(0)
const fibSeq = ref([0, 1])
const stackItems = ref<any[]>([])
const stackOps = ref<any[]>([])
const stackOpsAll = [
  { type: 'push', val: 10 },
  { type: 'push', val: 20 },
  { type: 'push', val: 30 },
  { type: 'pop', val: 30 },
  { type: 'push', val: 40 },
  { type: 'pop', val: 40 },
  { type: 'pop', val: 20 },
]

// مقارنة
const bubbleArr = ref([5, 3, 8, 1, 9, 2, 7])
const quickArr = ref([5, 3, 8, 1, 9, 2, 7])
const bubbleOps = ref(0)
const quickOps = ref(0)
const compareStep = ref(0)
const compareRunning = ref(false)
let compareTimer: any = null

// تحديات
const totalPoints = ref(150)
const challenges = ref([
  { id: 1, title: 'حلقة تجمع الأرقام', level: 'سهل', desc: 'اكتب حلقة for تجمع الأرقام من 1 إلى 10 وتطبع المجموع في كل خطوة', example: 'sum = 0\nfor i in range(1,11):\n    sum += i', pts: 50, solved: false, color: '#5DCAA5' },
  { id: 2, title: 'دالة الأس', level: 'سهل', desc: 'اكتب دالة تحسب قيمة n أس m بدون استخدام العامل **', example: 'def power(n, m):\n    result = 1\n    for _ in range(m):\n        result *= n\n    return result', pts: 75, solved: false, color: '#5DCAA5' },
  { id: 3, title: 'البحث في مصفوفة', level: 'متوسط', desc: 'اكتب دالة تبحث عن قيمة في مصفوفة وترجع موقعها أو -1 إذا لم تجدها', example: 'def search(arr, target):\n    for i in range(len(arr)):\n        if arr[i] == target:\n            return i\n    return -1', pts: 100, solved: false, color: '#EF9F27' },
  { id: 4, title: 'عكس نص', level: 'متوسط', desc: 'اكتب دالة تعكس نص مدخل بدون استخدام [::-1]', example: 'def reverse(text):\n    result = ""\n    for ch in text:\n        result = ch + result\n    return result', pts: 100, solved: false, color: '#EF9F27' },
  { id: 5, title: 'فيبوناتشي متكرر', level: 'متوسط', desc: 'اكتب دالة متكررة تحسب رقم فيبوناتشي رقم n', example: 'def fib(n):\n    if n <= 1:\n        return n\n    return fib(n-1) + fib(n-2)', pts: 125, solved: false, color: '#EF9F27' },
  { id: 6, title: 'ترتيب فقاعي', level: 'صعب', desc: 'نفّذ خوارزمية الفرز الفقاعي من الصفر وأضف عداداً للمقارنات', example: 'def bubble_sort(arr):\n    n = len(arr)\n    for i in range(n):\n        for j in range(n-i-1):\n            if arr[j] > arr[j+1]:\n                arr[j], arr[j+1] = arr[j+1], arr[j]', pts: 200, solved: false, color: '#D85A30' },
  { id: 7, title: 'تحقق من الأقواس', level: 'صعب', desc: 'اكتب دالة تتحقق إذا كانت الأقواس في نص متوازنة باستخدام المكدس', example: 'def check(s):\n    stack = []\n    for ch in s:\n        if ch == "(":\n            stack.append(ch)\n        elif ch == ")":\n            if not stack:\n                return False\n            stack.pop()\n    return len(stack) == 0', pts: 250, solved: false, color: '#D85A30' },
])

const files = [
  { name: 'main.py', color: '#7F77DD' },
  { name: 'sort.js', color: '#5DCAA5' },
  { name: 'array.cpp', color: '#EF9F27' },
]

const examples = [
  { name: 'حلقة for', color: '#7F77DD', lang: 'Python' },
  { name: 'دالة recursive', color: '#5DCAA5', lang: 'Python' },
  { name: 'مصفوفة وبحث', color: '#EF9F27', lang: 'Python' },
  { name: 'شرط if', color: '#D85A30', lang: 'Python' },
  { name: 'فرز فقاعي', color: '#F0997B', lang: 'Python' },
  { name: 'فيبوناتشي', color: '#AFA9EC', lang: 'Python' },
  { name: 'مكدس Stack', color: '#9FE1CB', lang: 'Python' },
]

const progressPct = computed(() => {
  if (totalSteps.value === 0) return 0
  return (currentStep.value / totalSteps.value) * 100
})

let playTimer: any = null

onMounted(() => {
  const interval = setInterval(() => {
    loadPct.value += Math.random() * 15
    if (loadPct.value >= 100) {
      loadPct.value = 100
      clearInterval(interval)
      setTimeout(() => { showSplash.value = false }, 500)
    }
  }, 100)
})

watch(playing, (val) => {
  if (val) {
    playTimer = setInterval(() => {
      if (currentStep.value < totalSteps.value) {
        currentStep.value++
        updateState()
      } else {
        playing.value = false
        clearInterval(playTimer)
      }
    }, 1000 / Number(speed.value))
  } else {
    clearInterval(playTimer)
  }
})

function updateLines() {
  codeLines.value = code.value.split('\n').length
}

function runCode() {
  currentStep.value = 0
  playing.value = true
}

function loadExample(e: string) {
  activeExample.value = e
  currentStep.value = 0
  playing.value = false
  arrFound.value = false
  arrFoundIdx.value = -1
  callStack.value = []
  fibSeq.value = [0, 1]
  stackItems.value = []
  stackOps.value = []
  sortArr.value = [5, 3, 8, 1, 9, 2, 7, 4]
  sortI.value = 0
  sortPass.value = 0

  if (e === 'حلقة for') {
    code.value = `# حلقة for تطبع الأرقام من 1 إلى 5
for i in range(1, 6):
    print(i)
    
# كل دورة: i تزيد بمقدار 1
# الشرط: i أصغر من 6
# عندما i = 6 تتوقف الحلقة`
    totalSteps.value = 5
    variables.value = [{ name: 'i', value: '1', changed: true }]
    currentDesc.value = 'بدء الحلقة — إنشاء المتغير i = 1'
  } else if (e === 'دالة recursive') {
    code.value = `# دالة متكررة لحساب المضروب
def factorial(n):
    if n == 0:      # الحالة الأساسية
        return 1
    return n * factorial(n - 1)

result = factorial(5)
# 5! = 5 × 4 × 3 × 2 × 1 = 120`
    totalSteps.value = 6
    callStack.value = []
    variables.value = [{ name: 'n', value: '5', changed: true }, { name: 'result', value: '—', changed: false }]
    currentDesc.value = 'استدعاء factorial(5)'
  } else if (e === 'مصفوفة وبحث') {
    code.value = `# البحث الخطي في مصفوفة
arr = [3, 7, 1, 9, 4, 2, 8]
target = 9

def linear_search(arr, target):
    for i in range(len(arr)):
        if arr[i] == target:
            return i    # وجدنا العنصر
    return -1   # لم نجده

result = linear_search(arr, target)`
    totalSteps.value = arrValues.value.length
    variables.value = [
      { name: 'arr', value: '[3,7,1,9,4,2,8]', changed: false },
      { name: 'target', value: '9', changed: false },
      { name: 'i', value: '0', changed: true },
    ]
    currentDesc.value = 'بدء البحث عن القيمة 9'
  } else if (e === 'شرط if') {
    code.value = `# تحديد المستوى بناءً على الدرجة
score = 75

if score >= 90:
    print("ممتاز")    # 90-100
elif score >= 80:
    print("جيد جداً") # 80-89
elif score >= 70:
    print("جيد")      # 70-79
elif score >= 60:
    print("مقبول")    # 60-69
else:
    print("راسب")     # أقل من 60`
    totalSteps.value = 4
    ifConditions.value = [
      { label: 'score >= 90', result: false },
      { label: 'score >= 80', result: false },
      { label: 'score >= 70', result: true },
    ]
    ifOutcome.value = 'جيد ✓'
    variables.value = [{ name: 'score', value: '75', changed: false }]
    currentDesc.value = 'فحص الشرط الأول: score >= 90'
  } else if (e === 'فرز فقاعي') {
    code.value = `# خوارزمية الفرز الفقاعي
arr = [5, 3, 8, 1, 9, 2, 7, 4]

def bubble_sort(arr):
    n = len(arr)
    for i in range(n):
        for j in range(n - i - 1):
            if arr[j] > arr[j+1]:
                # تبديل العنصرين
                arr[j], arr[j+1] = arr[j+1], arr[j]
    return arr

# التعقيد الزمني: O(n²)`
    totalSteps.value = 20
    variables.value = [
      { name: 'arr', value: '[5,3,8,1,9,2,7,4]', changed: false },
      { name: 'pass', value: '0', changed: false },
    ]
    currentDesc.value = 'بدء الفرز الفقاعي'
  } else if (e === 'فيبوناتشي') {
    code.value = `# متتالية فيبوناتشي
def fibonacci(n):
    if n <= 1:
        return n
    
    a, b = 0, 1
    for _ in range(2, n + 1):
        a, b = b, a + b
    return b

# F(0)=0, F(1)=1, F(2)=1
# F(3)=2, F(4)=3, F(5)=5
# كل رقم = مجموع السابقين`
    totalSteps.value = 8
    fibSeq.value = [0, 1]
    variables.value = [
      { name: 'a', value: '0', changed: false },
      { name: 'b', value: '1', changed: true },
    ]
    currentDesc.value = 'F(0)=0, F(1)=1 — البداية'
  } else if (e === 'مكدس Stack') {
    code.value = `# عمليات المكدس (Stack)
stack = []

# إضافة للمكدس (Push)
stack.append(10)  # [10]
stack.append(20)  # [10, 20]
stack.append(30)  # [10, 20, 30]

# إزالة من المكدس (Pop)
stack.pop()       # [10, 20]
stack.append(40)  # [10, 20, 40]
stack.pop()       # [10, 20]

# LIFO: آخر داخل أول خارج`
    totalSteps.value = stackOpsAll.length
    variables.value = [
      { name: 'stack', value: '[]', changed: false },
      { name: 'top', value: '—', changed: false },
    ]
    currentDesc.value = 'المكدس فارغ — LIFO'
  }
  codeLines.value = code.value.split('\n').length
}

const variables = ref<any[]>([])

function updateState() {
  const s = currentStep.value
  if (activeExample.value === 'حلقة for') {
    variables.value = [{ name: 'i', value: String(s), changed: true }]
    currentDesc.value = `دورة ${s}: طباعة ${s} ← i++ → i = ${s + 1}`
  } else if (activeExample.value === 'دالة recursive') {
    const frames = []
    for (let k = 5; k >= 5 - s + 1; k--) {
      frames.push({ name: `factorial(${k})`, n: k, result: k === 5 - s + 1 ? k : '...' })
    }
    callStack.value = frames
    if (s === totalSteps.value) {
      variables.value = [{ name: 'result', value: '120', changed: true }]
      currentDesc.value = 'العودة: 5! = 120'
    } else {
      currentDesc.value = `استدعاء factorial(${5 - s}) — العمق ${s}`
    }
  } else if (activeExample.value === 'مصفوفة وبحث') {
    const idx = s - 1
    variables.value = [
      { name: 'i', value: String(idx), changed: true },
      { name: 'arr[i]', value: String(arrValues.value[idx] ?? '—'), changed: true },
      { name: 'target', value: '9', changed: false },
    ]
    if (arrValues.value[idx] === searchTarget.value) {
      arrFound.value = true
      arrFoundIdx.value = idx
      currentDesc.value = `وجدنا ${searchTarget.value} في الموقع [${idx}]!`
    } else {
      currentDesc.value = `فحص arr[${idx}] = ${arrValues.value[idx]} ≠ ${searchTarget.value}`
    }
  } else if (activeExample.value === 'شرط if') {
    const descs = [
      'فحص score >= 90: 75 < 90 — خطأ ✗',
      'فحص score >= 80: 75 < 80 — خطأ ✗',
      'فحص score >= 70: 75 >= 70 — صحيح ✓',
      'تنفيذ: طباعة "جيد"',
    ]
    currentDesc.value = descs[s - 1] ?? currentDesc.value
  } else if (activeExample.value === 'فرز فقاعي') {
    const pass = Math.floor(s / 4)
    const i = s % 4
    sortPass.value = pass
    sortI.value = i
    const arr = [...sortArr.value]
    if (arr[i] > arr[i + 1]) {
      [arr[i], arr[i + 1]] = [arr[i + 1], arr[i]]
      sortArr.value = arr
      currentDesc.value = `تبديل arr[${i}]=${arr[i+1]} و arr[${i+1}]=${arr[i]}`
    } else {
      currentDesc.value = `arr[${i}]=${arr[i]} ≤ arr[${i+1}]=${arr[i+1]} — لا تبديل`
    }
    variables.value = [
      { name: 'pass', value: String(pass), changed: true },
      { name: 'j', value: String(i), changed: true },
    ]
  } else if (activeExample.value === 'فيبوناتشي') {
    if (fibSeq.value.length <= s + 1) {
      const len = fibSeq.value.length
      fibSeq.value.push(fibSeq.value[len - 1] + fibSeq.value[len - 2])
    }
    const len = fibSeq.value.length
    variables.value = [
      { name: 'a', value: String(fibSeq.value[len - 2]), changed: false },
      { name: 'b', value: String(fibSeq.value[len - 1]), changed: true },
    ]
    currentDesc.value = `F(${len - 1}) = ${fibSeq.value[len - 2]} + ${fibSeq.value[len - 3] ?? 0} = ${fibSeq.value[len - 1]}`
  } else if (activeExample.value === 'مكدس Stack') {
    const op = stackOpsAll[s - 1]
    if (op) {
      stackOps.value.push(op)
      if (op.type === 'push') {
        stackItems.value.push({ id: s, val: op.val })
      } else {
        stackItems.value.pop()
      }
      const top = stackItems.value.length > 0 ? stackItems.value[stackItems.value.length - 1].val : '—'
      variables.value = [
        { name: 'stack', value: '[' + stackItems.value.map(x => x.val).join(',') + ']', changed: true },
        { name: 'top', value: String(top), changed: true },
      ]
      currentDesc.value = op.type === 'push' ? `push(${op.val}) — إضافة للقمة` : `pop() → ${op.val} — إزالة من القمة`
    }
  }
}

function goStart() { currentStep.value = 0; playing.value = false; resetAnimState() }
function goEnd() { currentStep.value = totalSteps.value; playing.value = false }
function goPrev() { if (currentStep.value > 0) { currentStep.value--; updateState() } }
function goNext() { if (currentStep.value < totalSteps.value) { currentStep.value++; updateState() } }
function togglePlay() { playing.value = !playing.value }

function resetAnimState() {
  arrFound.value = false
  arrFoundIdx.value = -1
  callStack.value = []
  fibSeq.value = [0, 1]
  stackItems.value = []
  stackOps.value = []
}

function runCompare() {
  compareRunning.value = !compareRunning.value
  if (compareRunning.value) {
    bubbleOps.value = 0
    quickOps.value = 0
    compareStep.value = 0
    compareTimer = setInterval(() => {
      compareStep.value++
      bubbleOps.value += 3
      quickOps.value += 1
      if (compareStep.value >= 20) {
        compareRunning.value = false
        clearInterval(compareTimer)
      }
    }, 400)
  } else {
    clearInterval(compareTimer)
  }
}

function selectChallenge(c: any) {
  loadExample('حلقة for')
  code.value = c.example
  codeLines.value = c.example.split('\n').length
  activeTab.value = 'editor'
  if (!c.solved) {
    c.solved = true
    totalPoints.value += c.pts
  }
}

function askAI() {
  if (!aiQuestion.value.trim()) return
  const q = aiQuestion.value
  aiChat.value.push({ role: 'user', text: q })
  aiQuestion.value = ''
  setTimeout(() => {
    let answer = 'سؤال رائع! '
    if (q.includes('حلقة') || q.includes('for')) {
      answer += 'الحلقة تكرر الكود عدة مرات. المتغير i يزيد بمقدار 1 في كل دورة حتى يصل للحد الأقصى.'
    } else if (q.includes('دالة') || q.includes('function')) {
      answer += 'الدالة هي كتلة كود يمكن استدعاؤها بأسماء مختلفة. تستقبل مدخلات وترجع مخرجات.'
    } else if (q.includes('مصفوفة') || q.includes('array')) {
      answer += 'المصفوفة تخزن عدة قيم في متغير واحد. كل عنصر له موقع يبدأ من الصفر.'
    } else if (q.includes('مكدس') || q.includes('stack')) {
      answer += 'المكدس يعمل بمبدأ LIFO — آخر عنصر يدخل هو أول عنصر يخرج، مثل كومة الصحون.'
    } else {
      answer += 'يمكنني مساعدتك في فهم أي خطوة من خطوات الكود. اسأل عن متغير معين أو عملية محددة!'
    }
    aiChat.value.push({ role: 'ai', text: answer })
    nextTick(() => {
      const el = aiMessages.value as any
      if (el) el.scrollTop = el.scrollHeight
    })
  }, 600)
}
</script>

<style scoped>
@keyframes scan { 0% { top: -2px } 100% { top: 100% } }
@keyframes glow-pulse { 0%,100% { opacity:.4 } 50% { opacity:.9 } }
@keyframes title-glow { 0%,100% { text-shadow:0 0 8px #7F77DD } 50% { text-shadow:0 0 28px #7F77DD,0 0 55px #534AB7 } }
@keyframes ring-spin { from { transform:rotate(0deg) } to { transform:rotate(360deg) } }
@keyframes ring-spin-r { from { transform:rotate(0deg) } to { transform:rotate(-360deg) } }
@keyframes step-pop { 0% { transform:scale(.8);opacity:0 } 100% { transform:scale(1);opacity:1 } }
@keyframes robot-walk { 0%,100% { transform:translateY(0) } 50% { transform:translateY(-4px) } }
@keyframes bar-glow { 0%,100% { filter:brightness(1) } 50% { filter:brightness(1.4) } }
@keyframes fib-appear { from { transform:scale(0);opacity:0 } to { transform:scale(1);opacity:1 } }

*{ box-sizing:border-box; margin:0; padding:0; }
.app { width:100vw; height:100vh; overflow:hidden; background:#07071a; }

/* SPLASH */
.splash { position:fixed;inset:0;z-index:100;background:#07071a;display:flex;align-items:center;justify-content:center;overflow:hidden; }
.splash-glow-purple { position:absolute;width:600px;height:600px;border-radius:50%;background:radial-gradient(circle,rgba(127,119,221,.22) 0%,transparent 70%);top:-150px;left:-150px;animation:glow-pulse 3s ease-in-out infinite; }
.splash-glow-teal { position:absolute;width:500px;height:500px;border-radius:50%;background:radial-gradient(circle,rgba(29,158,117,.16) 0%,transparent 70%);bottom:-100px;right:-100px;animation:glow-pulse 4s ease-in-out infinite reverse; }
.splash-content { display:flex;flex-direction:column;align-items:center;gap:20px;position:relative;z-index:2; }
.splash-logo { position:relative;width:90px;height:90px;display:flex;align-items:center;justify-content:center; }
.logo-ring { position:absolute;border-radius:50%;border:1.5px solid transparent; }
.ring1 { width:90px;height:90px;border-top-color:#7F77DD;border-right-color:#7F77DD;animation:ring-spin 2s linear infinite; }
.ring2 { width:68px;height:68px;border-bottom-color:#5DCAA5;border-left-color:#5DCAA5;animation:ring-spin-r 1.5s linear infinite; }
.ring3 { width:48px;height:48px;border-top-color:#EF9F27;animation:ring-spin 3s linear infinite; }
.logo-icon { font-size:20px;color:#a8a3f7;font-weight:700;font-family:monospace; }
.splash-title { font-size:30px;font-weight:700;letter-spacing:.22em;color:#7F77DD;animation:title-glow 2s ease-in-out infinite;font-family:'Segoe UI',sans-serif; }
.splash-sub { font-size:13px;color:rgba(200,196,255,.45);font-family:'Segoe UI',sans-serif; }
.splash-bar { width:280px;height:3px;background:rgba(127,119,221,.15);border-radius:2px;overflow:hidden; }
.splash-fill { height:3px;background:linear-gradient(90deg,#534AB7,#7F77DD,#5DCAA5);border-radius:2px;transition:width .15s ease; }
.splash-pct { font-size:12px;color:rgba(127,119,221,.4);font-family:monospace; }

/* TRANSITIONS */
.splash-fade-leave-active { transition:opacity .8s ease,transform .8s ease; }
.splash-fade-leave-to { opacity:0;transform:scale(1.04); }
.app-fade-enter-active { transition:opacity .6s ease .2s; }
.app-fade-enter-from { opacity:0; }
.ai-slide-enter-active,.ai-slide-leave-active { transition:all .3s ease; }
.ai-slide-enter-from,.ai-slide-leave-to { transform:translateX(100%);opacity:0; }
.var-anim-enter-active,.var-anim-leave-active { transition:all .3s ease; }
.var-anim-enter-from { transform:translateX(20px);opacity:0; }
.stack-item-enter-active,.stack-item-leave-active { transition:all .4s ease; }
.stack-item-enter-from { transform:translateY(-20px);opacity:0; }
.stack-item-leave-to { transform:translateY(20px);opacity:0; }

/* MAIN APP */
.main-app { width:100%;height:100%;display:flex;flex-direction:column;position:relative;font-family:'Segoe UI',sans-serif;color:#c8c4ff; }
.glow-purple { position:absolute;width:500px;height:500px;border-radius:50%;background:radial-gradient(circle,rgba(127,119,221,.12) 0%,transparent 70%);top:-120px;left:-120px;pointer-events:none;animation:glow-pulse 4s ease-in-out infinite; }
.glow-teal { position:absolute;width:400px;height:400px;border-radius:50%;background:radial-gradient(circle,rgba(29,158,117,.09) 0%,transparent 70%);bottom:-80px;right:-80px;pointer-events:none;animation:glow-pulse 5s ease-in-out infinite reverse; }
.scanline { position:absolute;left:0;right:0;height:2px;background:linear-gradient(90deg,transparent,rgba(127,119,221,.1),transparent);animation:scan 8s linear infinite;pointer-events:none;z-index:10; }

/* TITLEBAR */
.titlebar { display:flex;align-items:center;gap:10px;padding:10px 18px;background:rgba(255,255,255,.022);border-bottom:1px solid rgba(127,119,221,.1);position:relative;z-index:5;-webkit-app-region:drag; }
.dots { display:flex;gap:6px;-webkit-app-region:no-drag; }
.dot { width:12px;height:12px;border-radius:50%;cursor:pointer;transition:filter .2s; }
.dot:hover { filter:brightness(1.4); }
.app-title { font-size:13px;font-weight:700;letter-spacing:.15em;color:#7F77DD;animation:title-glow 3s ease-in-out infinite;margin-left:10px; }
.titlebar-tabs { display:flex;gap:4px;margin-left:24px;-webkit-app-region:no-drag; }
.ttab { font-size:11px;padding:4px 14px;border-radius:6px;cursor:pointer;color:rgba(200,196,255,.38);transition:all .2s; }
.ttab:hover { color:#c8c4ff;background:rgba(127,119,221,.08); }
.ttab.ton { background:rgba(127,119,221,.16);color:#a8a3f7; }
.app-ver { font-size:11px;color:rgba(127,119,221,.22);margin-left:auto; }

/* BODY */
.body { display:flex;flex:1;overflow:hidden;position:relative;z-index:2; }

/* SIDEBAR */
.sidebar { width:210px;padding:12px 0;background:rgba(255,255,255,.016);border-right:1px solid rgba(127,119,221,.09);display:flex;flex-direction:column;gap:1px;overflow-y:auto; }
.s-label { font-size:9px;letter-spacing:.12em;text-transform:uppercase;color:rgba(127,119,221,.32);padding:6px 14px 3px; }
.s-item { display:flex;align-items:center;gap:8px;padding:7px 14px;font-size:12px;color:rgba(200,196,255,.42);cursor:pointer;border-left:2px solid transparent;transition:all .2s; }
.s-item:hover { color:#c8c4ff;background:rgba(127,119,221,.055); }
.s-item.active { color:#a8a3f7;background:rgba(127,119,221,.09);border-left-color:#7F77DD; }
.s-dot { width:6px;height:6px;border-radius:50%;flex-shrink:0; }
.s-divider { border-top:1px solid rgba(127,119,221,.065);margin:7px 0; }
.e-badge { font-size:9px;font-weight:600;padding:1px 6px;border-radius:10px;margin-left:auto; }

/* MAIN */
.main { flex:1;display:flex;flex-direction:column;gap:10px;padding:12px;overflow:hidden; }
.tab-content { display:flex;flex-direction:column;gap:10px;flex:1;overflow-y:auto; }

/* EDITOR */
.editor-box { background:rgba(255,255,255,.022);border:1px solid rgba(127,119,221,.12);border-radius:10px;overflow:hidden;display:flex;flex-direction:column;min-height:160px;max-height:280px; }
.editor-tabs { display:flex;align-items:center;gap:4px;padding:6px 10px;background:rgba(127,119,221,.05);border-bottom:1px solid rgba(127,119,221,.09); }
.etab { font-size:11px;padding:3px 12px;border-radius:4px;color:rgba(200,196,255,.32);cursor:pointer;transition:all .2s; }
.etab.active { background:rgba(127,119,221,.18);color:#a8a3f7; }
.run-btn { margin-left:auto;display:flex;align-items:center;gap:5px;font-size:11px;padding:3px 12px;border-radius:6px;background:rgba(29,158,117,.13);border:1px solid rgba(29,158,117,.25);color:#5DCAA5;cursor:pointer;transition:all .2s; }
.run-btn:hover { background:rgba(29,158,117,.24); }
.run-dot { width:6px;height:6px;border-radius:50%;background:#5DCAA5;animation:glow-pulse 1s infinite; }
.editor-body { display:flex;flex:1;overflow:hidden; }
.line-nums { display:flex;flex-direction:column;padding:12px 8px;background:rgba(0,0,0,.12);border-right:1px solid rgba(127,119,221,.07);font-family:monospace;font-size:12px;color:rgba(127,119,221,.22);line-height:1.8;min-width:32px;text-align:right; }
.ln-active { color:#7F77DD !important; }
.code-input { flex:1;background:transparent;border:none;outline:none;color:#c8c4ff;font-family:'Consolas',monospace;font-size:13px;line-height:1.8;padding:12px 14px;resize:none;direction:ltr; }
.code-input::placeholder { color:rgba(127,119,221,.18); }

/* PANELS */
.panels { display:grid;grid-template-columns:1fr 1fr;gap:10px; }
.panel { background:rgba(255,255,255,.022);border-radius:10px;padding:10px 14px; }
.panel-teal { border:1px solid rgba(29,158,117,.16); }
.panel-amber { border:1px solid rgba(239,159,39,.16); }
.panel-title { font-size:9px;letter-spacing:.1em;text-transform:uppercase;margin-bottom:10px; }
.var-row { display:flex;justify-content:space-between;align-items:center;margin-bottom:6px; }
.var-name { font-size:11px;color:rgba(200,196,255,.38);font-family:monospace; }
.var-val { font-size:12px;font-weight:500;background:rgba(127,119,221,.12);color:#a8a3f7;padding:2px 10px;border-radius:4px;border:1px solid rgba(127,119,221,.18);font-family:monospace;transition:all .3s; }
.var-val.changed { background:rgba(29,158,117,.12);color:#5DCAA5;border-color:rgba(29,158,117,.25); }
.empty-msg { font-size:11px;color:rgba(127,119,221,.2); }
.progress-row { display:flex;align-items:center;gap:8px;margin-bottom:8px; }
.step-txt { font-size:10px;color:rgba(239,159,39,.45);white-space:nowrap; }
.progress-track { flex:1;height:3px;background:rgba(239,159,39,.09);border-radius:2px; }
.progress-fill { height:3px;border-radius:2px;background:linear-gradient(90deg,#854F0B,#EF9F27);transition:width .4s ease; }
.current-line { font-size:11px;color:rgba(239,159,39,.55);line-height:1.6; }

/* ANIM PANEL */
.anim-panel { background:rgba(255,255,255,.018);border:1px solid rgba(127,119,221,.1);border-radius:10px;padding:12px 14px;min-height:120px; }
.anim-title { font-size:10px;color:rgba(127,119,221,.45);letter-spacing:.08em;margin-bottom:12px; }
.anim-stage { overflow-x:auto; }

/* FOR LOOP ANIM */
.robot-track { position:relative;height:90px;display:flex;align-items:flex-end;gap:8px;padding:0 10px; }
.robot { position:absolute;bottom:40px;transition:left .5s ease;text-align:center;animation:robot-walk 1s ease-in-out infinite; }
.robot-head { font-family:monospace;font-size:16px;color:#7F77DD;font-weight:700;background:rgba(127,119,221,.15);border:1px solid rgba(127,119,221,.3);border-radius:6px;padding:2px 6px; }
.robot-body { width:24px;height:14px;background:rgba(127,119,221,.2);border-radius:3px;margin:2px auto 0; }
.robot-bubble { position:absolute;top:-28px;left:50%;transform:translateX(-50%);font-size:10px;background:#7F77DD;color:#fff;padding:2px 6px;border-radius:4px;white-space:nowrap; }
.robot-bubble::after { content:'';position:absolute;bottom:-4px;left:50%;transform:translateX(-50%);border:4px solid transparent;border-top-color:#7F77DD;border-bottom:none; }
.track-step { width:52px;height:36px;border-radius:8px;border:1px solid rgba(127,119,221,.15);background:rgba(127,119,221,.04);display:flex;align-items:center;justify-content:center;font-size:14px;font-weight:700;font-family:monospace;color:rgba(200,196,255,.3);transition:all .4s;flex-shrink:0; }
.track-step.ts-active { border-color:rgba(127,119,221,.5);background:rgba(127,119,221,.15);color:#a8a3f7;transform:scale(1.1); }
.track-step.ts-done { border-color:rgba(29,158,117,.4);background:rgba(29,158,117,.12);color:#5DCAA5; }
.output-log { display:flex;align-items:center;gap:6px;margin-top:8px;font-family:monospace;font-size:12px; }
.log-label { color:rgba(127,119,221,.4);font-size:10px; }
.log-num { color:#5DCAA5;background:rgba(29,158,117,.12);padding:1px 8px;border-radius:4px;animation:step-pop .3s ease; }

/* RECURSIVE ANIM */
.anim-fn { display:flex;flex-direction:column;gap:4px; }
.stack-frame { background:rgba(127,119,221,.08);border:1px solid rgba(127,119,221,.15);border-radius:6px;padding:6px 12px;display:flex;justify-content:space-between;align-items:center;font-size:11px;transition:all .3s; }
.stack-frame.frame-active { background:rgba(127,119,221,.2);border-color:#7F77DD;color:#a8a3f7; }
.frame-name { font-family:monospace;color:#7F77DD; }
.frame-val { font-family:monospace;color:rgba(200,196,255,.4); }
.stack-label { font-size:9px;color:rgba(127,119,221,.3);text-align:center;margin-top:4px; }

/* ARRAY ANIM */
.anim-arr { display:flex;flex-direction:column;gap:8px; }
.arr-row { display:flex;gap:8px; }
.arr-box { display:flex;flex-direction:column;align-items:center;gap:3px;padding:8px 10px;border-radius:8px;border:1px solid rgba(127,119,221,.13);background:rgba(127,119,221,.04);transition:all .4s;min-width:52px; }
.arr-box.arr-active { background:rgba(239,159,39,.14);border-color:#EF9F27;transform:scale(1.1); }
.arr-box.arr-done { background:rgba(127,119,221,.08);border-color:rgba(127,119,221,.2); }
.arr-box.arr-found { background:rgba(29,158,117,.18);border-color:#5DCAA5;transform:scale(1.15);animation:bar-glow .8s ease-in-out infinite; }
.arr-idx { font-size:9px;color:rgba(200,196,255,.28); }
.arr-val { font-size:16px;font-weight:700;font-family:monospace;color:#a8a3f7; }
.arr-pointer { height:20px; }
.ptr-arrow { display:inline-block;color:#EF9F27;font-size:14px;transition:margin-left .4s ease; }
.search-status { font-size:11px;color:rgba(200,196,255,.4);margin-top:4px; }

/* IF ANIM */
.anim-if { display:flex;flex-direction:column;align-items:flex-start;gap:2px;position:relative;padding-left:50px; }
.if-road { display:flex;flex-direction:column;gap:4px;position:relative; }
.if-car { position:absolute;left:-36px;font-size:18px;transition:top .5s ease; }
.if-node { display:flex;align-items:center;justify-content:space-between;font-size:12px;padding:7px 14px;border-radius:6px;border:1px solid rgba(127,119,221,.18);background:rgba(127,119,221,.06);color:rgba(200,196,255,.45);font-family:monospace;transition:all .4s;min-width:200px; }
.if-node.node-active { border-color:#7F77DD;color:#a8a3f7;background:rgba(127,119,221,.18); }
.if-node.node-pass { border-color:#5DCAA5;background:rgba(29,158,117,.14);color:#5DCAA5; }
.if-node.node-fail { border-color:rgba(240,149,149,.3);background:rgba(240,149,149,.07);color:rgba(240,149,149,.5);text-decoration:line-through; }
.node-result { font-size:14px; }
.if-outcome { font-size:13px;font-weight:600;color:#5DCAA5;padding:7px 14px;border-radius:6px;background:rgba(29,158,117,.14);border:1px solid rgba(29,158,117,.28);animation:step-pop .4s ease; }

/* SORT ANIM */
.anim-sort { display:flex;flex-direction:column;gap:8px; }
.sort-bars { display:flex;align-items:flex-end;gap:6px;height:100px; }
.sort-bar { display:flex;flex-direction:column;justify-content:flex-end;align-items:center;width:32px;border-radius:6px 6px 0 0;background:rgba(127,119,221,.2);border:1px solid rgba(127,119,221,.25);transition:all .4s ease;position:relative; }
.sort-bar.bar-active { background:rgba(239,159,39,.3);border-color:#EF9F27;animation:bar-glow .6s ease-in-out infinite; }
.sort-bar.bar-sorted { background:rgba(29,158,117,.2);border-color:#5DCAA5; }
.bar-val { font-size:10px;font-weight:600;font-family:monospace;color:rgba(200,196,255,.6);padding-bottom:4px; }
.bar-val.small { font-size:9px; }
.sort-info { font-size:11px;color:rgba(239,159,39,.5); }

/* FIB ANIM */
.anim-fib { display:flex;flex-direction:column;gap:10px; }
.fib-row { display:flex;gap:6px;flex-wrap:wrap; }
.fib-box { display:flex;flex-direction:column;align-items:center;gap:3px;padding:6px 10px;border-radius:8px;border:1px solid rgba(127,119,221,.13);background:rgba(127,119,221,.05);transition:all .4s;animation:fib-appear .4s ease; }
.fib-box.fib-active { border-color:#7F77DD;background:rgba(127,119,221,.2);transform:scale(1.1); }
.fib-idx { font-size:9px;color:rgba(200,196,255,.3); }
.fib-val { font-size:14px;font-weight:700;font-family:monospace;color:#a8a3f7; }
.fib-formula { font-size:11px;color:rgba(239,159,39,.6);font-family:monospace;background:rgba(239,159,39,.06);padding:6px 10px;border-radius:6px;border:1px solid rgba(239,159,39,.12); }

/* STACK ANIM */
.anim-stack { display:flex;gap:20px; }
.stack-visual { display:flex;gap:20px;align-items:flex-end; }
.stack-tower { display:flex;flex-direction:column-reverse;gap:2px;min-width:80px;max-height:140px;overflow:hidden; }
.stack-block { padding:6px 14px;border-radius:4px;border:1px solid rgba(127,119,221,.25);background:rgba(127,119,221,.12);font-family:monospace;font-size:12px;color:#a8a3f7;text-align:center;transition:all .3s; }
.stack-block.stack-top { background:rgba(127,119,221,.28);border-color:#7F77DD;color:#c8c4ff; }
.stack-base { font-size:9px;color:rgba(127,119,221,.3);text-align:center;border-top:2px solid rgba(127,119,221,.3);padding-top:4px;margin-top:4px; }
.stack-ops { display:flex;flex-direction:column;gap:4px;justify-content:flex-end; }
.op-log { font-size:10px;font-family:monospace;padding:3px 8px;border-radius:4px; }
.op-push { color:#5DCAA5;background:rgba(29,158,117,.1); }
.op-pop { color:#F0997B;background:rgba(240,149,149,.1); }

.anim-placeholder { font-size:12px;color:rgba(127,119,221,.22);padding:20px 0; }

/* CONTROLS */
.controls { display:flex;align-items:center;gap:8px;padding:10px 14px;background:rgba(255,255,255,.016);border:1px solid rgba(127,119,221,.09);border-radius:10px; }
.btn { font-size:12px;padding:5px 14px;border-radius:6px;background:rgba(127,119,221,.1);border:1px solid rgba(127,119,221,.18);color:#a8a3f7;cursor:pointer;transition:all .2s; }
.btn:hover { background:rgba(127,119,221,.22);border-color:rgba(127,119,221,.38); }
.btn.play { background:rgba(29,158,117,.12);border-color:rgba(29,158,117,.25);color:#5DCAA5; }
.btn.play:hover { background:rgba(29,158,117,.24); }
.speed-label { font-size:11px;color:rgba(127,119,221,.38);margin-left:auto; }
.speed-slider { width:80px;accent-color:#7F77DD; }
.speed-val { font-size:11px;color:rgba(127,119,221,.45);min-width:20px; }

/* COMPARE */
.compare-header { font-size:13px;color:rgba(200,196,255,.55);margin-bottom:12px; }
.compare-grid { display:grid;grid-template-columns:1fr auto 1fr;gap:14px;align-items:start;margin-bottom:14px; }
.compare-box { display:flex;flex-direction:column;gap:8px; }
.compare-title { font-size:11px;font-weight:600;margin-bottom:4px; }
.compare-anim { background:rgba(255,255,255,.02);border:1px solid rgba(127,119,221,.1);border-radius:8px;padding:10px;height:90px;display:flex;align-items:flex-end; }
.sort-bars.mini { gap:4px; }
.compare-stat { font-size:11px;color:rgba(200,196,255,.4);font-family:monospace; }
.compare-vs { font-size:18px;font-weight:700;color:rgba(127,119,221,.25);align-self:center; }
.big-btn { font-size:13px;padding:10px 28px;border-radius:8px;background:rgba(29,158,117,.13);border:1px solid rgba(29,158,117,.25);color:#5DCAA5;cursor:pointer;transition:all .2s; }
.big-btn:hover { background:rgba(29,158,117,.24); }
.compare-result { margin-top:10px;font-size:12px;padding:8px 14px;background:rgba(29,158,117,.08);border-radius:8px;border:1px solid rgba(29,158,117,.15); }

/* CHALLENGES */
.challenges-header { display:flex;justify-content:space-between;align-items:center;margin-bottom:12px; }
.challenges-header span { font-size:13px;color:rgba(200,196,255,.55); }
.points-badge { font-size:12px;font-weight:600;padding:3px 12px;border-radius:20px;background:rgba(239,159,39,.15);color:#EF9F27;border:1px solid rgba(239,159,39,.25); }
.challenge-list { display:flex;flex-direction:column;gap:8px; }
.challenge-card { background:rgba(255,255,255,.022);border:1px solid rgba(127,119,221,.1);border-radius:10px;padding:12px 14px;cursor:pointer;transition:all .2s; }
.challenge-card:hover { border-color:rgba(127,119,221,.28);background:rgba(127,119,221,.055); }
.challenge-card.solved { border-color:rgba(29,158,117,.28);background:rgba(29,158,117,.055); }
.c-top { display:flex;align-items:center;gap:8px;margin-bottom:6px; }
.c-title { font-size:13px;color:rgba(200,196,255,.75);font-weight:500; }
.c-badge { font-size:10px;font-weight:600;padding:2px 8px;border-radius:10px; }
.c-pts { font-size:11px;color:rgba(239,159,39,.55);margin-left:auto; }
.c-desc { font-size:11px;color:rgba(200,196,255,.38);margin-bottom:8px;line-height:1.6; }
.c-example { background:rgba(0,0,0,.2);border-radius:6px;padding:6px 10px;margin-bottom:6px; }
.c-example code { font-size:10px;font-family:monospace;color:rgba(200,196,255,.45);white-space:pre;direction:ltr;display:block; }
.c-solved { font-size:11px;color:#5DCAA5;font-weight:500; }

/* AI PANEL */
.ai-panel { width:230px;background:rgba(255,255,255,.022);border-left:1px solid rgba(127,119,221,.1);display:flex;flex-direction:column;padding:12px;gap:10px; }
.ai-title { font-size:11px;color:rgba(127,119,221,.5);letter-spacing:.08em; }
.ai-messages { flex:1;display:flex;flex-direction:column;gap:8px;overflow-y:auto;max-height:400px; }
.ai-msg { font-size:11px;color:rgba(200,196,255,.55);background:rgba(127,119,221,.07);padding:8px 10px;border-radius:8px;line-height:1.6;direction:rtl; }
.ai-msg.ai-user { background:rgba(29,158,117,.08);color:rgba(200,196,255,.7);text-align:right; }
.ai-input-row { display:flex;gap:6px; }
.ai-input { flex:1;background:rgba(255,255,255,.04);border:1px solid rgba(127,119,221,.18);border-radius:6px;color:#c8c4ff;font-size:11px;padding:6px 8px;outline:none;direction:rtl; }
.ai-send { padding:6px 10px;border-radius:6px;background:rgba(127,119,221,.18);border:1px solid rgba(127,119,221,.28);color:#a8a3f7;cursor:pointer;transition:all .2s; }
.ai-send:hover { background:rgba(127,119,221,.3); }
</style>
