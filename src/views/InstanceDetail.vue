<script setup lang="ts">
import type { CurrencyCode } from '@/utils/financeHelper'
import { Icon } from '@iconify/vue'
import { computed, defineAsyncComponent, onMounted, onUnmounted, ref, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { Button } from '@/components/ui/button'
import { CardX } from '@/components/ui/card-x'
import { Empty } from '@/components/ui/empty'
import { ProgressThin } from '@/components/ui/progress-thin'
import { useAppStore } from '@/stores/app'
import { useNodesStore } from '@/stores/nodes'
import * as financeHelper from '@/utils/financeHelper'
import { formatBytesPerSecondWithConfig, formatBytesWithConfig, formatDateTime, formatRelativeTime, formatUptimeWithFormat, getStatus } from '@/utils/helper'
import { nodeTrafficUsed } from '@/utils/nodeHealth'
import { applyOfflineLast, applyPinnedFirst } from '@/utils/nodeSortHelper'
import { getOSImage, getOSName } from '@/utils/osImageHelper'
import { getRegionCode, getRegionDisplayName } from '@/utils/regionHelper'
import { getBillingCycleText, getExpireStatus, getExpireText } from '@/utils/tagHelper'

const LoadChart = defineAsyncComponent(() => import('@/components/LoadChart.vue'))
const PingChart = defineAsyncComponent(() => import('@/components/PingChart.vue'))
const ReturnRoutePanel = defineAsyncComponent(() => import('@/components/ReturnRoutePanel.vue'))

const route = useRoute()
const router = useRouter()

const appStore = useAppStore()
const nodesStore = useNodesStore()
const exchangeRates = ref(financeHelper.DEFAULT_EXCHANGE_RATES)
const financeBaseCurrency = ref<CurrencyCode>('CNY')

onMounted(async () => {
  window.scrollTo({ top: 0, behavior: 'instant' })
  financeBaseCurrency.value = financeHelper.getStoredFinanceCurrency()

  const { rates } = await financeHelper.getDailyExchangeRates()
  exchangeRates.value = rates
})

const formatBytes = (bytes: number) => formatBytesWithConfig(bytes, appStore.byteDecimals)
const formatBytesPerSecond = (bytes: number) => formatBytesPerSecondWithConfig(bytes, appStore.byteDecimals)
const formatUptime = (seconds: number) => formatUptimeWithFormat(seconds, 'minute')

const data = computed(() => nodesStore.nodes.find(node => node.uuid === route.params.id))

// 上一台/下一台：顺序与首页默认一致（置顶在前、离线垫底）
const orderedNodes = computed(() => applyOfflineLast(applyPinnedFirst([...nodesStore.nodes], appStore.pinnedNodes)))
const currentIndex = computed(() => orderedNodes.value.findIndex(node => node.uuid === route.params.id))
const prevNode = computed(() => currentIndex.value > 0 ? orderedNodes.value[currentIndex.value - 1] : null)
const nextNode = computed(() => currentIndex.value > -1 && currentIndex.value < orderedNodes.value.length - 1
  ? orderedNodes.value[currentIndex.value + 1]
  : null)

function switchNode(node: { uuid: string } | null | undefined) {
  if (node)
    router.replace({ name: 'instance-detail', params: { id: node.uuid } })
}

function handleKeydown(e: KeyboardEvent) {
  if (e.defaultPrevented || e.altKey || e.ctrlKey || e.metaKey || e.shiftKey)
    return
  const target = e.target as HTMLElement | null
  if (target && (target.tagName === 'INPUT' || target.tagName === 'TEXTAREA' || target.isContentEditable))
    return
  if (e.key === 'ArrowLeft')
    switchNode(prevNode.value)
  else if (e.key === 'ArrowRight')
    switchNode(nextNode.value)
}

onMounted(() => window.addEventListener('keydown', handleKeydown))
onUnmounted(() => window.removeEventListener('keydown', handleKeydown))

// 组件在同路由不同参数间复用，切换节点时回到顶部
watch(() => route.params.id, () => {
  window.scrollTo({ top: 0, behavior: 'instant' })
})

interface InfoItem {
  label: string
  value: string
  wide?: boolean
  os?: boolean
}

interface MetricCard {
  label: string
  value: string
  unit?: string
  valueClass?: string
}

const EXPIRES_IN_SUFFIX_REGEX = /^(\d+)\s*(天|days?)$/i
const CURRENCY_SUFFIX_REGEX = /^(\S.*\S)\s+([A-Z]{3})$/

function formatFinanceMetricValue(amountCNY: number, currency: CurrencyCode): string {
  const targetRate = exchangeRates.value[currency] || 1
  const formattedValue = financeHelper.formatFinanceAmount(amountCNY * targetRate, currency)
  return `${formattedValue.symbol}${formattedValue.value} ${formattedValue.currency}`
}

function splitMetricValue(value: string): { value: string, unit?: string } {
  const cycleIndex = value.indexOf(' / ')
  if (cycleIndex > -1) {
    return {
      value: value.slice(0, cycleIndex),
      unit: value.slice(cycleIndex),
    }
  }

  const expiresInMatch = value.match(EXPIRES_IN_SUFFIX_REGEX)
  if (expiresInMatch) {
    return {
      value: expiresInMatch[1] ?? value,
      unit: expiresInMatch[2] ?? undefined,
    }
  }

  const currencyMatch = value.match(CURRENCY_SUFFIX_REGEX)
  if (currencyMatch) {
    return {
      value: currencyMatch[1] ?? value,
      unit: currencyMatch[2] ?? undefined,
    }
  }

  return { value }
}

const nodePriceText = computed(() => {
  if (!data.value)
    return '-'

  const priceCNY = financeHelper.calculateValueCNY(data.value, exchangeRates.value)
  if (priceCNY <= 0)
    return formatFinanceMetricValue(0, financeBaseCurrency.value)

  return `${formatFinanceMetricValue(priceCNY, financeBaseCurrency.value)} / ${getBillingCycleText(data.value.billing_cycle, appStore.lang)}`
})

const monthlyAverageCostText = computed(() => {
  if (!data.value)
    return '-'

  if (Number(data.value.billing_cycle) <= 0)
    return appStore.lang === 'zh-CN' ? '不适用' : 'N/A'

  const monthlyAverageCost = financeHelper.calculateMonthlyAverageCostCNY(data.value, exchangeRates.value)
  return `${formatFinanceMetricValue(monthlyAverageCost, financeBaseCurrency.value)} / 月`
})

const remainingTimeText = computed(() => {
  if (!data.value?.expired_at)
    return '-'

  return getExpireText(data.value.expired_at, appStore.lang)
})

const remainingValueText = computed(() => {
  if (!data.value)
    return '-'

  const remainingValueCNY = financeHelper.calculateRemainingValueCNY(data.value, exchangeRates.value)
  return formatFinanceMetricValue(remainingValueCNY, financeBaseCurrency.value)
})

const remainingTimeValueClass = computed(() => {
  if (!data.value?.expired_at)
    return ''

  const status = getExpireStatus(data.value.expired_at)
  if (status === 'expired' || status === 'critical')
    return 'text-destructive'
  if (status === 'warning')
    return 'text-orange-600 dark:text-orange-400'
  if (status === 'long_term')
    return 'text-muted-foreground'
  return 'text-emerald-600 dark:text-emerald-400'
})

const metricCards = computed<MetricCard[]>(() => {
  if (!data.value)
    return []

  const nodePrice = splitMetricValue(nodePriceText.value)
  const monthlyAverageCost = splitMetricValue(monthlyAverageCostText.value)
  const remainingTime = splitMetricValue(remainingTimeText.value)
  const remainingValue = splitMetricValue(remainingValueText.value)

  return [
    {
      label: '节点价格',
      value: nodePrice.value,
      unit: nodePrice.unit,
    },
    {
      label: '月均支出',
      value: monthlyAverageCost.value,
      unit: monthlyAverageCost.unit,
    },
    {
      label: '剩余时间',
      value: remainingTime.value,
      unit: remainingTime.unit,
      valueClass: remainingTimeValueClass.value,
    },
    {
      label: '剩余价值',
      value: remainingValue.value,
      unit: remainingValue.unit,
    },
  ]
})

const isUnset = (value?: string) => !value || value === 'None' || value === 'none'

// 配置信息：一张卡片内的 4 列定义网格，CPU 与最后上报各占两列
const specs = computed<InfoItem[]>(() => [
  { label: 'CPU', value: data.value ? `${data.value.cpu_name} × ${data.value.cpu_cores}` : '-', wide: true },
  { label: '架构', value: data.value?.arch || '-' },
  { label: '虚拟化', value: data.value?.virtualization || '-' },
  { label: '操作系统', value: data.value?.os || '-', os: true },
  { label: '内核版本', value: data.value?.kernel_version || '-' },
  { label: '内存', value: formatBytes(data.value?.mem_total ?? 0) },
  { label: '内存交换', value: formatBytes(data.value?.swap_total ?? 0) },
  { label: '硬盘', value: formatBytes(data.value?.disk_total ?? 0) },
  { label: 'GPU', value: isUnset(data.value?.gpu_name) ? '无' : data.value!.gpu_name! },
  { label: data.value?.online ? '最后上报' : '最后在线', value: `${formatDateTime(data.value?.time)} · ${formatRelativeTime(data.value?.time, nodesStore.now)}`, wide: true },
])

const percent = (used?: number, total?: number) => (used ?? 0) / (total || 1) * 100
const trafficUsed = computed(() => data.value ? nodeTrafficUsed(data.value) : 0)
const trafficPercentage = computed(() => (data.value?.traffic_limit ?? 0) > 0 ? Math.min(trafficUsed.value / data.value!.traffic_limit * 100, 100) : 0)

// 实时用量：与首页节点卡片同一套「标签 / 数值 / 细进度条 / 明细」
const usage = computed(() => {
  const node = data.value
  if (!node)
    return []
  const mem = percent(node.ram, node.mem_total)
  const disk = percent(node.disk, node.disk_total)
  return [
    { label: 'CPU', value: `${(node.cpu ?? 0).toFixed(1)}%`, percentage: node.cpu ?? 0, detail: `负载 ${(node.load ?? 0).toFixed(2)} / ${(node.load5 ?? 0).toFixed(2)} / ${(node.load15 ?? 0).toFixed(2)}` },
    { label: '内存', value: `${mem.toFixed(1)}%`, percentage: mem, detail: `${formatBytes(node.ram ?? 0)} / ${formatBytes(node.mem_total ?? 0)}` },
    { label: '硬盘', value: `${disk.toFixed(1)}%`, percentage: disk, detail: `${formatBytes(node.disk ?? 0)} / ${formatBytes(node.disk_total ?? 0)}` },
    { label: '流量', value: node.traffic_limit > 0 ? `${trafficPercentage.value.toFixed(1)}%` : '不限量', percentage: trafficPercentage.value, detail: `${formatBytes(trafficUsed.value)} / ${node.traffic_limit > 0 ? formatBytes(node.traffic_limit) : '∞'}` },
  ]
})
const live = computed(() => {
  const node = data.value
  if (!node)
    return []
  return [
    { label: '上行', icon: 'tabler:arrow-up-right', value: formatBytesPerSecond(node.net_out ?? 0), detail: `累计 ${formatBytes(node.net_total_up ?? 0)}` },
    { label: '下行', icon: 'tabler:arrow-down-left', value: formatBytesPerSecond(node.net_in ?? 0), detail: `累计 ${formatBytes(node.net_total_down ?? 0)}` },
    { label: '连接', icon: 'tabler:plug-connected', value: `${(node.connections ?? 0).toLocaleString()} / ${(node.connections_udp ?? 0).toLocaleString()}`, detail: 'TCP / UDP' },
    { label: '运行', icon: 'tabler:clock-hour-4', value: formatUptime(node.uptime ?? 0), detail: `${node.process ?? 0} 个进程` },
  ]
})

// 没填价格也没填到期时间的节点不显示费用栏
const hasBilling = computed(() => Boolean(data.value && (Number(data.value.price) !== 0 || data.value.expired_at)))
</script>

<template>
  <div class="instance-detail space-y-4 py-6">
    <div v-if="!data" class="p-4">
      <CardX>
        <Empty description="节点不存在或已被删除">
          <template #extra>
            <Button @click="router.push('/')">
              返回首页
            </Button>
          </template>
        </Empty>
      </CardX>
    </div>

    <template v-else>
      <div class="px-4">
        <section class="glass-surface rounded-2xl border border-white/70 dark:border-white/10 p-4 sm:p-5">
          <div class="flex items-center gap-3">
            <Button variant="ghost" size="icon-sm" aria-label="返回首页" class="shrink-0 bg-background/50 hover:bg-background" @click="router.push('/')">
              <Icon icon="tabler:arrow-left" :width="16" :height="16" />
            </Button>
            <img :src="`/images/flags/${getRegionCode(data.region)}.svg`" :alt="getRegionDisplayName(data.region)" class="size-6 shrink-0">
            <div class="min-w-0">
              <h1 class="flex items-center gap-2.5 text-lg font-semibold leading-tight">
                <span class="truncate">{{ data.name }}</span>
                <span class="inline-flex shrink-0 items-center gap-1.5 text-xs font-normal" :class="data.online ? 'text-primary' : 'text-destructive'">
                  <span class="size-1.5 rounded-full bg-current" />{{ data.online ? '在线' : '离线' }}
                </span>
              </h1>
              <p class="mt-1 flex items-center gap-1.5 truncate text-xs text-muted-foreground">
                <img :src="getOSImage(data.os)" :alt="getOSName(data.os)" class="size-3.5 shrink-0">
                {{ getOSName(data.os) }} · {{ data.cpu_cores }} 核 · {{ formatBytes(data.mem_total ?? 0) }} 内存 · {{ data.arch }}
              </p>
            </div>
            <div class="ml-auto flex shrink-0 items-center gap-1">
              <span v-if="currentIndex > -1" class="mr-1 hidden text-xs tabular-nums text-muted-foreground sm:inline">
                {{ currentIndex + 1 }} / {{ orderedNodes.length }}
              </span>
              <Button
                variant="ghost" size="icon-sm" class="bg-background/50 hover:bg-background"
                :disabled="!prevNode" :title="prevNode ? `上一台：${prevNode.name}（←）` : '已是第一台'"
                @click="switchNode(prevNode)"
              >
                <Icon icon="tabler:chevron-left" :width="16" :height="16" />
              </Button>
              <Button
                variant="ghost" size="icon-sm" class="bg-background/50 hover:bg-background"
                :disabled="!nextNode" :title="nextNode ? `下一台：${nextNode.name}（→）` : '已是最后一台'"
                @click="switchNode(nextNode)"
              >
                <Icon icon="tabler:chevron-right" :width="16" :height="16" />
              </Button>
            </div>
          </div>

          <template v-if="data.online">
            <div class="mt-5 grid grid-cols-2 gap-x-6 gap-y-4 lg:grid-cols-4">
              <div v-for="item in usage" :key="item.label" class="flex min-w-0 flex-col gap-1.5">
                <div class="flex items-baseline justify-between gap-1">
                  <span class="text-xs text-muted-foreground">{{ item.label }}</span>
                  <span class="text-base font-semibold tabular-nums">{{ item.value }}</span>
                </div>
                <ProgressThin :percentage="item.percentage" :status="getStatus(item.percentage)" :height="4" />
                <div class="truncate text-[11px] text-muted-foreground" :title="item.detail">
                  {{ item.detail }}
                </div>
              </div>
            </div>
            <div class="mt-4 grid grid-cols-2 gap-x-6 gap-y-4 border-t border-foreground/[0.07] pt-4 lg:grid-cols-4">
              <div v-for="item in live" :key="item.label" class="min-w-0">
                <div class="flex items-baseline justify-between gap-1">
                  <span class="flex items-center gap-1 self-center text-xs text-muted-foreground"><Icon :icon="item.icon" width="12" />{{ item.label }}</span>
                  <span class="truncate text-base font-semibold tabular-nums">{{ item.value }}</span>
                </div>
                <div class="mt-1 truncate text-[11px] text-muted-foreground">
                  {{ item.detail }}
                </div>
              </div>
            </div>
          </template>
          <div v-else class="mt-5 rounded-xl bg-muted/50 px-4 py-5 text-center text-sm">
            最后在线 · {{ formatRelativeTime(data.time, nodesStore.now) }}
            <span class="ml-2 text-xs text-muted-foreground">{{ formatDateTime(data.time) }}</span>
          </div>
        </section>
      </div>

      <div class="px-4">
        <section class="glass-surface rounded-2xl border border-white/70 dark:border-white/10 p-4 sm:p-5">
          <h2 class="text-sm font-semibold">
            配置信息
          </h2>
          <dl class="mt-4 grid grid-cols-2 gap-x-6 gap-y-4 lg:grid-cols-4">
            <div v-for="item in specs" :key="item.label" class="min-w-0" :class="item.wide ? 'col-span-2' : ''">
              <dt class="text-xs text-muted-foreground">
                {{ item.label }}
              </dt>
              <dd class="mt-1 flex min-w-0 items-center gap-1.5 text-sm">
                <img v-if="item.os" :src="getOSImage(data.os)" alt="" class="size-4 shrink-0">
                <span class="truncate" :title="item.value">{{ item.value }}</span>
              </dd>
            </div>
          </dl>
          <dl v-if="hasBilling" class="mt-4 grid grid-cols-2 gap-x-6 gap-y-4 border-t border-foreground/[0.07] pt-4 lg:grid-cols-4">
            <div v-for="item in metricCards" :key="item.label" class="min-w-0">
              <dt class="text-xs text-muted-foreground">
                {{ item.label }}
              </dt>
              <dd class="mt-1 flex min-w-0 items-baseline gap-1 text-sm font-medium" :class="item.valueClass">
                <span class="truncate">{{ item.value }}</span>
                <span v-if="item.unit" class="shrink-0 text-[11px] font-normal text-muted-foreground">{{ item.unit }}</span>
              </dd>
            </div>
          </dl>
        </section>
      </div>

      <ReturnRoutePanel :key="data.uuid" :uuid="data.uuid" :online="data.online" class="px-4" />
      <LoadChart :key="data.uuid" :uuid="data.uuid" class="px-4" />
      <PingChart :key="data.uuid" :uuid="data.uuid" :online="data.online" :last-seen="data.time" class="px-4" />
    </template>
  </div>
</template>
