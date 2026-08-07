<template>
  <div class="relative size-full overflow-x-hidden">
    <div class="flex flex-col gap-3 p-3" :style="padding">
      <div v-if="dnsStatus === 'absent'" class="alert alert-warning">
        <span>{{ $t('fivegpnDnsAbsent') }}</span>
      </div>
      <div v-else-if="dnsStatus === 'error'" class="alert alert-error">
        <span>{{ dnsError }}</span>
      </div>

      <div class="base-container flex flex-col gap-3 p-3">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div>
            <div class="text-base font-semibold">{{ $t('fivegpnRouting') }}</div>
            <div class="text-xs opacity-70">{{ $t('fivegpnRoutingHint') }}</div>
          </div>
          <button class="btn btn-sm" @click="refreshDns">
            {{ $t('fivegpnInterceptionRefresh') }}
          </button>
        </div>

        <div v-if="notice" class="alert py-2" :class="noticeError ? 'alert-error' : 'alert-success'">
          <span>{{ notice }}</span>
        </div>

        <div class="flex flex-wrap gap-2">
          <select v-model="intent" class="select select-sm w-32">
            <option value="proxy">{{ $t('fivegpnIntentProxy') }}</option>
            <option value="direct">{{ $t('fivegpnIntentDirect') }}</option>
            <option value="block">{{ $t('fivegpnIntentBlock') }}</option>
          </select>
          <select v-model="mode" class="select select-sm w-44">
            <option value="auto">{{ $t('fivegpnRoutingModeAuto') }}</option>
            <option value="github">{{ $t('fivegpnRoutingModeGithub') }}</option>
            <option value="override">{{ $t('fivegpnRoutingModeOverride') }}</option>
            <option value="manual">{{ $t('fivegpnRoutingModeManual') }}</option>
          </select>
          <button class="btn btn-sm" :disabled="!draft || !source.trim()" @click="convert">
            {{ $t('fivegpnRoutingConvert') }}
          </button>
          <button class="btn btn-sm btn-primary" :disabled="!draft || converted.length === 0" @click="saveConverted">
            {{ $t('save') }}
          </button>
        </div>

        <textarea
          v-model="source"
          class="textarea textarea-bordered min-h-48 w-full font-mono text-xs"
          :placeholder="$t('fivegpnRoutingPlaceholder')"
        />

        <div v-if="converted.length" class="rounded-box border-base-content/10 border p-3">
          <div class="mb-2 text-sm font-medium">
            {{ $t('fivegpnRoutingPreview') }} ({{ converted.length }})
          </div>
          <div class="max-h-72 overflow-auto">
            <table class="table-xs table">
              <thead>
                <tr>
                  <th>{{ $t('fivegpnVerdict') }}</th>
                  <th>{{ $t('type') }}</th>
                  <th>{{ $t('fivegpnRuleValue') }}</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="rule in converted" :key="rule.id">
                  <td>{{ $t(INTENT_LABEL[rule.intent]) }}</td>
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
        <div v-if="!draft" class="text-sm opacity-70">{{ $t('fivegpnLoading') }}</div>
        <div v-else-if="!manualRules.length" class="text-sm opacity-70">
          {{ $t('fivegpnRoutingEmpty') }}
        </div>
        <div v-else class="overflow-x-auto">
          <table class="table-xs table">
            <thead>
              <tr>
                <th>{{ $t('fivegpnVerdict') }}</th>
                <th>{{ $t('type') }}</th>
                <th>{{ $t('fivegpnRuleValue') }}</th>
                <th></th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="rule in manualRules" :key="rule.id" :class="{ 'opacity-50': !rule.enabled }">
                <td>{{ $t(INTENT_LABEL[rule.intent]) }}</td>
                <td>{{ $t(KIND_LABEL[rule.kind]) }}</td>
                <td class="font-mono">{{ rule.value }}</td>
                <td class="text-right">
                  <button class="btn btn-ghost btn-xs" @click="removeRule(rule.id)">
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
        <div v-if="subscriptionRules.length" class="overflow-x-auto">
          <table class="table-xs table">
            <tbody>
              <tr v-for="rule in subscriptionRules" :key="rule.id">
                <td>{{ $t(INTENT_LABEL[rule.intent]) }}</td>
                <td class="font-mono">{{ rule.value }}</td>
                <td class="text-right">
                  <button class="btn btn-ghost btn-xs" @click="removeRule(rule.id)">
                    {{ $t('delete') }}
                  </button>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
        <div v-else class="text-sm opacity-70">{{ $t('fivegpnSubNone') }}</div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import type { FiveGPNDnsDocument, FiveGPNPolicyRule } from '@/api/fivegpn'
import { dnsDocument, dnsError, dnsStatus, refreshDns, saveDns } from '@/assembly/fivegpn/dns'
import { usePaddingForViews } from '@/composables/paddingViews'
import { computed, onMounted, ref, watch } from 'vue'

type ImportMode = 'auto' | 'github' | 'override' | 'manual'
type RuleIntent = FiveGPNPolicyRule['intent']

const { padding } = usePaddingForViews({ offsetTop: 12, offsetBottom: 8 })

const mode = ref<ImportMode>('auto')
const intent = ref<RuleIntent>('proxy')
const source = ref('')
const draft = ref<FiveGPNDnsDocument | null>(null)
const converted = ref<FiveGPNPolicyRule[]>([])
const notice = ref('')
const noticeError = ref(false)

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

const cloneDocument = (document: FiveGPNDnsDocument) => JSON.parse(JSON.stringify(document)) as FiveGPNDnsDocument

watch(
  dnsDocument,
  (document) => {
    draft.value = document ? cloneDocument(document) : null
  },
  { immediate: true },
)

const manualRules = computed(() => (draft.value?.policy.rules ?? []).filter((rule) => rule.kind !== 'subscription'))
const subscriptionRules = computed(() => (draft.value?.policy.rules ?? []).filter((rule) => rule.kind === 'subscription'))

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

  const match = cleaned.match(/^(DOMAIN-SUFFIX|DOMAIN-KEYWORD|DOMAIN|HOST-SUFFIX|HOST-KEYWORD|HOST),\s*([^,]+)(?:,|$)/i)
  if (match) {
    const tag = match[1].toUpperCase()
    const value = cleanDomain(match[2])
    if (!value) return null
    if (tag.endsWith('SUFFIX')) return { kind: 'domain-suffix', value }
    if (tag.endsWith('KEYWORD')) return { kind: 'domain-keyword', value }
    return { kind: 'domain', value }
  }

  const hostRewrite = cleaned.match(/(?:host|hostname|hosts|domain|domains)\s*[:=]\s*['"]?([^'"\]\n]+)/i)
  if (mode.value === 'override' && hostRewrite) {
    const value = cleanDomain(hostRewrite[1].split(/[ ,]/)[0])
    return value ? { kind: 'domain-suffix', value } : null
  }

  const value = cleanDomain(cleaned)
  if (!/^[a-z0-9*_.-]+\.[a-z0-9.-]+$/i.test(value)) return null
  return { kind: value.includes('*') ? 'domain-keyword' : 'domain-suffix', value: value.replace(/\*/g, '') }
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
      enabled: true,
      ...(rule.kind === 'subscription' ? { format: 'clash', intervalSeconds: 86400 } : {}),
    }))
  converted.value = dedupe(rules)
  setNotice(converted.value.length ? '' : 'No usable rule was found.', converted.value.length === 0)
}

const saveDraft = async (document: FiveGPNDnsDocument) => {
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

onMounted(refreshDns)
</script>
