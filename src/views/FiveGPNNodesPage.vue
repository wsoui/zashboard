<template>
  <div class="relative size-full overflow-x-hidden">
    <div
      class="flex flex-col gap-3 p-3"
      :style="padding"
    >
      <div class="base-container flex flex-col gap-3 p-3">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div>
            <div class="text-base font-semibold">{{ $t('fivegpnNodes') }}</div>
            <div class="text-xs opacity-70">{{ $t('fivegpnNodesHint') }}</div>
          </div>
          <button
            class="btn btn-sm"
            :disabled="loading"
            @click="refresh"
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

        <textarea
          v-model="content"
          class="textarea textarea-bordered min-h-40 w-full font-mono text-xs"
          :placeholder="$t('fivegpnNodesPastePlaceholder')"
        />

        <div
          v-if="editingName"
          class="flex flex-wrap items-center gap-2 text-xs opacity-80"
        >
          <span>{{ $t('fivegpnNodesEditing') }}:</span>
          <span class="badge badge-outline font-mono">{{ editingName }}</span>
          <button
            class="btn btn-ghost btn-xs"
            :disabled="working"
            @click="cancelEdit"
          >
            {{ $t('cancel') }}
          </button>
        </div>

        <div class="flex flex-wrap gap-2">
          <button
            class="btn btn-sm"
            :disabled="!!editingName || !canSubmit || working"
            @click="preview"
          >
            {{ $t('fivegpnNodesPreview') }}
          </button>
          <button
            class="btn btn-sm btn-primary"
            :disabled="!canSubmit || working"
            @click="editingName ? updateNode() : importNodes()"
          >
            {{ editingName ? $t('fivegpnNodesSaveCurrent') : $t('fivegpnNodesImport') }}
          </button>
        </div>

        <div
          v-if="previewAdded.length"
          class="rounded-box border-base-content/10 border p-3"
        >
          <div class="mb-2 text-sm font-medium">{{ $t('fivegpnNodesWillAdd') }}</div>
          <div class="flex flex-wrap gap-2">
            <span
              v-for="name in previewAdded"
              :key="name"
              class="badge badge-primary badge-outline"
            >
              {{ name }}
            </span>
          </div>
        </div>
      </div>

      <div class="base-container flex flex-col gap-2 p-3">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <span class="text-sm font-medium">
            {{ $t('fivegpnNodesCurrent') }}
            <template v-if="view">({{ view.nodes.length }})</template>
          </span>
          <span
            v-if="view?.revision"
            class="font-mono text-xs opacity-60"
            >{{ shortRevision }}</span
          >
        </div>

        <div
          v-if="loading"
          class="text-sm opacity-70"
        >
          {{ $t('fivegpnLoading') }}
        </div>
        <div
          v-else-if="!view?.nodes.length"
          class="text-sm opacity-70"
        >
          {{ $t('fivegpnNodesEmpty') }}
        </div>
        <div
          v-else
          class="overflow-x-auto"
        >
          <table class="table-xs table">
            <thead>
              <tr>
                <th>{{ $t('fivegpnName') }}</th>
                <th>{{ $t('type') }}</th>
                <th>{{ $t('fivegpnServer') }}</th>
                <th>{{ $t('port') }}</th>
                <th>{{ $t('proxyGroup') }}</th>
                <th></th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="node in view.nodes"
                :key="node.name"
              >
                <td class="font-mono">{{ node.name }}</td>
                <td>{{ node.type }}</td>
                <td class="font-mono">{{ textOf(node.server) }}</td>
                <td>{{ textOf(node.port) }}</td>
                <td>
                  <span
                    class="badge badge-xs"
                    :class="node.in_proxies ? 'badge-success' : 'badge-ghost'"
                  >
                    {{ node.in_proxies ? view.group : '—' }}
                  </span>
                </td>
                <td class="text-right">
                  <div class="flex items-center justify-end gap-2 whitespace-nowrap">
                    <button
                      class="btn btn-ghost btn-xs"
                      :disabled="working"
                      @click="editNode(node)"
                    >
                      {{ $t('edit') }}
                    </button>
                    <button
                      class="btn btn-error btn-outline btn-xs"
                      :disabled="working"
                      @click="remove(node.name)"
                    >
                      {{ $t('delete') }}
                    </button>
                  </div>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import type { FiveGPNNodeView, FiveGPNNodesView } from '@/api/fivegpn'
import {
  deleteNodeAPI,
  fetchNodesAPI,
  importNodesAPI as importNodesRequest,
  previewNodesAPI,
  updateNodeAPI,
} from '@/api/fivegpn'
import { usePaddingForViews } from '@/composables/paddingViews'
import { computed, onMounted, ref } from 'vue'

const { padding } = usePaddingForViews({ offsetTop: 12, offsetBottom: 8 })

const view = ref<FiveGPNNodesView | null>(null)
const content = ref('')
const loading = ref(false)
const working = ref(false)
const notice = ref('')
const noticeError = ref(false)
const previewAdded = ref<string[]>([])
const editingName = ref('')

const canSubmit = computed(() => !!view.value?.revision && !!content.value.trim())
const shortRevision = computed(() => view.value?.revision.slice(0, 12) ?? '')

const textOf = (value: unknown) =>
  value === undefined || value === null || value === '' ? '—' : String(value)

const setNotice = (message: string, error = false) => {
  notice.value = message
  noticeError.value = error
}

const messageOf = (error: unknown) => {
  const data = (error as { response?: { data?: { message?: string } } }).response?.data
  return data?.message || (error instanceof Error ? error.message : String(error))
}

const refresh = async () => {
  loading.value = true
  try {
    const res = await fetchNodesAPI()
    if (res.status === 200 && res.data) {
      view.value = res.data
      return
    }
    setNotice(`nodes returned ${res.status}`, true)
  } catch (e) {
    setNotice(messageOf(e), true)
  } finally {
    loading.value = false
  }
}

const preview = async () => {
  if (!view.value?.revision) return
  working.value = true
  previewAdded.value = []
  try {
    const res = await previewNodesAPI({ revision: view.value.revision, content: content.value })
    if (res.status === 200 && res.data) {
      previewAdded.value = res.data.added
      setNotice('', false)
      return
    }
    setNotice(`preview returned ${res.status}`, true)
  } catch (e) {
    setNotice(messageOf(e), true)
  } finally {
    working.value = false
  }
}

const importNodes = async () => {
  if (!view.value?.revision) return
  working.value = true
  try {
    const res = await importNodesRequest({ revision: view.value.revision, content: content.value })
    if (res.status === 200 && res.data) {
      view.value = {
        revision: res.data.revision,
        group: view.value.group || 'Proxies',
        nodes: res.data.nodes,
      }
      previewAdded.value = []
      content.value = ''
      editingName.value = ''
      setNotice(`Imported ${res.data.added.length} nodes.`)
      return
    }
    setNotice(`import returned ${res.status}`, true)
  } catch (e) {
    setNotice(messageOf(e), true)
    await refresh()
  } finally {
    working.value = false
  }
}

const editNode = (node: FiveGPNNodeView) => {
  editingName.value = node.name
  content.value = node.config || ''
  previewAdded.value = []
  setNotice('', false)
}

const cancelEdit = () => {
  editingName.value = ''
  content.value = ''
  previewAdded.value = []
  setNotice('', false)
}

const updateNode = async () => {
  if (!view.value?.revision || !editingName.value) return
  working.value = true
  try {
    const res = await updateNodeAPI(editingName.value, {
      revision: view.value.revision,
      content: content.value,
    })
    if (res.status === 200 && res.data) {
      view.value = {
        revision: res.data.revision,
        group: view.value.group || 'Proxies',
        nodes: res.data.nodes,
      }
      setNotice(`Updated ${res.data.updated}.`)
      content.value = ''
      editingName.value = ''
      previewAdded.value = []
      return
    }
    setNotice(`update returned ${res.status}`, true)
  } catch (e) {
    setNotice(messageOf(e), true)
    await refresh()
  } finally {
    working.value = false
  }
}

const remove = async (name: string) => {
  if (!view.value?.revision || !window.confirm(`Delete ${name}?`)) return
  working.value = true
  try {
    const res = await deleteNodeAPI(name, { revision: view.value.revision })
    if (res.status === 200 && res.data) {
      view.value = {
        revision: res.data.revision,
        group: view.value.group || 'Proxies',
        nodes: res.data.nodes,
      }
      setNotice(`Deleted ${res.data.removed}.`)
      return
    }
    setNotice(`delete returned ${res.status}`, true)
  } catch (e) {
    setNotice(messageOf(e), true)
    await refresh()
  } finally {
    working.value = false
  }
}

onMounted(refresh)
</script>
