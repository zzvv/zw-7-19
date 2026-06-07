<template>
  <div class="border-widget" :style="widgetStyle">
    <div class="corner tl" :style="cornerStyle" />
    <div class="corner tr" :style="cornerStyle" />
    <div class="corner bl" :style="cornerStyle" />
    <div class="corner br" :style="cornerStyle" />
    <div class="content"><slot /></div>
  </div>
</template>

<script setup>
const props = defineProps({
  color: { type: String, default: '#409eff' },
  style: { type: String, default: 'tech' },
  bg: { type: String, default: 'rgba(13,27,42,0.6)' },
  borderColor: { type: String, default: null },
  borderWidth: { type: Number, default: 1 },
  radius: { type: Number, default: 0 }
})

const effectiveBorderColor = props.borderColor || props.color

const widgetStyle = {
  borderColor: effectiveBorderColor,
  borderWidth: props.borderWidth + 'px',
  borderRadius: props.radius + 'px',
  background: props.bg,
  boxShadow: `inset 0 0 20px ${effectiveBorderColor}33`
}

const cornerStyle = {
  borderColor: effectiveBorderColor
}
</script>

<style scoped>
.border-widget { width: 100%; height: 100%; border-style: solid; position: relative; }
.corner { position: absolute; width: 12px; height: 12px; border-color: inherit; }
.corner.tl { top: -1px; left: -1px; border-top: 2px solid; border-left: 2px solid; }
.corner.tr { top: -1px; right: -1px; border-top: 2px solid; border-right: 2px solid; }
.corner.bl { bottom: -1px; left: -1px; border-bottom: 2px solid; border-left: 2px solid; }
.corner.br { bottom: -1px; right: -1px; border-bottom: 2px solid; border-right: 2px solid; }
.content { position: absolute; inset: 8px; }
</style>
