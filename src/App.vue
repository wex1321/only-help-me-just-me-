<template>
  <div class="app" :data-theme="appSettings.theme" :dir="appSettings.lang === 'ar' ? 'rtl' : 'ltr'">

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
          <div class="splash-sub">{{ t('subtitle') }}</div>
          <div class="splash-bar"><div class="splash-fill" :style="{ width: loadPct + '%' }"></div></div>
          <div class="splash-pct">{{ Math.round(loadPct) }}%</div>
        </div>
      </div>
    </transition>

    <!-- التطبيق الرئيسي -->
    <transition name="app-fade">
      <div v-if="!showSplash" class="main-app">
        <div class="glow-purple" v-if="appSettings.glow"></div>
        <div class="glow-teal" v-if="appSettings.glow"></div>
        <div class="scanline" v-if="appSettings.scanline"></div>

        <!-- شريط العنوان -->
        <div class="titlebar">
          <div class="dots">
            <span class="dot" style="background:#F09595"></span>
            <span class="dot" style="background:#EF9F27"></span>
            <span class="dot" style="background:#5DCAA5"></span>
          </div>
          <span class="app-title">CODE VISION</span>
          <div class="titlebar-tabs">
            <span class="ttab" :class="{ton: activeTab==='editor'}"     @click="activeTab='editor'">{{ t('editor') }}</span>
            <span class="ttab" :class="{ton: activeTab==='compare'}"    @click="activeTab='compare'">{{ t('compare') }}</span>
            <span class="ttab" :class="{ton: activeTab==='challenges'}" @click="activeTab='challenges'">{{ t('challenges') }}</span>
            <span class="ttab" :class="{ton: activeTab==='bigo'}"       @click="activeTab='bigo'">Big O</span>
            <span class="ttab settings-ttab" :class="{ton: activeTab==='settings'}" @click="activeTab='settings'">⚙</span>
          </div>
          <span class="app-ver">v0.2</span>
        </div>

        <!-- الجسم -->
        <div class="body">

          <!-- ===== الشريط الجانبي ===== -->
          <div class="sidebar">
            <div class="s-label">{{ t('files') }}</div>
            <div v-for="f in files" :key="f.name" class="s-item" :class="{active: activeFile===f.name}" @click="activeFile=f.name">
              <span class="s-dot" :style="{background:f.color}"></span>{{ f.name }}
            </div>

            <div class="s-divider"></div>
            <div class="s-label">{{ t('examples') }}</div>

            <!-- Python -->
            <div class="lang-group">
              <div class="lang-header" @click="toggleLang('py')">
                <span class="lang-badge py-badge">Py</span>
                <span>Python</span>
                <span class="lang-chevron" :class="{open: openLang.py}">▸</span>
              </div>
              <transition name="slide-down">
                <div v-if="openLang.py" class="lang-items">
                  <div v-for="e in pyVisible" :key="e.id" class="s-item s-sub"
                    :class="{active: activeExample===e.id}" @click="loadExample(e.id)">
                    <span class="s-dot" :style="{background:e.color}"></span>
                    <span class="ex-name">{{ t(e.labelKey) }}</span>
                    <span class="e-badge" :style="{background:e.color+'22',color:e.color}">Py</span>
                  </div>
                  <div class="more-btn" @click.stop="pyShowAll=!pyShowAll">
                    <span>{{ pyShowAll ? '▲ '+t('less') : '▼ '+t('more') }}</span>
                  </div>
                </div>
              </transition>
            </div>

            <!-- JavaScript -->
            <div class="lang-group">
              <div class="lang-header" @click="toggleLang('js')">
                <span class="lang-badge js-badge">JS</span>
                <span>JavaScript</span>
                <span class="lang-chevron" :class="{open: openLang.js}">▸</span>
              </div>
              <transition name="slide-down">
                <div v-if="openLang.js" class="lang-items">
                  <div v-for="e in jsVisible" :key="e.id" class="s-item s-sub"
                    :class="{active: activeExample===e.id}" @click="loadExample(e.id)">
                    <span class="s-dot" :style="{background:e.color}"></span>
                    <span class="ex-name">{{ t(e.labelKey) }}</span>
                    <span class="e-badge" :style="{background:e.color+'22',color:e.color}">JS</span>
                  </div>
                  <div v-if="jsExamples.length > JS_PREVIEW" class="more-btn" @click.stop="jsShowAll=!jsShowAll">
                    <span>{{ jsShowAll ? '▲ '+t('less') : '▼ '+t('more') }}</span>
                  </div>
                </div>
              </transition>
            </div>

            <!-- C++ -->
            <div class="lang-group">
              <div class="lang-header" @click="toggleLang('cpp')">
                <span class="lang-badge cpp-badge">C++</span>
                <span>C++</span>
                <span class="lang-chevron" :class="{open: openLang.cpp}">▸</span>
              </div>
              <transition name="slide-down">
                <div v-if="openLang.cpp" class="lang-items">
                  <div v-for="e in cppVisible" :key="e.id" class="s-item s-sub"
                    :class="{active: activeExample===e.id}" @click="loadExample(e.id)">
                    <span class="s-dot" :style="{background:e.color}"></span>
                    <span class="ex-name">{{ t(e.labelKey) }}</span>
                    <span class="e-badge" :style="{background:e.color+'22',color:e.color}">C++</span>
                  </div>
                  <div v-if="cppExamples.length > CPP_PREVIEW" class="more-btn" @click.stop="cppShowAll=!cppShowAll">
                    <span>{{ cppShowAll ? '▲ '+t('less') : '▼ '+t('more') }}</span>
                  </div>
                </div>
              </transition>
            </div>

            <!-- Java -->
            <div class="lang-group">
              <div class="lang-header" @click="toggleLang('java')">
                <span class="lang-badge java-badge">Java</span>
                <span>Java</span>
                <span class="lang-chevron" :class="{open: openLang.java}">▸</span>
              </div>
              <transition name="slide-down">
                <div v-if="openLang.java" class="lang-items">
                  <div v-for="e in javaVisible" :key="e.id" class="s-item s-sub"
                    :class="{active: activeExample===e.id}" @click="loadExample(e.id)">
                    <span class="s-dot" :style="{background:e.color}"></span>
                    <span class="ex-name">{{ t(e.labelKey) }}</span>
                    <span class="e-badge" :style="{background:e.color+'22',color:e.color}">Java</span>
                  </div>
                  <div v-if="javaExamples.length > JAVA_PREVIEW" class="more-btn" @click.stop="javaShowAll=!javaShowAll">
                    <span>{{ javaShowAll ? '▲ '+t('less') : '▼ '+t('more') }}</span>
                  </div>
                </div>
              </transition>
            </div>

            <div class="s-divider"></div>
            <div class="s-label">{{ t('features') }}</div>
            <div class="s-item" @click="showAI=!showAI">
              <span class="s-dot" style="background:#D85A30"></span>{{ t('aiAssist') }}
            </div>
          </div>

          <!-- ===== المحتوى الرئيسي ===== -->
          <div class="main">

            <!-- تبويب المحرر -->
            <div v-if="activeTab==='editor'" class="tab-content">
              <div class="editor-box">
                <div class="editor-tabs">
                  <span class="etab active">{{ activeFile }}</span>
                  <span class="etab">output</span>
                  <div class="run-btn" @click="runCode"><span class="run-dot"></span>{{ t('run') }}</div>
                </div>
                <div class="editor-body">
                  <div class="line-nums">
                    <span v-for="n in codeLines" :key="n" :class="{'ln-active': n-1===currentStep}">{{ n }}</span>
                  </div>
                  <textarea class="code-input" v-model="code" :placeholder="t('codePlaceholder')"
                    spellcheck="false" @input="updateLines"></textarea>
                </div>
              </div>

              <div class="panels">
                <div class="panel panel-teal">
                  <div class="panel-title" style="color:#5DCAA5">{{ t('variables') }}</div>
                  <transition-group name="var-anim" tag="div">
                    <div v-for="v in variables" :key="v.name" class="var-row">
                      <span class="var-name">{{ v.name }}</span>
                      <span class="var-val" :class="{changed: v.changed}">{{ v.value }}</span>
                    </div>
                  </transition-group>
                  <div v-if="!variables.length" class="empty-msg">{{ t('noVars') }}</div>
                </div>
                <div class="panel panel-amber">
                  <div class="panel-title" style="color:#EF9F27">{{ t('execProgress') }}</div>
                  <div class="progress-row">
                    <span class="step-txt">{{ t('step') }} {{ currentStep }} / {{ totalSteps }}</span>
                    <div class="progress-track"><div class="progress-fill" :style="{width: progressPct+'%'}"></div></div>
                  </div>
                  <div class="current-line">{{ currentDesc }}</div>
                </div>
              </div>

              <!-- لوحة الأنيميشن -->
              <div class="anim-panel" v-if="activeExample">
                <div class="anim-title">{{ t('visualScene') }} — {{ t(currentExLabel) }}</div>
                <div class="anim-stage">

                  <!-- حلقة for -->
                  <div v-if="activeExample==='py_for'" class="anim-for">
                    <div class="robot-track">
                      <div class="robot" :style="{left:(currentStep*18)+'%'}">
                        <div class="robot-head">&lt;/&gt;</div>
                        <div class="robot-body"></div>
                        <div class="robot-bubble" v-if="currentStep>0">i={{ currentStep }}</div>
                      </div>
                      <div v-for="n in 5" :key="n" class="track-step"
                        :class="{'ts-done':n<=currentStep,'ts-active':n===currentStep+1}">{{ n }}</div>
                    </div>
                    <div class="output-log">
                      <span class="log-label">output:</span>
                      <span v-for="n in currentStep" :key="n" class="log-num">{{ n }}</span>
                    </div>
                  </div>

                  <!-- مصفوفة وبحث -->
                  <div v-else-if="activeExample==='py_array'" class="anim-arr">
                    <div class="arr-row">
                      <div v-for="(val,idx) in arrValues" :key="idx" class="arr-box"
                        :class="{'arr-active':idx===currentStep-1,'arr-done':idx<currentStep-1,'arr-found':arrFound&&idx===arrFoundIdx}">
                        <div class="arr-idx">[{{ idx }}]</div>
                        <div class="arr-val">{{ val }}</div>
                      </div>
                    </div>
                    <div class="arr-pointer" v-if="currentStep>0">
                      <span class="ptr-arrow" :style="{marginLeft:((currentStep-1)*64)+'px'}">▲</span>
                    </div>
                    <div class="search-status">
                      <span v-if="arrFound" style="color:#5DCAA5">{{ t('found') }} {{ searchTarget }} [{{ arrFoundIdx }}]</span>
                      <span v-else style="color:#EF9F27">{{ t('searching') }} {{ searchTarget }}...</span>
                    </div>
                  </div>

                  <!-- فرز فقاعي -->
                  <div v-else-if="activeExample==='py_bubble'" class="anim-sort">
                    <div class="sort-bars">
                      <div v-for="(val,idx) in sortArr" :key="idx" class="sort-bar"
                        :class="{'bar-active':idx===sortI||idx===sortI+1,'bar-sorted':idx>=sortArr.length-sortPass}"
                        :style="{height:(val*8)+'px'}">
                        <span class="bar-val">{{ val }}</span>
                      </div>
                    </div>
                    <div class="sort-info">{{ t('pass') }} {{ sortPass }} — {{ t('comparing') }} [{{ sortI }}] {{ t('and') }} [{{ sortI+1 }}]</div>
                  </div>

                  <!-- دالة recursive -->
                  <div v-else-if="activeExample==='py_recursive'" class="anim-fn">
                    <div v-for="(frame,idx) in callStack" :key="idx" class="stack-frame"
                      :class="{'frame-active':idx===callStack.length-1}"
                      :style="{marginLeft:idx*20+'px'}">
                      <span class="frame-name">{{ frame.name }}</span>
                      <span class="frame-val">n={{ frame.n }} → {{ frame.result }}</span>
                    </div>
                    <div class="stack-label">Call Stack</div>
                  </div>

                  <!-- شرط if -->
                  <div v-else-if="activeExample==='py_if'" class="anim-if">
                    <div class="if-road">
                      <div class="if-car" :style="{top:currentStep*52+'px'}">🚗</div>
                      <div v-for="(cond,idx) in ifConditions" :key="idx" class="if-node"
                        :class="{'node-pass':currentStep>idx&&cond.result,'node-fail':currentStep>idx&&!cond.result,'node-active':currentStep===idx+1}">
                        <span>{{ cond.label }}</span>
                        <span v-if="currentStep>idx">{{ cond.result?'✓':'✗' }}</span>
                      </div>
                      <div class="if-outcome" v-if="currentStep>=ifConditions.length">
                        <span style="color:#5DCAA5">{{ ifOutcome }}</span>
                      </div>
                    </div>
                  </div>

                  <!-- فيبوناتشي -->
                  <div v-else-if="activeExample==='py_fib'" class="anim-fib">
                    <div class="fib-row">
                      <div v-for="(val,idx) in fibSeq" :key="idx" class="fib-box"
                        :class="{'fib-active':idx===fibSeq.length-1}">
                        <div class="fib-idx">F({{ idx }})</div>
                        <div class="fib-val">{{ val }}</div>
                      </div>
                    </div>
                    <div class="fib-formula" v-if="fibSeq.length>=3">
                      F({{ fibSeq.length-1 }}) = {{ fibSeq[fibSeq.length-2] }} + {{ fibSeq[fibSeq.length-3] }} = {{ fibSeq[fibSeq.length-1] }}
                    </div>
                  </div>

                  <!-- مكدس Stack -->
                  <div v-else-if="activeExample==='py_stack'" class="anim-stack">
                    <div class="stack-visual">
                      <div class="stack-tower">
                        <transition-group name="stack-item">
                          <div v-for="(item,idx) in stackItems" :key="item.id" class="stack-block"
                            :class="{'stack-top':idx===stackItems.length-1}">{{ item.val }}</div>
                        </transition-group>
                        <div class="stack-base">Stack</div>
                      </div>
                      <div class="stack-ops">
                        <div v-for="(op,idx) in stackOps" :key="idx" class="op-log"
                          :class="op.type==='push'?'op-push':'op-pop'">
                          {{ op.type==='push'?'⬆ push':'⬇ pop' }}({{ op.val }})
                        </div>
                      </div>
                    </div>
                  </div>

                  <!-- Linked List -->
                  <div v-else-if="activeExample==='py_ll'" class="anim-ll">
                    <div class="ll-row">
                      <div v-for="(node,idx) in llNodes" :key="idx" class="ll-wrap">
                        <div class="ll-node" :class="{'ll-active':idx===currentStep-1}">
                          <div class="ll-val">{{ node.val }}</div>
                          <div class="ll-next">{{ idx<llNodes.length-1?'next →':'null' }}</div>
                        </div>
                        <div class="ll-arrow" v-if="idx<llNodes.length-1">──▶</div>
                      </div>
                    </div>
                    <div class="ll-info">HEAD: {{ llNodes[0]?.val }} | size: {{ llNodes.length }}</div>
                  </div>

                  <!-- شجرة ثنائية -->
                  <div v-else-if="activeExample==='py_tree'" class="anim-tree">
                    <svg width="100%" height="190" viewBox="0 0 380 190">
                      <line x1="190" y1="32" x2="105" y2="88" stroke="rgba(127,119,221,.3)" stroke-width="1.5"/>
                      <line x1="190" y1="32" x2="275" y2="88" stroke="rgba(127,119,221,.3)" stroke-width="1.5"/>
                      <line x1="105" y1="88" x2="60"  y2="145" stroke="rgba(127,119,221,.3)" stroke-width="1.5"/>
                      <line x1="105" y1="88" x2="150" y2="145" stroke="rgba(127,119,221,.3)" stroke-width="1.5"/>
                      <line x1="275" y1="88" x2="230" y2="145" stroke="rgba(127,119,221,.3)" stroke-width="1.5"/>
                      <line x1="275" y1="88" x2="320" y2="145" stroke="rgba(127,119,221,.3)" stroke-width="1.5"/>
                      <g v-for="(node,i) in treeNodes" :key="i">
                        <circle :cx="node.x" :cy="node.y" r="21"
                          :fill="currentStep>=node.step?'rgba(127,119,221,.28)':'rgba(127,119,221,.05)'"
                          :stroke="currentStep===node.step?'#7F77DD':'rgba(127,119,221,.22)'"
                          stroke-width="1.5"/>
                        <text :x="node.x" :y="node.y+5" text-anchor="middle"
                          :fill="currentStep>=node.step?'#a8a3f7':'rgba(200,196,255,.25)'"
                          font-size="12" font-family="monospace" font-weight="700">{{ node.val }}</text>
                      </g>
                    </svg>
                    <div class="tree-path">In-order: {{ treeOrder.slice(0,currentStep).join(' → ') }}</div>
                  </div>

                  <!-- JS Promise -->
                  <div v-else-if="activeExample==='js_promise'" class="anim-promise">
                    <div v-for="(step,idx) in promiseSteps" :key="idx" class="p-step"
                      :class="{'p-pending':currentStep<=idx,'p-resolve':currentStep>idx&&step.ok,'p-reject':currentStep>idx&&!step.ok}">
                      <span class="p-icon">{{ currentStep>idx?(step.ok?'✓':'✗'):'⏳' }}</span>
                      <span class="p-label">{{ step.label }}</span>
                      <span class="p-val" v-if="currentStep>idx">{{ step.val }}</span>
                    </div>
                  </div>

                  <!-- JS Closure -->
                  <div v-else-if="activeExample==='js_closure'" class="anim-closure">
                    <div class="scope outer">
                      <div class="scope-title">Outer Scope</div>
                      <div class="scope-var" :class="{active:currentStep>=1}">count = {{ currentStep>=1?closureVal:'?' }}</div>
                      <div class="scope inner" :class="{active:currentStep>=2}">
                        <div class="scope-title">Inner Function</div>
                        <div class="scope-var" :class="{active:currentStep>=2}">count++ → {{ currentStep>=2?closureVal:'?' }}</div>
                      </div>
                    </div>
                    <div class="closure-out" v-if="currentStep>=2">output: {{ closureVal }}</div>
                  </div>

                  <!-- C++ Pointer -->
                  <div v-else-if="activeExample==='cpp_ptr'" class="anim-ptr">
                    <div class="mem-row">
                      <div v-for="(c,i) in memCells" :key="i" class="mem-cell"
                        :class="{'mem-active':i===currentStep-1,'mem-pointed':c.pointed}">
                        <div class="mem-addr">{{ c.addr }}</div>
                        <div class="mem-val">{{ c.val }}</div>
                        <div class="mem-lbl" v-if="c.label">{{ c.label }}</div>
                      </div>
                    </div>
                    <div class="ptr-row" v-if="currentStep>=2">
                      <span class="ptr-tag">ptr</span>
                      <span class="ptr-line">──────▶</span>
                      <span class="ptr-dest">{{ memCells[0]?.addr }}</span>
                    </div>
                  </div>

                  <!-- Java ArrayList -->
                  <div v-else-if="activeExample==='java_list'" class="anim-arr">
                    <div class="arr-row">
                      <div v-for="(val,idx) in javaList" :key="idx" class="arr-box arr-active">
                        <div class="arr-idx">[{{ idx }}]</div>
                        <div class="arr-val">{{ val }}</div>
                      </div>
                    </div>
                    <div class="search-status">ArrayList size: {{ javaList.length }}</div>
                  </div>

                  <div v-else class="anim-placeholder">{{ t('selectExample') }}</div>
                </div>
              </div>

              <!-- أزرار التحكم -->
              <div class="controls">
                <button class="btn" @click="goStart">⏮</button>
                <button class="btn" @click="goPrev">←</button>
                <button class="btn play" @click="togglePlay">{{ playing?'⏸':'▶' }}</button>
                <button class="btn" @click="goNext">→</button>
                <button class="btn" @click="goEnd">⏭</button>
                <span class="speed-label">{{ t('speed') }}</span>
                <input type="range" min="1" max="5" v-model="speed" class="speed-slider"/>
                <span class="speed-val">×{{ speed }}</span>
              </div>
            </div>

            <!-- تبويب المقارنة -->
            <div v-if="activeTab==='compare'" class="tab-content">
              <div class="compare-header">{{ t('compareTitle') }}</div>
              <div class="compare-grid">
                <div class="compare-box">
                  <div class="compare-title" style="color:#7F77DD">Bubble Sort O(n²)</div>
                  <div class="compare-anim">
                    <div class="sort-bars mini">
                      <div v-for="(val,idx) in bubbleArr" :key="idx" class="sort-bar"
                        :class="{'bar-active':idx===compareStep}" :style="{height:(val*6)+'px'}">
                        <span class="bar-val small">{{ val }}</span>
                      </div>
                    </div>
                  </div>
                  <div class="compare-stat">{{ t('ops') }}: {{ bubbleOps }}</div>
                </div>
                <div class="compare-vs">VS</div>
                <div class="compare-box">
                  <div class="compare-title" style="color:#5DCAA5">Quick Sort O(n log n)</div>
                  <div class="compare-anim">
                    <div class="sort-bars mini">
                      <div v-for="(val,idx) in quickArr" :key="idx" class="sort-bar"
                        :class="{'bar-active':idx===Math.floor(compareStep/2)}"
                        :style="{height:(val*6)+'px',background:'#5DCAA5'}">
                        <span class="bar-val small">{{ val }}</span>
                      </div>
                    </div>
                  </div>
                  <div class="compare-stat">{{ t('ops') }}: {{ quickOps }}</div>
                </div>
              </div>
              <button class="big-btn" @click="runCompare">
                {{ compareRunning ? '⏸ '+t('stop') : '▶ '+t('runCompare') }}
              </button>
              <div class="compare-result" v-if="compareStep>5">
                <span style="color:#5DCAA5">Quick Sort {{ t('faster') }} {{ Math.round((bubbleOps/quickOps)*10)/10 }}x</span>
              </div>
            </div>

            <!-- تبويب التحديات -->
            <div v-if="activeTab==='challenges'" class="tab-content">
              <div class="challenges-header">
                <span>{{ t('todayChallenges') }}</span>
                <span class="points-badge">{{ totalPoints }} {{ t('pts') }}</span>
              </div>
              <div class="challenge-list">
                <div v-for="c in challenges" :key="c.id" class="challenge-card"
                  :class="{solved:c.solved}" @click="selectChallenge(c)">
                  <div class="c-top">
                    <span class="c-title">{{ appSettings.lang==='ar' ? c.title : c.titleEn }}</span>
                    <span class="c-badge" :style="{background:c.color+'22',color:c.color}">
                      {{ appSettings.lang==='ar' ? c.level : c.levelEn }}
                    </span>
                    <span class="c-pts">+{{ c.pts }} {{ t('pts') }}</span>
                  </div>
                  <div class="c-desc">{{ appSettings.lang==='ar' ? c.desc : c.descEn }}</div>
                  <div class="c-example"><code>{{ c.example }}</code></div>
                  <div class="c-solved" v-if="c.solved">✓ {{ t('solved') }}</div>
                </div>
              </div>
            </div>

            <!-- تبويب Big O -->
            <div v-if="activeTab==='bigo'" class="tab-content">
              <div class="bigo-header">Big O Notation</div>
              <div class="bigo-grid">
                <div v-for="o in bigOData" :key="o.name" class="bigo-card" :class="o.cls">
                  <div class="bigo-name">{{ o.name }}</div>
                  <div class="bigo-desc">{{ appSettings.lang==='ar' ? o.ar : o.en }}</div>
                  <div class="bigo-ex">{{ o.example }}</div>
                  <div class="bigo-bar"><div class="bigo-fill" :style="{width:o.pct+'%',background:o.color}"></div></div>
                </div>
              </div>
            </div>

            <!-- ===== تبويب الإعدادات ===== -->
            <div v-if="activeTab==='settings'" class="tab-content">
              <div class="set-title">⚙ {{ t('settingsTitle') }}</div>

              <!-- اللغة -->
              <div class="set-section">
                <div class="set-sec-title">🌐 {{ t('language') }}</div>
                <div class="set-row">
                  <div class="set-opt" :class="{active:appSettings.lang==='ar'}" @click="appSettings.lang='ar'">
                    <span>🇸🇦</span><span>العربية</span>
                    <span class="set-check" v-if="appSettings.lang==='ar'">✓</span>
                  </div>
                  <div class="set-opt" :class="{active:appSettings.lang==='en'}" @click="appSettings.lang='en'">
                    <span>🇬🇧</span><span>English</span>
                    <span class="set-check" v-if="appSettings.lang==='en'">✓</span>
                  </div>
                </div>
              </div>

              <!-- الثيمات -->
              <div class="set-section">
                <div class="set-sec-title">🎨 {{ t('theme') }}</div>
                <div class="set-row themes-row">
                  <div v-for="th in themes" :key="th.id"
                    class="theme-card" :class="{active:appSettings.theme===th.id}"
                    @click="appSettings.theme=th.id">
                    <div class="theme-swatch" :style="{background:th.preview}"></div>
                    <span>{{ appSettings.lang==='ar' ? th.ar : th.en }}</span>
                    <span class="set-check" v-if="appSettings.theme===th.id">✓</span>
                  </div>
                </div>
              </div>

              <!-- سرعة الأنيميشن -->
              <div class="set-section">
                <div class="set-sec-title">⚡ {{ t('animSpeed') }}</div>
                <div class="speed-row">
                  <span class="sp-lbl">{{ t('slow') }}</span>
                  <input type="range" min="1" max="5" v-model="speed" class="speed-slider big"/>
                  <span class="sp-lbl">{{ t('fast') }}</span>
                  <span class="sp-val">×{{ speed }}</span>
                </div>
              </div>

              <!-- التأثيرات -->
              <div class="set-section">
                <div class="set-sec-title">✨ {{ t('effects') }}</div>
                <div class="toggles-list">
                  <div class="tog-row">
                    <span>{{ t('scanlineEff') }}</span>
                    <div class="tog" :class="{on:appSettings.scanline}" @click="appSettings.scanline=!appSettings.scanline">
                      <div class="tog-knob"></div>
                    </div>
                  </div>
                  <div class="tog-row">
                    <span>{{ t('glowEff') }}</span>
                    <div class="tog" :class="{on:appSettings.glow}" @click="appSettings.glow=!appSettings.glow">
                      <div class="tog-knob"></div>
                    </div>
                  </div>
                  <div class="tog-row">
                    <span>{{ t('autoPlay') }}</span>
                    <div class="tog" :class="{on:appSettings.autoPlay}" @click="appSettings.autoPlay=!appSettings.autoPlay">
                      <div class="tog-knob"></div>
                    </div>
                  </div>
                </div>
              </div>

              <div class="set-version">CODE VISION v0.2.0</div>
            </div>

          </div><!-- end main -->

          <!-- لوحة الذكاء الاصطناعي -->
          <transition name="ai-slide">
            <div v-if="showAI" class="ai-panel">
              <div class="ai-title">{{ t('aiAssist') }}</div>
              <div class="ai-messages" ref="aiMsgEl">
                <div v-for="(m,i) in aiChat" :key="i" class="ai-msg" :class="{'ai-user':m.role==='user'}">
                  {{ m.text }}
                </div>
              </div>
              <div class="ai-input-row">
                <input class="ai-input" v-model="aiQ" :placeholder="t('askCode')" @keyup.enter="askAI"/>
                <button class="ai-send" @click="askAI">↵</button>
              </div>
            </div>
          </transition>

        </div><!-- end body -->
      </div>
    </transition>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, reactive, onMounted, watch, nextTick } from 'vue'

// ═══════════════════════════════════════════
//  الإعدادات
// ═══════════════════════════════════════════
const appSettings = reactive({
  lang: 'ar',
  theme: 'dark',
  scanline: true,
  glow: true,
  autoPlay: false,
})

const themes = [
  { id:'dark',   ar:'داكن',      en:'Dark',   preview:'linear-gradient(135deg,#07071a 0%,#1a1040 100%)' },
  { id:'purple', ar:'بنفسجي',    en:'Purple', preview:'linear-gradient(135deg,#0d0520 0%,#2d0f4f 100%)' },
  { id:'teal',   ar:'تركوازي',   en:'Teal',   preview:'linear-gradient(135deg,#021a18 0%,#0a3530 100%)' },
  { id:'amber',  ar:'ذهبي',      en:'Amber',  preview:'linear-gradient(135deg,#160e00 0%,#2d1e00 100%)' },
  { id:'red',    ar:'أحمر داكن', en:'Red',    preview:'linear-gradient(135deg,#1a0505 0%,#3d0f0f 100%)' },
  { id:'light',  ar:'فاتح',      en:'Light',  preview:'linear-gradient(135deg,#f0f0f8 0%,#dcdcf0 100%)' },
]

// ═══════════════════════════════════════════
//  الترجمات
// ═══════════════════════════════════════════
const i18n: Record<string, Record<string, string>> = {
  ar: {
    subtitle:'مترجم الكود إلى مشاهد مرئية',
    editor:'المحرر', compare:'مقارنة', challenges:'تحديات', settingsTitle:'الإعدادات',
    files:'ملفات', examples:'أمثلة', features:'الميزات', aiAssist:'مساعد الذكاء',
    run:'تشغيل', codePlaceholder:'اكتب الكود هنا...',
    variables:'المتغيرات', noVars:'لا توجد متغيرات بعد',
    execProgress:'تقدم التنفيذ', step:'خطوة',
    visualScene:'المشهد المرئي', selectExample:'اختر مثالاً لرؤية الأنيميشن',
    speed:'السرعة', pass:'تمريرة', comparing:'مقارنة', and:'و',
    found:'✓ وجدنا', searching:'البحث عن',
    compareTitle:'مقارنة خوارزميتين', ops:'عمليات',
    stop:'إيقاف', runCompare:'تشغيل المقارنة', faster:'أسرع بـ',
    todayChallenges:'تحديات اليوم', pts:'نقطة', solved:'تم الحل',
    language:'اللغة', theme:'الثيم', animSpeed:'سرعة الأنيميشن',
    slow:'بطيء', fast:'سريع', effects:'التأثيرات',
    scanlineEff:'تأثير السكانلاين', glowEff:'توهج الألوان', autoPlay:'تشغيل تلقائي',
    more:'المزيد', less:'أقل', askCode:'اسأل عن الكود...',
    // مسميات الأمثلة
    lbl_py_for:'حلقة for',       lbl_py_recursive:'دالة recursive',
    lbl_py_array:'مصفوفة وبحث', lbl_py_if:'شرط if',
    lbl_py_bubble:'فرز فقاعي',  lbl_py_fib:'فيبوناتشي',
    lbl_py_stack:'مكدس Stack',  lbl_py_ll:'Linked List',
    lbl_py_tree:'شجرة ثنائية',  lbl_py_dict:'قاموس Dict',
    lbl_py_set:'مجموعة Set',
    lbl_js_promise:'Promise',    lbl_js_closure:'Closure',
    lbl_js_arrow:'Arrow Fn',     lbl_js_array:'Array Methods',
    lbl_cpp_ptr:'Pointer',       lbl_cpp_vec:'Vector',
    lbl_cpp_class:'Class',
    lbl_java_list:'ArrayList',   lbl_java_loop:'Enhanced For',
  },
  en: {
    subtitle:'Code to Visual Scenes',
    editor:'Editor', compare:'Compare', challenges:'Challenges', settingsTitle:'Settings',
    files:'Files', examples:'Examples', features:'Features', aiAssist:'AI Assistant',
    run:'Run', codePlaceholder:'Write code here...',
    variables:'Variables', noVars:'No variables yet',
    execProgress:'Execution Progress', step:'Step',
    visualScene:'Visual Scene', selectExample:'Select an example to see animation',
    speed:'Speed', pass:'Pass', comparing:'Comparing', and:'&',
    found:'✓ Found', searching:'Searching for',
    compareTitle:'Algorithm Comparison', ops:'Ops',
    stop:'Stop', runCompare:'Run Comparison', faster:'faster by',
    todayChallenges:"Today's Challenges", pts:'pts', solved:'Solved',
    language:'Language', theme:'Theme', animSpeed:'Animation Speed',
    slow:'Slow', fast:'Fast', effects:'Effects',
    scanlineEff:'Scanline Effect', glowEff:'Glow Effect', autoPlay:'Auto Play',
    more:'More', less:'Less', askCode:'Ask about the code...',
    lbl_py_for:'For Loop',          lbl_py_recursive:'Recursive Function',
    lbl_py_array:'Array & Search',  lbl_py_if:'If Condition',
    lbl_py_bubble:'Bubble Sort',    lbl_py_fib:'Fibonacci',
    lbl_py_stack:'Stack',           lbl_py_ll:'Linked List',
    lbl_py_tree:'Binary Tree',      lbl_py_dict:'Dictionary',
    lbl_py_set:'Set',
    lbl_js_promise:'Promise',       lbl_js_closure:'Closure',
    lbl_js_arrow:'Arrow Function',  lbl_js_array:'Array Methods',
    lbl_cpp_ptr:'Pointer',          lbl_cpp_vec:'Vector',
    lbl_cpp_class:'Class',
    lbl_java_list:'ArrayList',      lbl_java_loop:'Enhanced For',
  }
}
function t(k: string) { return i18n[appSettings.lang]?.[k] ?? k }

// ═══════════════════════════════════════════
//  قوائم الأمثلة
// ═══════════════════════════════════════════
const pyExamples = [
  { id:'py_for',       labelKey:'lbl_py_for',       color:'#7F77DD' },
  { id:'py_recursive', labelKey:'lbl_py_recursive', color:'#5DCAA5' },
  { id:'py_array',     labelKey:'lbl_py_array',     color:'#EF9F27' },
  { id:'py_if',        labelKey:'lbl_py_if',        color:'#D85A30' },
  { id:'py_bubble',    labelKey:'lbl_py_bubble',    color:'#F0997B' },
  { id:'py_fib',       labelKey:'lbl_py_fib',       color:'#AFA9EC' },
  { id:'py_stack',     labelKey:'lbl_py_stack',     color:'#9FE1CB' },
  { id:'py_ll',        labelKey:'lbl_py_ll',        color:'#7EC8E3' },
  { id:'py_tree',      labelKey:'lbl_py_tree',      color:'#C390D4' },
  { id:'py_dict',      labelKey:'lbl_py_dict',      color:'#88D66C' },
  { id:'py_set',       labelKey:'lbl_py_set',       color:'#FFB347' },
]
const jsExamples = [
  { id:'js_promise',   labelKey:'lbl_js_promise',   color:'#F7DF1E' },
  { id:'js_closure',   labelKey:'lbl_js_closure',   color:'#EF9F27' },
  { id:'js_arrow',     labelKey:'lbl_js_arrow',     color:'#5DCAA5' },
  { id:'js_array',     labelKey:'lbl_js_array',     color:'#7F77DD' },
]
const cppExamples = [
  { id:'cpp_ptr',   labelKey:'lbl_cpp_ptr',   color:'#00ADB5' },
  { id:'cpp_vec',   labelKey:'lbl_cpp_vec',   color:'#E94560' },
  { id:'cpp_class', labelKey:'lbl_cpp_class', color:'#AA77FF' },
]
const javaExamples = [
  { id:'java_list', labelKey:'lbl_java_list', color:'#FF5F5F' },
  { id:'java_loop', labelKey:'lbl_java_loop', color:'#FFA500' },
]

const PY_PREVIEW   = 5
const JS_PREVIEW   = 3
const CPP_PREVIEW  = 2
const JAVA_PREVIEW = 2

const pyShowAll   = ref(false)
const jsShowAll   = ref(false)
const cppShowAll  = ref(false)
const javaShowAll = ref(false)

const pyVisible   = computed(() => pyShowAll.value   ? pyExamples   : pyExamples.slice(0, PY_PREVIEW))
const jsVisible   = computed(() => jsShowAll.value   ? jsExamples   : jsExamples.slice(0, JS_PREVIEW))
const cppVisible  = computed(() => cppShowAll.value  ? cppExamples  : cppExamples.slice(0, CPP_PREVIEW))
const javaVisible = computed(() => javaShowAll.value ? javaExamples : javaExamples.slice(0, JAVA_PREVIEW))

const openLang = reactive({ py: true, js: false, cpp: false, java: false })
function toggleLang(l: string) { (openLang as any)[l] = !(openLang as any)[l] }

const currentExLabel = computed(() => {
  return [...pyExamples,...jsExamples,...cppExamples,...javaExamples]
    .find(e => e.id === activeExample.value)?.labelKey ?? ''
})

// ═══════════════════════════════════════════
//  حالة التطبيق
// ═══════════════════════════════════════════
const showSplash   = ref(true);   const loadPct    = ref(0)
const activeTab    = ref('editor'); const activeFile = ref('main.py')
const activeExample= ref('');     const code       = ref('')
const playing      = ref(false);  const speed      = ref(2)
const currentStep  = ref(0);      const totalSteps = ref(0)
const currentDesc  = ref('');     const codeLines  = ref(1)
const showAI       = ref(false);  const aiQ        = ref('')
const aiMsgEl      = ref<HTMLElement|null>(null)
const aiChat       = ref([{ role:'ai', text: appSettings.lang==='ar'
  ? 'مرحباً! اسألني عن أي خطوة في الكود.'
  : 'Hello! Ask me about any code step.' }])

const variables    = ref<any[]>([])
const progressPct  = computed(() => totalSteps.value === 0 ? 0 : (currentStep.value / totalSteps.value) * 100)

// أنيميشن
const arrValues    = ref([3,7,1,9,4,2,8]); const arrFound = ref(false); const arrFoundIdx = ref(-1); const searchTarget = ref(9)
const callStack    = ref<any[]>([])
const ifConditions = ref([{label:'score >= 90',result:false},{label:'score >= 70',result:true}])
const ifOutcome    = ref('جيد ✓')
const sortArr      = ref([5,3,8,1,9,2,7,4]); const sortI = ref(0); const sortPass = ref(0)
const fibSeq       = ref([0,1])
const stackItems   = ref<any[]>([]); const stackOps = ref<any[]>([])
const stackOpsAll  = [{type:'push',val:10},{type:'push',val:20},{type:'push',val:30},{type:'pop',val:30},{type:'push',val:40},{type:'pop',val:40}]
const llNodes      = ref([{val:10},{val:20},{val:30},{val:40},{val:50}])
const treeNodes    = ref([
  {x:190,y:32,val:50,step:1},{x:105,y:88,val:30,step:2},{x:275,y:88,val:70,step:3},
  {x:60,y:145,val:20,step:4},{x:150,y:145,val:40,step:5},{x:230,y:145,val:60,step:6},{x:320,y:145,val:80,step:7}
])
const treeOrder    = ref([50,30,20,40,70,60,80])
const promiseSteps = ref([
  {label:'fetch()',ok:true,val:'200 OK'},{label:'.then(json)',ok:true,val:'{data}'},
  {label:'.then(render)',ok:true,val:'DOM updated'},{label:'.catch(err)',ok:false,val:'skipped'}
])
const closureVal   = ref(0)
const memCells     = ref([{addr:'0x1A2B',val:42,label:'x',pointed:true},{addr:'0x1A2C',val:'0x1A2B',label:'ptr',pointed:false},{addr:'0x1A2D',val:'—',label:'',pointed:false}])
const javaList     = ref<number[]>([])
const bubbleArr    = ref([5,3,8,1,9,2,7]); const quickArr = ref([5,3,8,1,9,2,7])
const bubbleOps    = ref(0); const quickOps = ref(0); const compareStep = ref(0); const compareRunning = ref(false)
let compareTimer: any = null
const totalPoints  = ref(150)

const files = [{name:'main.py',color:'#7F77DD'},{name:'app.js',color:'#F7DF1E'},{name:'main.cpp',color:'#00ADB5'}]

const bigOData = [
  {name:'O(1)',     ar:'ثابت — لا يتغير',          en:'Constant — never changes',     example:'arr[0]',          pct:5,  color:'#5DCAA5', cls:'bo-best'},
  {name:'O(log n)', ar:'لوغاريتمي — بحث ثنائي',   en:'Logarithmic — binary search',  example:'Binary Search',   pct:20, color:'#AFA9EC', cls:'bo-good'},
  {name:'O(n)',     ar:'خطي — حلقة واحدة',          en:'Linear — one loop',            example:'Linear Search',   pct:45, color:'#EF9F27', cls:'bo-ok'},
  {name:'O(n²)',    ar:'تربيعي — حلقتان متداخلتان',en:'Quadratic — nested loops',     example:'Bubble Sort',     pct:75, color:'#F0997B', cls:'bo-bad'},
  {name:'O(2ⁿ)',    ar:'أسي — بطيء جداً',           en:'Exponential — very slow',      example:'Naive Fibonacci', pct:95, color:'#D85A30', cls:'bo-worst'},
]

const challenges = ref([
  {id:1,title:'حلقة تجمع',titleEn:'Loop Sum',level:'سهل',levelEn:'Easy',desc:'اكتب حلقة تجمع من 1 إلى 10',descEn:'Sum from 1 to 10 using a loop',example:'sum = 0\nfor i in range(1,11):\n    sum += i',pts:50,solved:false,color:'#5DCAA5'},
  {id:2,title:'بحث مصفوفة',titleEn:'Array Search',level:'متوسط',levelEn:'Medium',desc:'ابحث عن قيمة في مصفوفة',descEn:'Search for a value in an array',example:'def find(arr, x):\n    for i,v in enumerate(arr):\n        if v==x: return i\n    return -1',pts:100,solved:false,color:'#EF9F27'},
  {id:3,title:'فيبوناتشي',titleEn:'Fibonacci',level:'متوسط',levelEn:'Medium',desc:'احسب فيبوناتشي بشكل متكرر',descEn:'Compute fibonacci recursively',example:'def fib(n):\n    if n<=1: return n\n    return fib(n-1)+fib(n-2)',pts:125,solved:false,color:'#EF9F27'},
  {id:4,title:'فرز فقاعي',titleEn:'Bubble Sort',level:'صعب',levelEn:'Hard',desc:'نفّذ الفرز الفقاعي',descEn:'Implement bubble sort',example:'def bubble(arr):\n    for i in range(len(arr)):\n        for j in range(len(arr)-i-1):\n            if arr[j]>arr[j+1]:\n                arr[j],arr[j+1]=arr[j+1],arr[j]',pts:200,solved:false,color:'#D85A30'},
])

// ═══════════════════════════════════════════
//  كودات الأمثلة
// ═══════════════════════════════════════════
const codeSnippets: Record<string,string> = {
  py_for:      `# حلقة for - Python\nfor i in range(1, 6):\n    print(i)\n# i يزيد بمقدار 1 كل دورة`,
  py_recursive:`# دالة مضروب - Python\ndef factorial(n):\n    if n == 0:\n        return 1\n    return n * factorial(n - 1)\n\nresult = factorial(5)  # 120`,
  py_array:    `# بحث خطي - Python\narr = [3, 7, 1, 9, 4, 2, 8]\ntarget = 9\n\nfor i in range(len(arr)):\n    if arr[i] == target:\n        return i\nreturn -1`,
  py_if:       `# شرط if-elif-else - Python\nscore = 75\n\nif score >= 90:\n    print("ممتاز")\nelif score >= 70:\n    print("جيد")\nelse:\n    print("راسب")`,
  py_bubble:   `# فرز فقاعي - Python\narr = [5, 3, 8, 1, 9, 2, 7, 4]\nn = len(arr)\nfor i in range(n):\n    for j in range(n - i - 1):\n        if arr[j] > arr[j+1]:\n            arr[j], arr[j+1] = arr[j+1], arr[j]`,
  py_fib:      `# فيبوناتشي - Python\ndef fibonacci(n):\n    a, b = 0, 1\n    for _ in range(n):\n        a, b = b, a + b\n    return a\n# F(0)=0 F(1)=1 F(2)=1 F(3)=2 ...`,
  py_stack:    `# مكدس - Python\nstack = []\nstack.append(10)  # push\nstack.append(20)  # push\nstack.append(30)  # push\nstack.pop()       # pop 30\nstack.append(40)  # push`,
  py_ll:       `# Linked List - Python\nclass Node:\n    def __init__(self, val):\n        self.val = val\n        self.next = None\n\nhead = Node(10)\nhead.next = Node(20)\nhead.next.next = Node(30)`,
  py_tree:     `# شجرة ثنائية - Python\nclass Node:\n    def __init__(self, v):\n        self.val = v\n        self.left = self.right = None\n\nroot = Node(50)\nroot.left = Node(30)\nroot.right = Node(70)\n# In-order: 20→30→40→50→60→70→80`,
  py_dict:     `# قاموس - Python\nstudent = {\n    "name": "Ahmed",\n    "grade": 95,\n    "courses": ["Math", "CS"]\n}\nprint(student["name"])  # Ahmed\nstudent["grade"] = 98`,
  py_set:      `# مجموعة - Python\nnums = {1, 2, 3, 4, 5}\nnums.add(6)       # إضافة\nnums.discard(3)   # حذف\nprint(2 in nums)  # True\n# لا تكرار - No duplicates`,
  js_promise:  `// Promise - JavaScript\nfetch('/api/data')\n  .then(res => res.json())\n  .then(data => render(data))\n  .catch(err => console.error(err))`,
  js_closure:  `// Closure - JavaScript\nfunction makeCounter() {\n  let count = 0;\n  return function() {\n    return ++count;\n  };\n}\nconst counter = makeCounter();\ncounter(); // 1\ncounter(); // 2`,
  js_arrow:    `// Arrow Functions - JavaScript\nconst add = (a, b) => a + b;\nconst square = n => n * n;\nconst greet = name =>\n  \`Hello, \${name}!\`;\n\nconsole.log(add(3, 4));   // 7\nconsole.log(square(5));   // 25`,
  js_array:    `// Array Methods - JavaScript\nconst nums = [1, 2, 3, 4, 5];\nconst doubled = nums.map(n => n * 2);\nconst evens   = nums.filter(n => n % 2 === 0);\nconst sum     = nums.reduce((a, b) => a + b, 0);\nconsole.log(doubled); // [2,4,6,8,10]`,
  cpp_ptr:     `// Pointer - C++\nint x = 42;\nint* ptr = &x;     // ptr يشير لـ x\ncout << *ptr;      // 42\n*ptr = 100;        // تغيير القيمة\ncout << x;         // 100`,
  cpp_vec:     `// Vector - C++\n#include <vector>\nvector<int> v;\nv.push_back(10);\nv.push_back(20);\nv.push_back(30);\ncout << v.size(); // 3\nv.pop_back();     // حذف آخر عنصر`,
  cpp_class:   `// Class - C++\nclass Animal {\npublic:\n    string name;\n    Animal(string n) : name(n) {}\n    void speak() {\n        cout << name << " speaks!" << endl;\n    }\n};\nAnimal cat("Cat");\ncat.speak();`,
  java_list:   `// ArrayList - Java\nimport java.util.ArrayList;\nArrayList<Integer> list = new ArrayList<>();\nlist.add(10);\nlist.add(20);\nlist.add(30);\nSystem.out.println(list.get(0)); // 10\nlist.remove(1); // حذف index 1`,
  java_loop:   `// Enhanced For - Java\nint[] numbers = {1, 2, 3, 4, 5};\nint sum = 0;\nfor (int num : numbers) {\n    sum += num;\n}\nSystem.out.println(sum); // 15`,
}
const stepsCount: Record<string,number> = {
  py_for:5, py_recursive:6, py_array:7, py_if:4, py_bubble:20,
  py_fib:8, py_stack:6, py_ll:5, py_tree:7, py_dict:4, py_set:4,
  js_promise:4, js_closure:4, js_arrow:4, js_array:4,
  cpp_ptr:4, cpp_vec:5, cpp_class:4,
  java_list:5, java_loop:5,
}

// ═══════════════════════════════════════════
//  Lifecycle
// ═══════════════════════════════════════════
let playTimer: any = null

onMounted(() => {
  const iv = setInterval(() => {
    loadPct.value += Math.random() * 15
    if (loadPct.value >= 100) {
      loadPct.value = 100; clearInterval(iv)
      setTimeout(() => showSplash.value = false, 500)
    }
  }, 100)
})

watch(playing, val => {
  if (val) {
    playTimer = setInterval(() => {
      if (currentStep.value < totalSteps.value) { currentStep.value++; updateState() }
      else { playing.value = false; clearInterval(playTimer) }
    }, 1000 / Number(speed.value))
  } else clearInterval(playTimer)
})

// ═══════════════════════════════════════════
//  تحميل المثال
// ═══════════════════════════════════════════
function loadExample(id: string) {
  activeExample.value = id
  currentStep.value = 0; playing.value = false
  arrFound.value = false; arrFoundIdx.value = -1
  callStack.value = []; fibSeq.value = [0,1]
  stackItems.value = []; stackOps.value = []
  sortArr.value = [5,3,8,1,9,2,7,4]; sortI.value = 0; sortPass.value = 0
  closureVal.value = 0; javaList.value = []
  code.value = codeSnippets[id] ?? ''
  totalSteps.value = stepsCount[id] ?? 5
  codeLines.value = code.value.split('\n').length
  variables.value = []; currentDesc.value = t('selectExample')
  if (appSettings.autoPlay) setTimeout(() => playing.value = true, 600)
}

// ═══════════════════════════════════════════
//  تحديث حالة الأنيميشن
// ═══════════════════════════════════════════
function updateState() {
  const s = currentStep.value
  switch (activeExample.value) {
    case 'py_for':
      variables.value = [{name:'i',value:String(s),changed:true}]
      currentDesc.value = `Iteration ${s}: print(${s})`; break
    case 'py_recursive':
      callStack.value = Array.from({length:s},(_,k) => ({name:`factorial(${5-k})`,n:5-k,result:k===s-1?5-k:'...'}))
      currentDesc.value = s===totalSteps.value ? 'Result: 5! = 120' : `Call factorial(${5-s})`; break
    case 'py_array': {
      const idx=s-1
      variables.value = [{name:'i',value:String(idx),changed:true},{name:`arr[${idx}]`,value:String(arrValues.value[idx]??'—'),changed:true}]
      if (arrValues.value[idx]===searchTarget.value) { arrFound.value=true; arrFoundIdx.value=idx; currentDesc.value=`Found ${searchTarget.value} at [${idx}]!` }
      else currentDesc.value=`arr[${idx}]=${arrValues.value[idx]} ≠ ${searchTarget.value}`; break }
    case 'py_if': {
      const d=['Check score>=90: 75<90 ✗','Check score>=70: 75≥70 ✓','Execute print("جيد")','Done ✓']
      currentDesc.value=d[s-1]??''; break }
    case 'py_bubble': {
      const p=Math.floor(s/4); const i=s%4; sortPass.value=p; sortI.value=i
      const a=[...sortArr.value]
      if(a[i]>a[i+1]){[a[i],a[i+1]]=[a[i+1],a[i]];sortArr.value=a;currentDesc.value=`Swap [${i}]↔[${i+1}]`}
      else currentDesc.value=`[${i}]=${a[i]} ≤ [${i+1}]=${a[i+1]}, no swap`
      variables.value=[{name:'pass',value:String(p),changed:true},{name:'j',value:String(i),changed:true}]; break }
    case 'py_fib':
      if(fibSeq.value.length<=s+1){const l=fibSeq.value.length;fibSeq.value.push(fibSeq.value[l-1]+fibSeq.value[l-2])}
      currentDesc.value=`F(${fibSeq.value.length-1})=${fibSeq.value[fibSeq.value.length-2]}+${fibSeq.value[fibSeq.value.length-3]??0}=${fibSeq.value[fibSeq.value.length-1]}`
      variables.value=[{name:'b',value:String(fibSeq.value[fibSeq.value.length-1]),changed:true}]; break
    case 'py_stack': {
      const op=stackOpsAll[s-1]
      if(op){stackOps.value.push(op);op.type==='push'?stackItems.value.push({id:s,val:op.val}):stackItems.value.pop()
      variables.value=[{name:'top',value:String(stackItems.value[stackItems.value.length-1]?.val??'—'),changed:true}]
      currentDesc.value=op.type==='push'?`push(${op.val})`:`pop() → ${op.val}`}; break }
    case 'py_ll':
      currentDesc.value=`Traverse Node[${s-1}]: val=${llNodes.value[s-1]?.val}`
      variables.value=[{name:'curr',value:String(llNodes.value[s-1]?.val??'null'),changed:true}]; break
    case 'py_tree':
      currentDesc.value=`Visit: ${treeOrder.value[s-1]} (in-order step ${s})`
      variables.value=[{name:'node',value:String(treeOrder.value[s-1]),changed:true}]; break
    case 'js_promise': {
      const d=['fetch() → pending','Response OK → .then(json)','JSON parsed → .then(render)','DOM updated ✓']
      currentDesc.value=d[s-1]??''
      variables.value=[{name:'state',value:s>=3?'fulfilled':'pending',changed:true}]; break }
    case 'js_closure':
      closureVal.value=Math.max(0,s-1)
      currentDesc.value=s===1?'count = 0 initialized':`counter() → count = ${closureVal.value}`
      variables.value=[{name:'count',value:String(closureVal.value),changed:true}]; break
    case 'cpp_ptr': {
      const d=['int x = 42 declared','ptr = &x  (ptr points to x)','*ptr read → 42','*ptr = 100, x changed to 100']
      currentDesc.value=d[s-1]??''
      variables.value=[{name:'x',value:s>=4?'100':'42',changed:s===4},{name:'ptr',value:'0x1A2B',changed:s===2}]; break }
    case 'java_list': {
      const vs=[10,20,30,40,50]; javaList.value=vs.slice(0,s)
      currentDesc.value=`list.add(${vs[s-1]}) → size=${s}`
      variables.value=[{name:'size',value:String(s),changed:true}]; break }
    default:
      currentDesc.value=`Step ${s}`
  }
}

function updateLines() { codeLines.value = code.value.split('\n').length }
function runCode() { currentStep.value=0; playing.value=true }
function goStart() { currentStep.value=0; playing.value=false; arrFound.value=false; arrFoundIdx.value=-1; callStack.value=[]; fibSeq.value=[0,1]; stackItems.value=[]; stackOps.value=[]; closureVal.value=0; javaList.value=[] }
function goEnd()   { currentStep.value=totalSteps.value; playing.value=false }
function goPrev()  { if(currentStep.value>0){currentStep.value--;updateState()} }
function goNext()  { if(currentStep.value<totalSteps.value){currentStep.value++;updateState()} }
function togglePlay() { playing.value=!playing.value }

function runCompare() {
  compareRunning.value=!compareRunning.value
  if(compareRunning.value){
    bubbleOps.value=0;quickOps.value=0;compareStep.value=0
    compareTimer=setInterval(()=>{compareStep.value++;bubbleOps.value+=3;quickOps.value+=1;if(compareStep.value>=20){compareRunning.value=false;clearInterval(compareTimer)}},400)
  } else clearInterval(compareTimer)
}

function selectChallenge(c: any) {
  code.value=c.example; codeLines.value=c.example.split('\n').length; activeTab.value='editor'
  if(!c.solved){c.solved=true;totalPoints.value+=c.pts}
}

function askAI() {
  if(!aiQ.value.trim())return
  const q=aiQ.value; aiChat.value.push({role:'user',text:q}); aiQ.value=''
  setTimeout(()=>{
    const ar=appSettings.lang==='ar'
    let a=ar?'سؤال رائع! ':'Great question! '
    if(/loop|حلقة|for/i.test(q))a+=ar?'الحلقة تكرر الكود. i يزيد بمقدار 1 كل دورة.':'A loop repeats code. i increments each iteration.'
    else if(/pointer|مؤشر/i.test(q))a+=ar?'المؤشر يخزن عنوان متغير. استخدم * للوصول للقيمة.':'A pointer stores an address. Use * to dereference.'
    else if(/closure/i.test(q))a+=ar?'Closure دالة تتذكر المتغيرات من نطاقها الخارجي.':'A closure remembers its outer scope variables.'
    else a+=ar?'اسأل عن خطوة محددة أو متغير!':'Ask about a specific step or variable!'
    aiChat.value.push({role:'ai',text:a})
    nextTick(()=>{if(aiMsgEl.value)aiMsgEl.value.scrollTop=aiMsgEl.value.scrollHeight})
  },600)
}
</script>

<style scoped>
/* ═══ THEME VARIABLES ═══ */
:root,[data-theme="dark"]{
  --bg:#07071a;--bg2:rgba(255,255,255,.022);--bg3:rgba(255,255,255,.012);
  --br:rgba(127,119,221,.12);--br2:rgba(127,119,221,.07);
  --ac:#7F77DD;--ac2:#5DCAA5;--tx:#c8c4ff;--tx2:rgba(200,196,255,.42);--tx3:rgba(200,196,255,.2);
  --g1:rgba(127,119,221,.1);--g2:rgba(29,158,117,.08);--tc:#7F77DD;
}
[data-theme="purple"]{
  --bg:#0d0520;--bg2:rgba(180,140,255,.055);--bg3:rgba(180,140,255,.025);
  --br:rgba(180,140,255,.18);--br2:rgba(180,140,255,.09);
  --ac:#b47dff;--ac2:#e879f9;--tx:#e8d8ff;--tx2:rgba(232,216,255,.44);--tx3:rgba(232,216,255,.2);
  --g1:rgba(180,140,255,.1);--g2:rgba(232,121,249,.07);--tc:#b47dff;
}
[data-theme="teal"]{
  --bg:#021a18;--bg2:rgba(29,220,180,.05);--bg3:rgba(29,220,180,.022);
  --br:rgba(29,220,180,.16);--br2:rgba(29,220,180,.08);
  --ac:#1ddcb4;--ac2:#38bdf8;--tx:#c0fff6;--tx2:rgba(192,255,246,.44);--tx3:rgba(192,255,246,.2);
  --g1:rgba(29,220,180,.09);--g2:rgba(56,189,248,.07);--tc:#1ddcb4;
}
[data-theme="amber"]{
  --bg:#160e00;--bg2:rgba(239,159,39,.055);--bg3:rgba(239,159,39,.025);
  --br:rgba(239,159,39,.16);--br2:rgba(239,159,39,.08);
  --ac:#EF9F27;--ac2:#f97316;--tx:#fff0cc;--tx2:rgba(255,240,204,.44);--tx3:rgba(255,240,204,.2);
  --g1:rgba(239,159,39,.09);--g2:rgba(249,115,22,.07);--tc:#EF9F27;
}
[data-theme="red"]{
  --bg:#1a0505;--bg2:rgba(220,50,50,.055);--bg3:rgba(220,50,50,.022);
  --br:rgba(220,50,50,.18);--br2:rgba(220,50,50,.09);
  --ac:#ff5f5f;--ac2:#ff9f9f;--tx:#ffe0e0;--tx2:rgba(255,224,224,.44);--tx3:rgba(255,224,224,.2);
  --g1:rgba(220,50,50,.09);--g2:rgba(255,100,100,.07);--tc:#ff5f5f;
}
[data-theme="light"]{
  --bg:#f0f0f8;--bg2:rgba(100,90,200,.055);--bg3:rgba(100,90,200,.025);
  --br:rgba(100,90,200,.18);--br2:rgba(100,90,200,.09);
  --ac:#5a4fcf;--ac2:#0d9488;--tx:#1a1535;--tx2:rgba(26,21,53,.55);--tx3:rgba(26,21,53,.32);
  --g1:rgba(100,90,200,.08);--g2:rgba(13,148,136,.06);--tc:#5a4fcf;
}

/* ═══ ANIMATIONS ═══ */
@keyframes scan{0%{top:-2px}100%{top:100%}}
@keyframes gp{0%,100%{opacity:.35}50%{opacity:.85}}
@keyframes tg{0%,100%{text-shadow:0 0 8px var(--tc)}50%{text-shadow:0 0 26px var(--tc),0 0 50px var(--tc)}}
@keyframes rs{to{transform:rotate(360deg)}}
@keyframes rsr{to{transform:rotate(-360deg)}}
@keyframes rw{0%,100%{transform:translateY(0)}50%{transform:translateY(-4px)}}
@keyframes bg{0%,100%{filter:brightness(1)}50%{filter:brightness(1.4)}}
@keyframes pop{from{transform:scale(.8);opacity:0}to{transform:scale(1);opacity:1}}
@keyframes gin{from{opacity:0;transform:translateY(-6px)}to{opacity:1;transform:translateY(0)}}
@keyframes fi{from{transform:scale(0);opacity:0}to{transform:scale(1);opacity:1}}

*{box-sizing:border-box;margin:0;padding:0}
.app{width:100vw;height:100vh;overflow:hidden;background:var(--bg);color:var(--tx);transition:background .4s,color .3s}

/* SPLASH */
.splash{position:fixed;inset:0;z-index:100;background:var(--bg);display:flex;align-items:center;justify-content:center}
.splash-glow-purple{position:absolute;width:600px;height:600px;border-radius:50%;background:radial-gradient(circle,var(--g1),transparent 70%);top:-150px;left:-150px;animation:gp 3s ease-in-out infinite}
.splash-glow-teal{position:absolute;width:500px;height:500px;border-radius:50%;background:radial-gradient(circle,var(--g2),transparent 70%);bottom:-100px;right:-100px;animation:gp 4s ease-in-out infinite reverse}
.splash-content{display:flex;flex-direction:column;align-items:center;gap:20px;z-index:2}
.splash-logo{position:relative;width:90px;height:90px;display:flex;align-items:center;justify-content:center}
.logo-ring{position:absolute;border-radius:50%;border:1.5px solid transparent}
.ring1{width:90px;height:90px;border-top-color:var(--ac);border-right-color:var(--ac);animation:rs 2s linear infinite}
.ring2{width:68px;height:68px;border-bottom-color:var(--ac2);border-left-color:var(--ac2);animation:rsr 1.5s linear infinite}
.ring3{width:48px;height:48px;border-top-color:#EF9F27;animation:rs 3s linear infinite}
.logo-icon{font-size:20px;color:var(--ac);font-weight:700;font-family:monospace}
.splash-title{font-size:30px;font-weight:700;letter-spacing:.22em;color:var(--tc);animation:tg 2s ease-in-out infinite;font-family:'Segoe UI',sans-serif}
.splash-sub{font-size:13px;color:var(--tx3);font-family:'Segoe UI',sans-serif}
.splash-bar{width:280px;height:3px;background:var(--g1);border-radius:2px;overflow:hidden}
.splash-fill{height:3px;background:linear-gradient(90deg,var(--ac),var(--ac2));transition:width .15s ease}
.splash-pct{font-size:12px;color:var(--tx3);font-family:monospace}

/* TRANSITIONS */
.splash-fade-leave-active{transition:opacity .8s ease,transform .8s ease}
.splash-fade-leave-to{opacity:0;transform:scale(1.04)}
.app-fade-enter-active{transition:opacity .6s ease .2s}
.app-fade-enter-from{opacity:0}
.ai-slide-enter-active,.ai-slide-leave-active{transition:all .3s ease}
.ai-slide-enter-from,.ai-slide-leave-to{transform:translateX(100%);opacity:0}
.var-anim-enter-active,.var-anim-leave-active{transition:all .3s}
.var-anim-enter-from{transform:translateX(20px);opacity:0}
.stack-item-enter-active,.stack-item-leave-active{transition:all .4s}
.stack-item-enter-from{transform:translateY(-20px);opacity:0}
.stack-item-leave-to{transform:translateY(20px);opacity:0}
.slide-down-enter-active{animation:gin .22s ease}
.slide-down-leave-active{transition:opacity .15s}
.slide-down-leave-to{opacity:0}

/* LAYOUT */
.main-app{width:100%;height:100%;display:flex;flex-direction:column;font-family:'Segoe UI',sans-serif;position:relative;transition:all .4s}
.glow-purple{position:absolute;width:500px;height:500px;border-radius:50%;background:radial-gradient(circle,var(--g1),transparent 70%);top:-120px;left:-120px;pointer-events:none;animation:gp 4s ease-in-out infinite}
.glow-teal{position:absolute;width:400px;height:400px;border-radius:50%;background:radial-gradient(circle,var(--g2),transparent 70%);bottom:-80px;right:-80px;pointer-events:none;animation:gp 5s ease-in-out infinite reverse}
.scanline{position:absolute;left:0;right:0;height:2px;background:linear-gradient(90deg,transparent,var(--g1),transparent);animation:scan 8s linear infinite;pointer-events:none;z-index:10}

/* TITLEBAR */
.titlebar{display:flex;align-items:center;gap:10px;padding:10px 18px;background:var(--bg2);border-bottom:1px solid var(--br2);position:relative;z-index:5;-webkit-app-region:drag}
.dots{display:flex;gap:6px;-webkit-app-region:no-drag}
.dot{width:12px;height:12px;border-radius:50%;cursor:pointer;transition:filter .2s}
.dot:hover{filter:brightness(1.4)}
.app-title{font-size:13px;font-weight:700;letter-spacing:.15em;color:var(--tc);animation:tg 3s ease-in-out infinite;margin-inline-start:10px}
.titlebar-tabs{display:flex;gap:4px;margin-inline-start:24px;-webkit-app-region:no-drag}
.ttab{font-size:11px;padding:4px 14px;border-radius:6px;cursor:pointer;color:var(--tx2);transition:all .2s}
.ttab:hover{color:var(--tx);background:var(--g1)}
.ttab.ton{background:var(--g1);color:var(--ac);border:1px solid var(--br)}
.settings-ttab{font-size:14px;padding:4px 10px}
.app-ver{font-size:11px;color:var(--tx3);margin-inline-start:auto}

.body{display:flex;flex:1;overflow:hidden;position:relative;z-index:2}

/* SIDEBAR */
.sidebar{width:220px;padding:12px 0;background:var(--bg3);border-inline-end:1px solid var(--br2);display:flex;flex-direction:column;overflow-y:auto;gap:1px}
.s-label{font-size:9px;letter-spacing:.12em;text-transform:uppercase;color:var(--tx3);padding:6px 14px 3px}
.s-item{display:flex;align-items:center;gap:7px;padding:7px 14px;font-size:12px;color:var(--tx2);cursor:pointer;border-inline-start:2px solid transparent;transition:all .2s}
.s-item:hover{color:var(--tx);background:var(--g1)}
.s-item.active{color:var(--ac);background:var(--g1);border-inline-start-color:var(--ac)}
.s-sub{padding-inline-start:22px;font-size:11px}
.s-dot{width:6px;height:6px;border-radius:50%;flex-shrink:0}
.s-divider{border-top:1px solid var(--br2);margin:6px 0}
.e-badge{font-size:9px;font-weight:600;padding:1px 6px;border-radius:10px;margin-inline-start:auto}
.ex-name{flex:1}

/* Language groups */
.lang-group{margin-bottom:1px}
.lang-header{display:flex;align-items:center;gap:7px;padding:7px 14px;font-size:11px;font-weight:600;color:var(--tx2);cursor:pointer;transition:all .2s}
.lang-header:hover{color:var(--tx);background:var(--g1)}
.lang-badge{font-size:9px;font-weight:800;padding:2px 5px;border-radius:4px;font-family:monospace}
.py-badge{background:rgba(127,119,221,.2);color:#a8a3f7}
.js-badge{background:rgba(247,223,30,.2);color:#F7DF1E}
.cpp-badge{background:rgba(0,173,181,.2);color:#00ADB5;font-size:8px}
.java-badge{background:rgba(255,95,95,.2);color:#ff5f5f}
.lang-chevron{margin-inline-start:auto;font-size:10px;transition:transform .2s;display:inline-block}
.lang-chevron.open{transform:rotate(90deg)}
.lang-items{}
.more-btn{font-size:10px;padding:5px 22px;color:var(--ac);cursor:pointer;opacity:.65;transition:opacity .2s;display:flex;align-items:center;gap:4px}
.more-btn:hover{opacity:1}

/* MAIN */
.main{flex:1;display:flex;flex-direction:column;gap:10px;padding:12px;overflow:hidden}
.tab-content{display:flex;flex-direction:column;gap:10px;flex:1;overflow-y:auto}

/* EDITOR */
.editor-box{background:var(--bg2);border:1px solid var(--br);border-radius:10px;overflow:hidden;display:flex;flex-direction:column;min-height:160px;max-height:280px}
.editor-tabs{display:flex;align-items:center;gap:4px;padding:6px 10px;background:var(--g1);border-bottom:1px solid var(--br2)}
.etab{font-size:11px;padding:3px 12px;border-radius:4px;color:var(--tx3);cursor:pointer;transition:all .2s}
.etab.active{background:var(--g1);color:var(--ac);border:1px solid var(--br)}
.run-btn{margin-inline-start:auto;display:flex;align-items:center;gap:5px;font-size:11px;padding:3px 12px;border-radius:6px;background:rgba(29,158,117,.13);border:1px solid rgba(29,158,117,.25);color:#5DCAA5;cursor:pointer;transition:all .2s}
.run-btn:hover{background:rgba(29,158,117,.24)}
.run-dot{width:6px;height:6px;border-radius:50%;background:#5DCAA5;animation:gp 1s infinite}
.editor-body{display:flex;flex:1;overflow:hidden}
.line-nums{display:flex;flex-direction:column;padding:12px 8px;background:rgba(0,0,0,.12);border-inline-end:1px solid var(--br2);font-family:monospace;font-size:12px;color:var(--tx3);line-height:1.8;min-width:32px;text-align:right;flex-shrink:0}
.ln-active{color:var(--ac)!important}
.code-input{flex:1;background:transparent;border:none;outline:none;color:var(--tx);font-family:Consolas,monospace;font-size:13px;line-height:1.8;padding:12px 14px;resize:none;direction:ltr}
.code-input::placeholder{color:var(--tx3)}

/* PANELS */
.panels{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.panel{background:var(--bg2);border-radius:10px;padding:10px 14px}
.panel-teal{border:1px solid rgba(29,158,117,.16)}
.panel-amber{border:1px solid rgba(239,159,39,.16)}
.panel-title{font-size:9px;letter-spacing:.1em;text-transform:uppercase;margin-bottom:10px}
.var-row{display:flex;justify-content:space-between;align-items:center;margin-bottom:6px}
.var-name{font-size:11px;color:var(--tx2);font-family:monospace}
.var-val{font-size:12px;background:var(--g1);color:var(--ac);padding:2px 10px;border-radius:4px;border:1px solid var(--br);font-family:monospace;transition:all .3s}
.var-val.changed{background:rgba(29,158,117,.12);color:#5DCAA5;border-color:rgba(29,158,117,.25)}
.empty-msg{font-size:11px;color:var(--tx3)}
.progress-row{display:flex;align-items:center;gap:8px;margin-bottom:8px}
.step-txt{font-size:10px;color:rgba(239,159,39,.45);white-space:nowrap}
.progress-track{flex:1;height:3px;background:rgba(239,159,39,.1);border-radius:2px}
.progress-fill{height:3px;border-radius:2px;background:linear-gradient(90deg,#854F0B,#EF9F27);transition:width .4s ease}
.current-line{font-size:11px;color:rgba(239,159,39,.55);line-height:1.6}

/* ANIM PANEL */
.anim-panel{background:var(--bg2);border:1px solid var(--br);border-radius:10px;padding:12px 14px;min-height:120px}
.anim-title{font-size:10px;color:var(--tx3);letter-spacing:.08em;margin-bottom:12px}
.anim-stage{overflow-x:auto}
.anim-placeholder{font-size:12px;color:var(--tx3);padding:20px 0}

/* FOR */
.anim-for{}
.robot-track{position:relative;height:90px;display:flex;align-items:flex-end;gap:8px;padding:0 10px}
.robot{position:absolute;bottom:40px;transition:left .5s ease;text-align:center;animation:rw 1s ease-in-out infinite}
.robot-head{font-family:monospace;font-size:16px;color:var(--ac);background:var(--g1);border:1px solid var(--br);border-radius:6px;padding:2px 6px}
.robot-body{width:24px;height:14px;background:var(--g1);border-radius:3px;margin:2px auto 0}
.robot-bubble{position:absolute;top:-28px;left:50%;transform:translateX(-50%);font-size:10px;background:var(--ac);color:var(--bg);padding:2px 6px;border-radius:4px;white-space:nowrap}
.track-step{width:52px;height:36px;border-radius:8px;border:1px solid var(--br2);background:var(--bg2);display:flex;align-items:center;justify-content:center;font-size:14px;font-weight:700;font-family:monospace;color:var(--tx3);transition:all .4s;flex-shrink:0}
.track-step.ts-active{border-color:var(--br);background:var(--g1);color:var(--ac);transform:scale(1.1)}
.track-step.ts-done{border-color:rgba(29,158,117,.4);background:rgba(29,158,117,.12);color:#5DCAA5}
.output-log{display:flex;align-items:center;gap:6px;margin-top:8px;font-family:monospace;font-size:12px}
.log-label{color:var(--tx3);font-size:10px}
.log-num{color:#5DCAA5;background:rgba(29,158,117,.12);padding:1px 8px;border-radius:4px;animation:pop .3s ease}

/* ARRAY */
.anim-arr{display:flex;flex-direction:column;gap:8px}
.arr-row{display:flex;gap:8px}
.arr-box{display:flex;flex-direction:column;align-items:center;gap:3px;padding:8px 10px;border-radius:8px;border:1px solid var(--br2);background:var(--bg2);transition:all .4s;min-width:52px}
.arr-box.arr-active{background:rgba(239,159,39,.14);border-color:#EF9F27;transform:scale(1.1)}
.arr-box.arr-done{background:var(--g1);border-color:var(--br)}
.arr-box.arr-found{background:rgba(29,158,117,.18);border-color:#5DCAA5;transform:scale(1.15);animation:bg .8s ease-in-out infinite}
.arr-idx{font-size:9px;color:var(--tx3)}
.arr-val{font-size:16px;font-weight:700;font-family:monospace;color:var(--tx)}
.arr-pointer{height:20px}
.ptr-arrow{display:inline-block;color:#EF9F27;font-size:14px;transition:margin-left .4s ease}
.search-status{font-size:11px;color:var(--tx2);margin-top:4px}

/* SORT */
.anim-sort{display:flex;flex-direction:column;gap:8px}
.sort-bars{display:flex;align-items:flex-end;gap:6px;height:100px}
.sort-bar{display:flex;flex-direction:column;justify-content:flex-end;align-items:center;width:32px;border-radius:6px 6px 0 0;background:var(--g1);border:1px solid var(--br);transition:all .4s}
.sort-bar.bar-active{background:rgba(239,159,39,.3);border-color:#EF9F27;animation:bg .6s ease-in-out infinite}
.sort-bar.bar-sorted{background:rgba(29,158,117,.2);border-color:#5DCAA5}
.bar-val{font-size:10px;font-weight:600;font-family:monospace;color:var(--tx2);padding-bottom:4px}
.bar-val.small{font-size:9px}
.sort-info{font-size:11px;color:rgba(239,159,39,.5)}

/* RECURSIVE */
.anim-fn{display:flex;flex-direction:column;gap:4px}
.stack-frame{background:var(--g1);border:1px solid var(--br);border-radius:6px;padding:6px 12px;display:flex;justify-content:space-between;font-size:11px;transition:all .3s}
.stack-frame.frame-active{border-color:var(--ac);color:var(--ac)}
.frame-name{font-family:monospace;color:var(--ac)}
.frame-val{font-family:monospace;color:var(--tx2)}
.stack-label{font-size:9px;color:var(--tx3);text-align:center;margin-top:4px}

/* IF */
.anim-if{padding-inline-start:50px}
.if-road{display:flex;flex-direction:column;gap:4px;position:relative}
.if-car{position:absolute;inset-inline-start:-36px;font-size:18px;transition:top .5s ease}
.if-node{display:flex;align-items:center;justify-content:space-between;font-size:12px;padding:7px 14px;border-radius:6px;border:1px solid var(--br);background:var(--bg2);color:var(--tx2);font-family:monospace;transition:all .4s;min-width:200px}
.if-node.node-active{border-color:var(--ac);color:var(--tx);background:var(--g1)}
.if-node.node-pass{border-color:#5DCAA5;background:rgba(29,158,117,.14);color:#5DCAA5}
.if-node.node-fail{border-color:rgba(240,149,149,.3);background:rgba(240,149,149,.07);color:rgba(240,149,149,.5);text-decoration:line-through}
.if-outcome{font-size:13px;padding:7px 14px;border-radius:6px;background:rgba(29,158,117,.14);border:1px solid rgba(29,158,117,.28);animation:pop .4s ease;margin-top:4px}

/* FIB */
.anim-fib{display:flex;flex-direction:column;gap:10px}
.fib-row{display:flex;gap:6px;flex-wrap:wrap}
.fib-box{display:flex;flex-direction:column;align-items:center;gap:3px;padding:6px 10px;border-radius:8px;border:1px solid var(--br2);background:var(--bg2);transition:all .4s;animation:fi .4s ease}
.fib-box.fib-active{border-color:var(--ac);background:var(--g1);transform:scale(1.1)}
.fib-idx{font-size:9px;color:var(--tx3)}
.fib-val{font-size:14px;font-weight:700;font-family:monospace;color:var(--tx)}
.fib-formula{font-size:11px;color:rgba(239,159,39,.6);font-family:monospace;background:rgba(239,159,39,.06);padding:6px 10px;border-radius:6px;border:1px solid rgba(239,159,39,.12)}

/* STACK */
.anim-stack{}
.stack-visual{display:flex;gap:20px;align-items:flex-end}
.stack-tower{display:flex;flex-direction:column-reverse;gap:2px;min-width:80px;max-height:140px;overflow:hidden}
.stack-block{padding:6px 14px;border-radius:4px;border:1px solid var(--br);background:var(--g1);font-family:monospace;font-size:12px;color:var(--tx);text-align:center;transition:all .3s}
.stack-block.stack-top{border-color:var(--ac);color:var(--ac)}
.stack-base{font-size:9px;color:var(--tx3);text-align:center;border-top:2px solid var(--br);padding-top:4px;margin-top:4px}
.stack-ops{display:flex;flex-direction:column;gap:4px;justify-content:flex-end}
.op-log{font-size:10px;font-family:monospace;padding:3px 8px;border-radius:4px}
.op-push{color:#5DCAA5;background:rgba(29,158,117,.1)}
.op-pop{color:#F0997B;background:rgba(240,149,149,.1)}

/* LINKED LIST */
.anim-ll{display:flex;flex-direction:column;gap:10px}
.ll-row{display:flex;align-items:center;gap:4px;flex-wrap:wrap}
.ll-wrap{display:flex;align-items:center;gap:4px}
.ll-node{border:1px solid var(--br);border-radius:8px;background:var(--bg2);padding:6px 10px;text-align:center;transition:all .4s;min-width:60px}
.ll-node.ll-active{border-color:var(--ac);background:var(--g1);transform:scale(1.08)}
.ll-val{font-size:14px;font-weight:700;font-family:monospace;color:var(--tx)}
.ll-next{font-size:9px;color:var(--tx3)}
.ll-arrow{font-size:12px;color:var(--ac);opacity:.6}
.ll-info{font-size:11px;color:var(--tx2)}

/* TREE */
.anim-tree{display:flex;flex-direction:column;gap:8px}
.tree-path{font-size:11px;color:var(--tx2);font-family:monospace}

/* PROMISE */
.anim-promise{display:flex;flex-direction:column;gap:6px}
.p-step{display:flex;align-items:center;gap:10px;padding:8px 12px;border-radius:8px;border:1px solid var(--br2);background:var(--bg2);transition:all .4s}
.p-pending{opacity:.4}
.p-resolve{border-color:#5DCAA5;background:rgba(29,158,117,.1)}
.p-reject{border-color:rgba(240,149,149,.3);background:rgba(240,149,149,.07);opacity:.5}
.p-icon{font-size:14px}
.p-label{font-size:12px;font-family:monospace;color:var(--tx);flex:1}
.p-val{font-size:10px;color:#5DCAA5;font-family:monospace}

/* CLOSURE */
.anim-closure{display:flex;flex-direction:column;gap:8px}
.scope{border:1px solid var(--br);border-radius:10px;padding:12px;transition:all .4s}
.outer{background:var(--bg2)}
.inner{margin-top:10px;background:var(--g1)}
.inner.active{border-color:var(--ac)}
.scope-title{font-size:9px;color:var(--tx3);letter-spacing:.08em;margin-bottom:6px}
.scope-var{font-size:12px;font-family:monospace;color:var(--tx2);padding:4px 8px;border-radius:4px;transition:all .4s}
.scope-var.active{color:var(--ac);background:var(--g1)}
.closure-out{font-size:13px;font-family:monospace;color:#5DCAA5;background:rgba(29,158,117,.1);padding:6px 12px;border-radius:6px}

/* POINTER */
.anim-ptr{display:flex;flex-direction:column;gap:10px}
.mem-row{display:flex;gap:8px}
.mem-cell{border:1px solid var(--br2);border-radius:8px;padding:8px 12px;min-width:70px;text-align:center;background:var(--bg2);transition:all .4s}
.mem-cell.mem-active{border-color:var(--ac);background:var(--g1)}
.mem-cell.mem-pointed{border-color:#5DCAA5}
.mem-addr{font-size:9px;color:var(--tx3);font-family:monospace}
.mem-val{font-size:14px;font-weight:700;font-family:monospace;color:var(--tx)}
.mem-lbl{font-size:10px;color:var(--ac);font-family:monospace}
.ptr-row{display:flex;align-items:center;gap:6px;font-family:monospace;font-size:12px}
.ptr-tag{background:var(--g1);color:var(--ac);padding:2px 8px;border-radius:4px;border:1px solid var(--br)}
.ptr-line{color:var(--tx3)}
.ptr-dest{color:#5DCAA5}

/* CONTROLS */
.controls{display:flex;align-items:center;gap:8px;padding:10px 14px;background:var(--bg2);border:1px solid var(--br2);border-radius:10px}
.btn{font-size:12px;padding:5px 14px;border-radius:6px;background:var(--g1);border:1px solid var(--br);color:var(--tx);cursor:pointer;transition:all .2s}
.btn:hover{border-color:var(--ac)}
.btn.play{background:rgba(29,158,117,.12);border-color:rgba(29,158,117,.25);color:#5DCAA5}
.btn.play:hover{background:rgba(29,158,117,.24)}
.speed-label{font-size:11px;color:var(--tx3);margin-inline-start:auto}
.speed-slider{width:80px;accent-color:var(--ac)}
.speed-val{font-size:11px;color:var(--tx2);min-width:20px}

/* COMPARE */
.compare-header{font-size:13px;color:var(--tx2);margin-bottom:12px}
.compare-grid{display:grid;grid-template-columns:1fr auto 1fr;gap:14px;align-items:start;margin-bottom:14px}
.compare-box{display:flex;flex-direction:column;gap:8px}
.compare-title{font-size:11px;font-weight:600;margin-bottom:4px}
.compare-anim{background:var(--bg2);border:1px solid var(--br2);border-radius:8px;padding:10px;height:90px;display:flex;align-items:flex-end}
.sort-bars.mini{gap:4px}
.compare-stat{font-size:11px;color:var(--tx2);font-family:monospace}
.compare-vs{font-size:18px;font-weight:700;color:var(--tx3);align-self:center}
.big-btn{font-size:13px;padding:10px 28px;border-radius:8px;background:rgba(29,158,117,.13);border:1px solid rgba(29,158,117,.25);color:#5DCAA5;cursor:pointer;transition:all .2s}
.big-btn:hover{background:rgba(29,158,117,.24)}
.compare-result{margin-top:10px;font-size:12px;padding:8px 14px;background:rgba(29,158,117,.08);border-radius:8px;border:1px solid rgba(29,158,117,.15)}

/* CHALLENGES */
.challenges-header{display:flex;justify-content:space-between;align-items:center;margin-bottom:12px}
.challenges-header span{font-size:13px;color:var(--tx2)}
.points-badge{font-size:12px;font-weight:600;padding:3px 12px;border-radius:20px;background:rgba(239,159,39,.15);color:#EF9F27;border:1px solid rgba(239,159,39,.25)}
.challenge-list{display:flex;flex-direction:column;gap:8px}
.challenge-card{background:var(--bg2);border:1px solid var(--br2);border-radius:10px;padding:12px 14px;cursor:pointer;transition:all .2s}
.challenge-card:hover{border-color:var(--br);background:var(--g1)}
.challenge-card.solved{border-color:rgba(29,158,117,.28);background:rgba(29,158,117,.055)}
.c-top{display:flex;align-items:center;gap:8px;margin-bottom:6px}
.c-title{font-size:13px;color:var(--tx);font-weight:500}
.c-badge{font-size:10px;font-weight:600;padding:2px 8px;border-radius:10px}
.c-pts{font-size:11px;color:rgba(239,159,39,.55);margin-inline-start:auto}
.c-desc{font-size:11px;color:var(--tx2);margin-bottom:8px;line-height:1.6}
.c-example{background:rgba(0,0,0,.2);border-radius:6px;padding:6px 10px;margin-bottom:6px}
.c-example code{font-size:10px;font-family:monospace;color:var(--tx2);white-space:pre;direction:ltr;display:block}
.c-solved{font-size:11px;color:#5DCAA5;font-weight:500}

/* BIG O */
.bigo-header{font-size:15px;font-weight:600;color:var(--tx);margin-bottom:14px}
.bigo-grid{display:flex;flex-direction:column;gap:8px}
.bigo-card{background:var(--bg2);border:1px solid var(--br2);border-radius:10px;padding:12px 14px}
.bigo-name{font-size:16px;font-weight:700;font-family:monospace;color:var(--ac);margin-bottom:4px}
.bigo-desc{font-size:12px;color:var(--tx2);margin-bottom:4px}
.bigo-ex{font-size:11px;color:var(--tx3);font-family:monospace;margin-bottom:8px}
.bigo-bar{height:4px;background:var(--br2);border-radius:2px;overflow:hidden}
.bigo-fill{height:4px;border-radius:2px;transition:width .6s ease}
.bo-best{border-color:rgba(29,158,117,.25)}
.bo-good{border-color:rgba(175,169,236,.25)}
.bo-ok{border-color:rgba(239,159,39,.25)}
.bo-bad{border-color:rgba(240,153,123,.25)}
.bo-worst{border-color:rgba(216,90,48,.25)}

/* ═══════ SETTINGS ═══════ */
.set-title{font-size:16px;font-weight:600;color:var(--tx);margin-bottom:16px;padding-bottom:10px;border-bottom:1px solid var(--br2)}
.set-section{background:var(--bg2);border:1px solid var(--br2);border-radius:12px;padding:16px;margin-bottom:12px}
.set-sec-title{font-size:12px;font-weight:600;color:var(--ac);margin-bottom:12px;letter-spacing:.05em}
.set-row{display:flex;gap:10px;flex-wrap:wrap}
.set-opt{display:flex;align-items:center;gap:8px;padding:10px 16px;border-radius:8px;border:1px solid var(--br2);background:var(--bg3);cursor:pointer;transition:all .2s;font-size:12px;color:var(--tx2)}
.set-opt:hover{border-color:var(--br);color:var(--tx)}
.set-opt.active{border-color:var(--ac);background:var(--g1);color:var(--ac)}
.set-check{color:var(--ac);font-weight:700;margin-inline-start:4px}
/* Themes */
.themes-row{display:flex;gap:10px;flex-wrap:wrap}
.theme-card{display:flex;flex-direction:column;align-items:center;gap:6px;padding:12px;border-radius:10px;border:1px solid var(--br2);background:var(--bg3);cursor:pointer;transition:all .2s;font-size:11px;color:var(--tx2);min-width:82px}
.theme-card:hover{border-color:var(--br);color:var(--tx)}
.theme-card.active{border-color:var(--ac);background:var(--g1);color:var(--ac)}
.theme-swatch{width:60px;height:38px;border-radius:6px;border:1px solid var(--br2)}
/* Speed */
.speed-row{display:flex;align-items:center;gap:12px}
.sp-lbl{font-size:11px;color:var(--tx2)}
.speed-slider.big{flex:1;accent-color:var(--ac)}
.sp-val{font-size:14px;font-weight:700;color:var(--ac);min-width:30px}
/* Toggles */
.toggles-list{display:flex;flex-direction:column;gap:12px}
.tog-row{display:flex;align-items:center;justify-content:space-between;font-size:12px;color:var(--tx2)}
.tog{width:42px;height:24px;border-radius:12px;background:var(--br);cursor:pointer;position:relative;transition:background .3s;flex-shrink:0}
.tog.on{background:var(--ac)}
.tog-knob{position:absolute;top:4px;inset-inline-start:4px;width:16px;height:16px;border-radius:50%;background:#fff;transition:inset-inline-start .3s}
.tog.on .tog-knob{inset-inline-start:22px}
.set-version{font-size:10px;color:var(--tx3);text-align:center;margin-top:8px}

/* AI */
.ai-panel{width:230px;background:var(--bg2);border-inline-start:1px solid var(--br2);display:flex;flex-direction:column;padding:12px;gap:10px}
.ai-title{font-size:11px;color:var(--tx3);letter-spacing:.08em}
.ai-messages{flex:1;display:flex;flex-direction:column;gap:8px;overflow-y:auto;max-height:400px}
.ai-msg{font-size:11px;color:var(--tx2);background:var(--g1);padding:8px 10px;border-radius:8px;line-height:1.6}
.ai-msg.ai-user{background:rgba(29,158,117,.08);color:var(--tx)}
.ai-input-row{display:flex;gap:6px}
.ai-input{flex:1;background:var(--bg3);border:1px solid var(--br);border-radius:6px;color:var(--tx);font-size:11px;padding:6px 8px;outline:none}
.ai-send{padding:6px 10px;border-radius:6px;background:var(--g1);border:1px solid var(--br);color:var(--ac);cursor:pointer;transition:all .2s}
.ai-send:hover{background:var(--ac);color:var(--bg)}
</style>
