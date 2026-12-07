<script setup lang="ts">
import type { RouteCarrier } from '@/utils/returnRoute'
import { computed } from 'vue'
import { useNodesStore } from '@/stores/nodes'
import { useReturnRoutesStore } from '@/stores/returnRoutes'
import { formatDateTime } from '@/utils/helper'
import { carrierNames, cityName, routeTextTone } from '@/utils/returnRoute'

// embedded：接在三网延迟面板下方，列与上方的电信/联通/移动对齐，线路名省去运营商前缀
const props = defineProps<{ uuid: string, embedded?: boolean }>()
const routes = useReturnRoutesStore()
const nodes = useNodesStore()
const snapshot = computed(() => routes.summaries[props.uuid])
const stale = computed(() => snapshot.value && nodes.now.getTime() - Date.parse(snapshot.value.measured_at) > 7 * 86400_000)
const order: RouteCarrier[] = ['CT', 'CU', 'CM']
const cells = computed(() => order.map((carrier) => {
  const route = snapshot.value?.routes.find(value => value.carrier === carrier)
  const known = route && route.classification.confidence !== 'inconclusive'
  if (!snapshot.value)
    return { carrier, name: carrierNames[carrier], label: '—', tone: 'text-muted-foreground/50 font-normal', title: '尚未采集回程线路' }
  return {
    carrier,
    name: carrierNames[carrier],
    label: known ? route.classification.label.replace(carrierNames[carrier], '').trim() : '未识别',
    tone: known ? routeTextTone(route) : 'text-muted-foreground/70 font-normal',
    title: route ? `${route.classification.label} · ${route.classification.evidence}` : '暂无数据',
  }
}))
</script>

<template>
  <div class="p-2.5" :class="embedded ? 'border-t border-foreground/[0.07]' : ''">
    <div class="mb-1.5 flex items-center justify-between gap-1 text-[11px] text-muted-foreground">
      <span>三网回程{{ snapshot ? ` · ${cityName(snapshot.city)}` : '' }}</span>
      <span v-if="snapshot" :title="`采集于 ${formatDateTime(snapshot.measured_at)}`">{{ stale ? '超过 7 天' : '' }}</span>
      <span v-else>未采集</span>
    </div>
    <div class="grid grid-cols-3 gap-2">
      <span v-for="cell in cells" :key="cell.carrier" class="flex min-w-0 flex-col gap-0.5" :title="cell.title">
        <span v-if="!embedded" class="text-[11px] text-muted-foreground">{{ cell.name }}</span>
        <span class="truncate text-xs font-medium" :class="cell.tone">{{ cell.label }}</span>
      </span>
    </div>
  </div>
</template>
