<template>
  <div class="batch-panel">
    <div class="batch-header">
      <span class="batch-count">已选择 {{ store.selectedIds.length }} 个组件</span>
    </div>

    <el-tabs v-model="activeTab" stretch>
      <el-tab-pane label="基础" name="base">
        <div class="prop-group">
          <div class="prop-label">位置</div>
          <div class="prop-row">
            <span class="prop-key">X</span>
            <el-input-number v-model="baseForm.x" :min="0" size="small" controls-position="right" :placeholder="placeholder('x')" />
            <span class="prop-key">Y</span>
            <el-input-number v-model="baseForm.y" :min="0" size="small" controls-position="right" :placeholder="placeholder('y')" />
          </div>
          <div class="prop-row">
            <el-button size="small" :disabled="baseForm.x === null && baseForm.y === null" @click="applyPosition">应用位置</el-button>
          </div>
        </div>

        <div class="prop-group">
          <div class="prop-label">尺寸</div>
          <div class="prop-row">
            <span class="prop-key">宽</span>
            <el-input-number v-model="baseForm.width" :min="1" size="small" controls-position="right" :placeholder="placeholder('width')" />
            <span class="prop-key">高</span>
            <el-input-number v-model="baseForm.height" :min="1" size="small" controls-position="right" :placeholder="placeholder('height')" />
          </div>
          <div class="prop-row">
            <el-button size="small" :disabled="baseForm.width === null && baseForm.height === null" @click="applySize">应用尺寸</el-button>
          </div>
        </div>

        <div class="prop-group">
          <div class="prop-label">旋转</div>
          <div class="prop-row">
            <span class="prop-key">角度</span>
            <el-slider v-model="baseForm.rotate" :min="0" :max="360" :step="1" style="flex:1;margin-left:8px" />
          </div>
          <div class="prop-row">
            <el-button size="small" :disabled="baseForm.rotate === null" @click="applyRotate">应用旋转</el-button>
          </div>
        </div>

        <div class="prop-group">
          <div class="prop-label">可见性</div>
          <div class="prop-row">
            <el-radio-group v-model="baseForm.visible" size="small">
              <el-radio-button :label="true">显示</el-radio-button>
              <el-radio-button :label="false">隐藏</el-radio-button>
            </el-radio-group>
          </div>
          <div class="prop-row">
            <el-button size="small" :disabled="baseForm.visible === null" @click="applyVisible">应用可见性</el-button>
          </div>
        </div>
      </el-tab-pane>

      <el-tab-pane label="字体" name="font">
        <div class="prop-group">
          <div class="prop-label">
            字体样式
            <span class="prop-hint" v-if="!fontSupported">所选组件不支持字体属性</span>
            <span class="prop-hint" v-else>({{ fontSupportCount }}/{{ store.selectedIds.length }} 个组件支持)</span>
          </div>
          <div class="prop-row">
            <span class="prop-key">颜色</span>
            <el-color-picker v-model="fontForm.color" size="small" />
            <span class="support-badge" v-if="fontForm.color && !allSupport('color')">部分</span>
          </div>
          <div class="prop-row">
            <span class="prop-key">字号</span>
            <el-slider v-model="fontForm.fontSize" :min="12" :max="120" :step="1" style="flex:1;margin-left:8px" />
          </div>
          <div class="prop-row" v-if="alignSupported">
            <span class="prop-key">对齐</span>
            <el-radio-group v-model="fontForm.align" size="small">
              <el-radio-button label="left">左</el-radio-button>
              <el-radio-button label="center">中</el-radio-button>
              <el-radio-button label="right">右</el-radio-button>
            </el-radio-group>
          </div>
          <div class="prop-row">
            <el-button size="small" type="primary" :disabled="!hasFontChanges" @click="applyFont">应用字体样式</el-button>
          </div>
        </div>
      </el-tab-pane>

      <el-tab-pane label="背景边框" name="border">
        <div class="prop-group">
          <div class="prop-label">
            背景与边框
            <span class="prop-hint" v-if="!borderSupported">所选组件不支持边框属性</span>
            <span class="prop-hint" v-else>({{ borderSupportCount }}/{{ store.selectedIds.length }} 个组件支持)</span>
          </div>
          <div class="prop-row">
            <span class="prop-key">背景</span>
            <el-color-picker v-model="borderForm.bg" size="small" show-alpha />
          </div>
          <div class="prop-row">
            <span class="prop-key">边框色</span>
            <el-color-picker v-model="borderForm.borderColor" size="small" />
          </div>
          <div class="prop-row">
            <span class="prop-key">线宽</span>
            <el-slider v-model="borderForm.borderWidth" :min="0" :max="10" :step="1" style="flex:1;margin-left:8px" />
          </div>
          <div class="prop-row">
            <span class="prop-key">圆角</span>
            <el-slider v-model="borderForm.radius" :min="0" :max="50" :step="1" style="flex:1;margin-left:8px" />
          </div>
          <div class="prop-row">
            <el-button size="small" type="primary" :disabled="!hasBorderChanges" @click="applyBorder">应用边框样式</el-button>
          </div>
        </div>
      </el-tab-pane>
    </el-tabs>
  </div>
</template>

<script setup>
import { ref, reactive, computed } from 'vue'
import { useEditorStore } from '../../stores/editor.js'

const store = useEditorStore()
const activeTab = ref('base')

const FONT_PROPS = ['color', 'fontSize', 'align']
const BORDER_PROPS = ['bg', 'borderColor', 'borderWidth', 'radius']
const FONT_TYPES = ['text', 'number']
const BORDER_TYPES = ['rect', 'border']

const baseForm = reactive({
  x: null,
  y: null,
  width: null,
  height: null,
  rotate: null,
  visible: null
})

const fontForm = reactive({
  color: null,
  fontSize: null,
  align: null
})

const borderForm = reactive({
  bg: null,
  borderColor: null,
  borderWidth: null,
  radius: null
})

const fontSupportCount = computed(() => {
  return store.selectedWidgets.filter(w => FONT_TYPES.includes(w.type)).length
})

const borderSupportCount = computed(() => {
  return store.selectedWidgets.filter(w => BORDER_TYPES.includes(w.type)).length
})

const fontSupported = computed(() => fontSupportCount.value > 0)
const borderSupported = computed(() => borderSupportCount.value > 0)

const alignSupported = computed(() => {
  return store.selectedWidgets.some(w => w.type === 'text')
})

function allSupport(prop) {
  if (FONT_PROPS.includes(prop)) {
    return store.selectedWidgets.every(w => FONT_TYPES.includes(w.type))
  }
  if (BORDER_PROPS.includes(prop)) {
    return store.selectedWidgets.every(w => BORDER_TYPES.includes(w.type))
  }
  return true
}

function placeholder(field) {
  const vals = store.selectedWidgets.map(w => w[field]).filter(v => v !== undefined && v !== null)
  if (vals.length === 0) return ''
  const first = vals[0]
  const same = vals.every(v => v === first)
  return same ? String(first) : '混合'
}

const hasFontChanges = computed(() => {
  return fontSupported.value && (fontForm.color !== null || fontForm.fontSize !== null || fontForm.align !== null)
})

const hasBorderChanges = computed(() => {
  return borderSupported.value && (borderForm.bg !== null || borderForm.borderColor !== null || borderForm.borderWidth !== null || borderForm.radius !== null)
})

function applyPosition() {
  const patch = {}
  if (baseForm.x !== null) patch.x = baseForm.x
  if (baseForm.y !== null) patch.y = baseForm.y
  if (Object.keys(patch).length > 0) {
    store.batchUpdateWidgets(patch)
    baseForm.x = null
    baseForm.y = null
  }
}

function applySize() {
  const patch = {}
  if (baseForm.width !== null) patch.width = baseForm.width
  if (baseForm.height !== null) patch.height = baseForm.height
  if (Object.keys(patch).length > 0) {
    store.batchUpdateWidgets(patch)
    baseForm.width = null
    baseForm.height = null
  }
}

function applyRotate() {
  if (baseForm.rotate !== null) {
    store.batchUpdateWidgets({ rotate: baseForm.rotate })
    baseForm.rotate = null
  }
}

function applyVisible() {
  if (baseForm.visible !== null) {
    store.batchUpdateWidgets({ visible: baseForm.visible })
    baseForm.visible = null
  }
}

function applyFont() {
  const propsPatch = {}
  if (fontForm.color !== null) propsPatch.color = fontForm.color
  if (fontForm.fontSize !== null) propsPatch.fontSize = fontForm.fontSize
  if (fontForm.align !== null) propsPatch.align = fontForm.align
  if (Object.keys(propsPatch).length > 0) {
    const fontIds = store.selectedWidgets.filter(w => FONT_TYPES.includes(w.type)).map(w => w.id)
    if (propsPatch.align !== undefined) {
      const textIds = store.selectedWidgets.filter(w => w.type === 'text').map(w => w.id)
      const alignPatch = { align: propsPatch.align }
      const otherPatch = { ...propsPatch }
      delete otherPatch.align
      if (Object.keys(otherPatch).length > 0) {
        store.batchUpdateWidgetProps(otherPatch, FONT_PROPS, fontIds)
      }
      if (textIds.length > 0) {
        store.batchUpdateWidgetProps(alignPatch, ['align'], textIds)
      }
    } else {
      store.batchUpdateWidgetProps(propsPatch, FONT_PROPS, fontIds)
    }
    fontForm.color = null
    fontForm.fontSize = null
    fontForm.align = null
  }
}

function applyBorder() {
  const propsPatch = {}
  if (borderForm.bg !== null) propsPatch.bg = borderForm.bg
  if (borderForm.borderColor !== null) propsPatch.borderColor = borderForm.borderColor
  if (borderForm.borderWidth !== null) propsPatch.borderWidth = borderForm.borderWidth
  if (borderForm.radius !== null) propsPatch.radius = borderForm.radius
  if (Object.keys(propsPatch).length > 0) {
    const borderIds = store.selectedWidgets.filter(w => BORDER_TYPES.includes(w.type)).map(w => w.id)
    store.batchUpdateWidgetProps(propsPatch, BORDER_PROPS, borderIds)
    borderForm.bg = null
    borderForm.borderColor = null
    borderForm.borderWidth = null
    borderForm.radius = null
  }
}
</script>

<style scoped>
.batch-panel {
  display: flex;
  flex-direction: column;
  height: 100%;
  overflow: hidden;
}
.batch-header {
  padding: 10px 12px;
  border-bottom: 1px solid #2a3b4d;
}
.batch-count {
  font-size: 13px;
  color: #409eff;
  font-weight: bold;
}
.prop-group {
  padding: 10px 12px;
  border-bottom: 1px solid #2a3b4d;
}
.prop-label {
  font-size: 11px;
  color: #8899aa;
  margin-bottom: 8px;
  text-transform: uppercase;
  display: flex;
  align-items: center;
  gap: 8px;
}
.prop-hint {
  font-size: 10px;
  color: #667788;
  text-transform: none;
  font-weight: normal;
}
.prop-row {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 8px;
}
.prop-key {
  font-size: 11px;
  color: #99aabb;
  width: 48px;
  text-align: right;
  flex-shrink: 0;
}
.support-badge {
  font-size: 10px;
  color: #e6a23c;
  background: rgba(230,162,60,0.15);
  padding: 2px 6px;
  border-radius: 3px;
}
:deep(.el-tabs__item) {
  font-size: 12px !important;
  height: 36px !important;
  line-height: 36px !important;
}
:deep(.el-tabs__content) {
  overflow-y: auto;
  height: calc(100% - 37px);
}
</style>
