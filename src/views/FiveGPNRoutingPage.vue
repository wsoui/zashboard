<template>
  <div class="relative size-full overflow-x-hidden">
    <div
      class="flex flex-col gap-3 p-3"
      :style="padding"
    >
      <div
        v-if="dnsStatus === 'absent'"
        class="alert alert-warning"
      >
        <span>{{ $t('fivegpnDnsAbsent') }}</span>
      </div>
      <div
        v-else-if="dnsStatus === 'error'"
        class="alert alert-error"
      >
        <span>{{ dnsError }}</span>
      </div>

      <div class="base-container flex flex-col gap-3 p-3">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div>
            <div class="text-base font-semibold">{{ $t('fivegpnRouting') }}</div>
            <div class="text-xs opacity-70">{{ $t('fivegpnRoutingHint') }}</div>
          </div>
          <button
            class="btn btn-sm"
            @click="refreshDns"
          >
            {{ $t('fivegpnInterceptionRefresh') }}
          </button>
        </div>

        <div
          v-if="notice"
          class="alert py-2"
          :class="noticeError ? 'alert-error' : 'alert-success'"
        >
          <span>{{ notice }}</span>
        </div>

        <div
          v-if="fallbackError"
          class="alert alert-warning py-2"
        >
          <span>{{ fallbackError }}</span>
        </div>

        <div class="flex flex-wrap gap-2">
          <select
            v-model="intent"
            class="select select-sm w-32"
          >
            <option value="proxy">{{ $t('fivegpnIntentProxy') }}</option>
            <option value="direct">{{ $t('fivegpnIntentDirect') }}</option>
            <option value="block">{{ $t('fivegpnIntentBlock') }}</option>
          </select>
          <select
            v-if="intent === 'proxy'"
            v-model="egressGroup"
            class="select select-sm w-48"
          >
            <option
              v-for="group in availableEgressGroups"
              :key="group"
              :value="group"
            >
              {{ group }}
            </option>
          </select>
          <select
            v-model="mode"
            class="select select-sm w-44"
          >
            <option value="auto">{{ $t('fivegpnRoutingModeAuto') }}</option>
            <option value="github">{{ $t('fivegpnRoutingModeGithub') }}</option>
            <option value="override">{{ $t('fivegpnRoutingModeOverride') }}</option>
            <option value="manual">{{ $t('fivegpnRoutingModeManual') }}</option>
          </select>
          <button
            class="btn btn-sm"
            :disabled="!canConvert"
            @click="convert"
          >
            {{ $t('fivegpnRoutingConvert') }}
          </button>
          <button
            class="btn btn-sm btn-primary"
            :disabled="!draft || converted.length === 0"
            @click="saveConverted"
          >
            {{ $t('save') }}
          </button>
        </div>

        <textarea
          v-model="source"
          class="textarea textarea-bordered min-h-48 w-full font-mono text-xs"
          :placeholder="$t('fivegpnRoutingPlaceholder')"
        />

        <div
          v-if="converted.length"
          class="rounded-box border-base-content/10 border p-3"
        >
          <div class="mb-2 text-sm font-medium">
            {{ $t('fivegpnRoutingPreview') }} ({{ converted.length }})
          </div>
          <div class="max-h-72 overflow-auto">
            <table class="table-xs table">
              <thead>
                <tr>
                  <th>{{ $t('fivegpnVerdict') }}</th>
                  <th>{{ $t('fivegpnRoutingProxyGroup') }}</th>
                  <th>{{ $t('type') }}</th>
                  <th>{{ $t('fivegpnRuleValue') }}</th>
                </tr>
              </thead>
              <tbody>
                <tr
                  v-for="rule in converted"
                  :key="rule.id"
                >
                  <td>{{ $t(INTENT_LABEL[rule.intent]) }}</td>
                  <td>{{ displayRuleEgress(rule) }}</td>
                  <td>{{ $t(KIND_LABEL[rule.kind]) }}</td>
                  <td class="font-mono">{{ rule.value }}</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>

      <div class="base-container flex flex-col gap-2 p-3">
        <div class="text-sm font-medium">
          {{ $t('fivegpnDnsRules') }}
          <template v-if="draft">({{ manualRules.length }})</template>
        </div>
        <div
          v-if="!draft"
          class="text-sm opacity-70"
        >
          {{ $t('fivegpnLoading') }}
        </div>
        <div
          v-else-if="!manualRules.length && !fallbackGroup"
          class="text-sm opacity-70"
        >
          {{ $t('fivegpnRoutingEmpty') }}
        </div>
        <div
          v-else
          class="overflow-x-auto"
        >
          <table class="table-xs table">
            <thead>
              <tr>
                <th>{{ $t('fivegpnVerdict') }}</th>
                <th>{{ $t('fivegpnRoutingProxyGroup') }}</th>
                <th>{{ $t('type') }}</th>
                <th>{{ $t('fivegpnRuleValue') }}</th>
                <th></th>
              </tr>
            </thead>
            <tbody>
              <tr v-if="fallbackGroup">
                <td>{{ $t('fivegpnFallbackRule') }}</td>
                <td>
                  <select
                    class="select select-xs w-48"
                    :value="fallbackGroup"
                    :disabled="savingFallback"
                    @change="setFallbackFromEvent"
                  >
                    <option
                      v-for="group in availableEgressGroups"
                      :key="group"
                      :value="group"
                    >
                      {{ group }}
                    </option>
                  </select>
                </td>
                <td>MATCH</td>
                <td class="font-mono">{{ $t('fivegpnFallbackMatch') }}</td>
                <td></td>
              </tr>
              <tr
                v-for="rule in manualRules"
                :key="rule.id"
                :class="{ 'opacity-50': !rule.enabled }"
              >
                <td>{{ $t(INTENT_LABEL[rule.intent]) }}</td>
                <td>
                  <select
                    v-if="rule.intent === 'proxy'"
                    class="select select-xs w-48"
                    :value="rule.egress_group ?? ''"
                    @change="setRuleEgressFromEvent(rule.id, $event)"
                  >
                    <option
                      v-for="group in availableEgressGroups"
                      :key="group"
                      :value="group"
                    >
                      {{ group }}
                    </option>
                  </select>
                  <span
                    v-else
                    class="opacity-50"
                    >—</span
                  >
                </td>
                <td>{{ $t(KIND_LABEL[rule.kind]) }}</td>
                <td class="font-mono">{{ rule.value }}</td>
                <td class="text-right">
                  <button
                    class="btn btn-ghost btn-xs"
                    @click="removeRule(rule.id)"
                  >
                    {{ $t('delete') }}
                  </button>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <div class="base-container flex flex-col gap-2 p-3">
        <div class="text-sm font-medium">
          {{ $t('fivegpnDnsSubscriptions') }}
          <template v-if="draft">({{ subscriptionRules.length }})</template>
        </div>
        <div
          v-if="subscriptionRules.length"
          class="overflow-x-auto"
        >
          <table class="table-xs table">
            <tbody>
              <tr
                v-for="rule in subscriptionRules"
                :key="rule.id"
              >
                <td>{{ $t(INTENT_LABEL[rule.intent]) }}</td>
                <td>
                  <select
                    v-if="rule.intent === 'proxy'"
                    class="select select-xs w-48"
                    :value="rule.egress_group ?? ''"
                    @change="setRuleEgressFromEvent(rule.id, $event)"
                  >
                    <option
                      v-for="group in availableEgressGroups"
                      :key="group"
                      :value="group"
                    >
                      {{ group }}
                    </option>
                  </select>
                  <span
                    v-else
                    class="opacity-50"
                    >—</span
                  >
                </td>
                <td class="font-mono">{{ rule.value }}</td>
                <td class="text-right">
                  <button
                    class="btn btn-ghost btn-xs"
                    @click="removeRule(rule.id)"
                  >
                    {{ $t('delete') }}
                  </button>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
        <div
          v-else
          class="text-sm opacity-70"
        >
          {{ $t('fivegpnSubNone') }}
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import type { FiveGPNDnsDocument, FiveGPNPolicyRule } from '@/api/fivegpn'
import { fetchFallbackAPI, putFallbackAPI } from '@/api/fivegpn'
import { dnsDocument, dnsError, dnsStatus, refreshDns, saveDns } from '@/assembly/fivegpn/dns'
import { refreshInterception } from '@/assembly/fivegpn/interception'
import { fetchProxies, proxyMap } from '@/assembly/proxies'
import { usePaddingForViews } from '@/composables/paddingViews'
import { GLOBAL } from '@/constant'
import { computed, onMounted, ref, watch } from 'vue'

type ImportMode = 'auto' | 'github' | 'override' | 'manual'
type RuleIntent = FiveGPNPolicyRule['intent']

const { padding } = usePaddingForViews({ offsetTop: 12, offsetBottom: 8 })
const mode = ref<ImportMode>('auto')
const intent = ref<RuleIntent>('proxy')
const egressGroup = ref('')
const source = ref('')
const draft = ref<FiveGPNDnsDocument | null>(null)
const converted = ref<FiveGPNPolicyRule[]>([])
const notice = ref('')
const noticeError = ref(false)
const fallbackRevision = ref('')
const fallbackGroup = ref('')
const fallbackError = ref('')
const savingFallback = ref(false)

const INTENT_LABEL: Record<FiveGPNPolicyRule['intent'], string> = {
  block: 'fivegpnIntentBlock',
  direct: 'fivegpnIntentDirect',
  proxy: 'fivegpnIntentProxy',
}

const KIND_LABEL: Record<FiveGPNPolicyRule['kind'], string> = {
  domain: 'fivegpnKindDomain',
  'domain-suffix': 'fivegpnKindSuffix',
  'domain-keyword': 'fivegpnKindKeyword',
  subscription: 'fivegpnDnsSubscriptions',
}

const cloneDocument = (document: FiveGPNDnsDocument) =>
  JSON.parse(JSON.stringify(document)) as FiveGPNDnsDocument

watch(
  dnsDocument,
  (document) => {
    draft.value = document ? cloneDocument(document) : null
  },
  { immediate: true },
)

const manualRules = computed(() =>
  (draft.value?.policy.rules ?? []).filter((rule) => rule.kind !== 'subscription'),
)
const subscriptionRules = computed(() =>
  (draft.value?.policy.rules ?? []).filter((rule) => rule.kind === 'subscription'),
)
const routeProxyTypes = new Set<string>([
  'shadowsocks',
  'shadowsocksr',
  'snell',
  'socks5',
  'http',
  'vmess',
  'vless',
  'trojan',
  'hysteria',
  'hysteria2',
  'wireguard',
  'tuic',
  'ssh',
  'mieru',
  'anytls',
  'sudoku',
  'masque',
  'trusttunnel',
  'shadowquic',
  'openvpn',
  'tailscale',
  'zerotier',
  'gostrelay',
])

const availableEgressGroups = computed(() => {
  const names = Object.values(proxyMap.value)
    .filter((proxy) => proxy.name && proxy.name !== GLOBAL)
    .filter((proxy) => routeProxyTypes.has(proxy.type.toLowerCase()))
    .map((proxy) => proxy.name)
  return Array.from(new Set(['DIRECT', ...names])).sort((prev, next) => prev.localeCompare(next))
})

const canConvert = computed(() => {
  if (!draft.value || !source.value.trim()) return false
  if (intent.value !== 'proxy') return true
  return !!egressGroup.value
})

watch(
  availableEgressGroups,
  (groups) => {
    if (groups.length && !groups.includes(egressGroup.value)) {
      egressGroup.value = groups[0]
    }
  },
  { immediate: true },
)

const setNotice = (message: string, error = false) => {
  notice.value = message
  noticeError.value = error
}

const id = () => `console-${Date.now().toString(36)}-${Math.random().toString(36).slice(2, 8)}`

const stripComment = (line: string) => line.replace(/\s+#.*$/, '').trim()
const cleanDomain = (value: string) =>
  value
    .replace(/^['"]|['"]$/g, '')
    .replace(/^\+\./, '')
    .replace(/^\*\./, '')
    .replace(/^\./, '')
    .trim()

const urlKind = (line: string): FiveGPNPolicyRule['kind'] | '' => {
  if (/^https?:\/\//i.test(line)) return 'subscription'
  return ''
}

const parseOne = (line: string): { kind: FiveGPNPolicyRule['kind']; value: string } | null => {
  const cleaned = stripComment(line)
  if (!cleaned || cleaned.startsWith('//') || cleaned.startsWith(';')) return null
  const asUrl = urlKind(cleaned)
  if (asUrl) return { kind: asUrl, value: cleaned }

  const match = cleaned.match(
    /^(DOMAIN-SUFFIX|DOMAIN-KEYWORD|DOMAIN|HOST-SUFFIX|HOST-KEYWORD|HOST),\s*([^,]+)(?:,|$)/i,
  )
  if (match) {
    const tag = match[1].toUpperCase()
    const value = cleanDomain(match[2])
    if (!value) return null
    if (tag.endsWith('SUFFIX')) return { kind: 'domain-suffix', value }
    if (tag.endsWith('KEYWORD')) return { kind: 'domain-keyword', value }
    return { kind: 'domain', value }
  }

  const hostRewrite = cleaned.match(
    /(?:host|hostname|hosts|domain|domains)\s*[:=]\s*['"]?([^'"\]\n]+)/i,
  )
  if (mode.value === 'override' && hostRewrite) {
    const value = cleanDomain(hostRewrite[1].split(/[ ,]/)[0])
    return value ? { kind: 'domain-suffix', value } : null
  }

  const value = cleanDomain(cleaned)
  if (!/^[a-z0-9*_.-]+\.[a-z0-9.-]+$/i.test(value)) return null
  return {
    kind: value.includes('*') ? 'domain-keyword' : 'domain-suffix',
    value: value.replace(/\*/g, ''),
  }
}

const dedupe = (rules: FiveGPNPolicyRule[]) => {
  const seen = new Set<string>()
  return rules.filter((rule) => {
    const key = `${rule.intent}\0${rule.kind}\0${rule.value}`
    if (seen.has(key)) return false
    seen.add(key)
    return true
  })
}

const normalizeRule = (rule: FiveGPNPolicyRule): FiveGPNPolicyRule => {
  if (rule.intent === 'proxy' && rule.egress_group) return rule
  const rest = { ...rule }
  delete rest.egress_group
  return rest
}

const hasMissingProxyTarget = (rules: FiveGPNPolicyRule[]) =>
  rules.some((rule) => rule.intent === 'proxy' && !rule.egress_group)

const hasUnavailableProxyTarget = (rules: FiveGPNPolicyRule[]) => {
  const available = new Set(availableEgressGroups.value)
  return rules.some(
    (rule) => rule.intent === 'proxy' && !!rule.egress_group && !available.has(rule.egress_group),
  )
}

const displayRuleEgress = (rule: FiveGPNPolicyRule) => {
  if (rule.intent !== 'proxy') return '—'
  return rule.egress_group || ''
}

const convert = () => {
  const rules = source.value
    .split(/\r?\n/)
    .map(parseOne)
    .filter((rule): rule is { kind: FiveGPNPolicyRule['kind']; value: string } => !!rule)
    .map((rule) => ({
      id: id(),
      kind: rule.kind,
      value: rule.value,
      intent: intent.value,
      ...(intent.value === 'proxy' && egressGroup.value ? { egress_group: egressGroup.value } : {}),
      enabled: true,
      ...(rule.kind === 'subscription' ? { format: 'clash', intervalSeconds: 86400 } : {}),
    }))
  converted.value = dedupe(rules)
  setNotice(converted.value.length ? '' : 'No usable rule was found.', converted.value.length === 0)
}

const saveDraft = async (document: FiveGPNDnsDocument) => {
  if (hasMissingProxyTarget(document.policy.rules)) {
    setNotice('Missing proxy target.', true)
    return false
  }
  if (hasUnavailableProxyTarget(document.policy.rules)) {
    setNotice('Select an available real proxy before saving.', true)
    return false
  }
  document.policy.rules = document.policy.rules.map(normalizeRule)
  const error = await saveDns(document)
  if (error) {
    setNotice(error, true)
    return false
  }
  setNotice('Saved.')
  return true
}

const saveConverted = async () => {
  if (!draft.value || !converted.value.length) return
  const next = cloneDocument(draft.value)
  next.policy.rules = dedupe([...next.policy.rules, ...converted.value])
  if (await saveDraft(next)) {
    draft.value = next
    converted.value = []
    source.value = ''
  }
}

const removeRule = async (ruleId: string) => {
  if (!draft.value) return
  const next = cloneDocument(draft.value)
  next.policy.rules = next.policy.rules.filter((rule) => rule.id !== ruleId)
  if (await saveDraft(next)) draft.value = next
}

const setRuleEgress = async (ruleId: string, group: string) => {
  if (!draft.value) return
  const next = cloneDocument(draft.value)
  next.policy.rules = next.policy.rules.map((rule) => {
    if (rule.id !== ruleId) return rule
    return normalizeRule({ ...rule, egress_group: group || undefined })
  })
  if (await saveDraft(next)) draft.value = next
}

const setRuleEgressFromEvent = (ruleId: string, event: Event) => {
  const target = event.target
  if (!(target instanceof HTMLSelectElement)) return
  setRuleEgress(ruleId, target.value)
}

const refreshFallback = async () => {
  fallbackError.value = ''
  try {
    const res = await fetchFallbackAPI()
    if (res.status !== 200 || !res.data) {
      fallbackError.value = `fallback returned ${res.status}`
      return
    }
    fallbackRevision.value = res.data.revision
    fallbackGroup.value = res.data.group
  } catch (e) {
    fallbackError.value = e instanceof Error ? e.message : String(e)
  }
}

const setFallback = async (group: string) => {
  if (!fallbackRevision.value || !group || group === fallbackGroup.value) return
  savingFallback.value = true
  fallbackError.value = ''
  try {
    const res = await putFallbackAPI({ revision: fallbackRevision.value, group })
    if (res.status === 200 && res.data) {
      fallbackRevision.value = res.data.revision
      fallbackGroup.value = res.data.group
      setNotice('Saved.')
      return
    }
    if (res.status === 409) {
      await refreshFallback()
      fallbackError.value = 'Conflict. Latest fallback was fetched; please retry.'
      return
    }
    fallbackError.value = `fallback returned ${res.status}`
  } catch (e) {
    fallbackError.value = e instanceof Error ? e.message : String(e)
  } finally {
    savingFallback.value = false
  }
}

const setFallbackFromEvent = (event: Event) => {
  const target = event.target
  if (!(target instanceof HTMLSelectElement)) return
  setFallback(target.value)
}

onMounted(() => {
  refreshDns()
  refreshFallback()
  refreshInterception(true)
  fetchProxies()
})
</script>
