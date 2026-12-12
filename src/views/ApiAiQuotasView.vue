<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, reactive, ref, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import AppIcon from '../components/AppIcon.vue'
import AppDialog from '../components/AppDialog.vue'
import TableState from '../components/TableState.vue'
import TablePagination from '../components/TablePagination.vue'
import { AdminAiQuotaError, AdminUsersError, fetchAdminUsers, isUserId, updateAdminUserAiQuota, type AdminUser, type AiQuota, type AiQuotaMode } from '../api/admin-users'

type Filters = { user: string; name: string }
const route = useRoute()
const router = useRouter()
const one = (key: string, fallback = '') => typeof route.query[key] === 'string' ? String(route.query[key]) : fallback
const filters = computed<Filters>(() => ({ user: one('user').trim().toLowerCase(), name: one('name').trim() }))
const page = computed(() => Number(one('page', '1')))
const size = computed(() => Number(one('size', '10')))
const draft = reactive<Filters>({ user: '', name: '' })
const rows = ref<AdminUser[]>([])
const total = ref<number | null>(null)
const loading = ref(false)
const writing = ref(false)
const listError = ref('')
const formError = ref('')
const notice = ref('')
const dialogOpen = ref(false)
const editing = ref<AdminUser | null>(null)
const editor = reactive<{ mode: AiQuotaMode; dailyLimit: number | null }>({ mode: 'default', dailyLimit: null })
const editorError = ref('')
const hasFilters = computed(() => Object.values(filters.value).some(Boolean))
let listController: AbortController | undefined
let writeController: AbortController | undefined
let generation = 0
let disposed = false

function validate(values: Filters) {
  if (values.user.trim() && !isUserId(values.user.trim())) return '请输入完整的 UUID 用户 ID。'
  if (Array.from(values.name.trim()).length > 64 || Array.from(values.name).some(char => { const code = char.codePointAt(0)!; return code < 32 || (code >= 127 && code <= 159) })) return '昵称最多 64 个字符，不能包含控制字符。'
  return ''
}
function queryError() {
  if (['user', 'name', 'page', 'size'].some(key => Array.isArray(route.query[key]))) return '地址中包含重复参数，请重置筛选。'
  if (!/^[1-9][0-9]{0,4}$/.test(one('page', '1')) || page.value > 10000 || !['5', '10', '20'].includes(one('size', '10'))) return '分页参数无效，请重置筛选。'
  return validate(filters.value)
}
async function unauthenticated() {
  rows.value = []
  total.value = null
  dialogOpen.value = false
  listController?.abort()
  writeController?.abort()
  await router.replace({ name: 'login', query: { redirect: route.fullPath, reason: 'expired' } }).catch(() => { listError.value = '会话已失效，请刷新页面重新登录。' })
}
async function loadList() {
  const current = ++generation
  listController?.abort()
  rows.value = []
  total.value = null
  listError.value = queryError()
  loading.value = false
  notice.value = ''
  if (listError.value) return
  const controller = new AbortController()
  listController = controller
  loading.value = true
  try {
    const result = await fetchAdminUsers({ ...filters.value, page: page.value, size: size.value }, controller.signal)
    if (disposed || current !== generation) return
    rows.value = result.items
    total.value = result.total
    if (result.page !== page.value) await router.replace({ name: 'ai-quotas', query: { ...route.query, page: String(result.page) } })
  } catch (error) {
    if (disposed || current !== generation || error instanceof AdminUsersError && error.kind === 'cancelled') return
    if (error instanceof AdminUsersError && error.status === 401) { await unauthenticated(); return }
    listError.value = error instanceof AdminUsersError ? error.message : '用户查询失败，请重试。'
  } finally { if (!disposed && current === generation) loading.value = false }
}
function buildQuery(values: Filters, nextPage = 1, nextSize = size.value) {
  const query: Record<string, string> = { page: String(nextPage), size: String([5, 10, 20].includes(nextSize) ? nextSize : 10) }
  for (const key of ['user', 'name'] as const) if (values[key].trim()) query[key] = key === 'user' ? values[key].trim().toLowerCase() : values[key].trim()
  return query
}
async function navigate(query: Record<string, string>) {
  const destination = { name: 'ai-quotas', query }
  if (router.resolve(destination).fullPath === route.fullPath) await loadList()
  else await router.push(destination)
}
async function submitFilters() { formError.value = validate(draft); if (!formError.value) await navigate(buildQuery(draft)) }
async function resetFilters() { Object.assign(draft, { user: '', name: '' }); formError.value = ''; await navigate(buildQuery(draft)) }
function changePage(value: number, nextSize: number) { return navigate(buildQuery(filters.value, value, nextSize)) }
function displayName(user: AdminUser) { return user.nickname || '未设置昵称' }
function initial(user: AdminUser) { return Array.from(displayName(user))[0] }
function quotaText(quota: AiQuota) {
  if (quota.mode === 'unlimited') return '不限额度'
  if (quota.mode === 'custom') return `自定义 ${quota.dailyLimit} 次/天`
  return '默认 50 次/天'
}
function quotaClass(quota: AiQuota) { return quota.mode === 'unlimited' ? 'tag tag-green' : quota.mode === 'custom' ? 'tag tag-blue' : 'tag tag-gray' }
function openQuota(user: AdminUser) {
  editing.value = user
  editor.mode = user.aiQuota.mode
  editor.dailyLimit = user.aiQuota.mode === 'custom' ? user.aiQuota.dailyLimit : 200
  editorError.value = ''
  dialogOpen.value = true
}
function closeQuota() { if (writing.value) return; dialogOpen.value = false; editing.value = null; editorError.value = '' }
function setMode(mode: AiQuotaMode) { editor.mode = mode; editorError.value = '' }
async function saveQuota() {
  if (!editing.value || writing.value) return
  const dailyLimit = Number(editor.dailyLimit)
  if (editor.mode === 'custom' && (!Number.isInteger(dailyLimit) || dailyLimit < 1 || dailyLimit > 1000)) { editorError.value = '自定义次数须为 1–1000 的整数。'; return }
  writing.value = true
  writeController?.abort()
  writeController = new AbortController()
  try {
    const id = editing.value.id
    const result = await updateAdminUserAiQuota(id, editor.mode === 'custom' ? { mode: 'custom', dailyLimit } : { mode: editor.mode }, writeController.signal)
    const row = rows.value.find(item => item.id === id)
    if (row) row.aiQuota = result.aiQuota
    const name = displayName(editing.value)
    dialogOpen.value = false
    editing.value = null
    notice.value = `${name} 的 AI 额度已更新为：${quotaText(result.aiQuota)}。`
    await nextTick()
    document.getElementById(`ai-quota-${id}`)?.focus()
  } catch (error) {
    if (error instanceof AdminAiQuotaError && error.kind === 'cancelled') return
    if (error instanceof AdminAiQuotaError && error.status === 401) { await unauthenticated(); return }
    editorError.value = error instanceof AdminAiQuotaError ? error.message : '额度保存失败，请重试。'
  } finally { writing.value = false }
}
watch(() => JSON.stringify(['user', 'name', 'page', 'size'].map(key => route.query[key])), () => { Object.assign(draft, filters.value); formError.value = ''; dialogOpen.value = false; void loadList() }, { immediate: true })
onBeforeUnmount(() => { disposed = true; ++generation; listController?.abort(); writeController?.abort() })
</script>

<template>
  <section class="business-page api-quota" aria-labelledby="api-quota-title">
    <div class="page-head"><div><h1 id="api-quota-title" class="page-title">AI 额度</h1><p class="page-desc">维护用户 AI 快速记账的每日解析次数；额度调整即时生效，并写入管理员操作日志。</p></div><span class="tag tag-blue">真实接口 · 可维护</span></div>
    <div class="banner banner-info"><AppIcon name="i-info" /><div>默认每人每天 <b>50 次</b>；自定义范围 <b>1–1000 次</b>；<b>不限额</b>账号不受个人限制，也不计入全站每日 500 次额度。</div></div>
    <p v-if="notice" class="ops-feedback" role="status">{{ notice }}</p>
    <div class="card query-card">
      <form class="filter-bar" aria-label="用户筛选" @submit.prevent="submitFilters">
        <div class="field query-field"><label class="field-label" for="api-quota-user">用户 ID</label><input id="api-quota-user" v-model="draft.user" class="input num" maxlength="36" placeholder="完整 UUID" aria-describedby="api-quota-filter-error"></div>
        <div class="field query-field wide-field"><label class="field-label" for="api-quota-name">昵称</label><input id="api-quota-name" v-model="draft.name" class="input" maxlength="64" placeholder="昵称关键词" aria-describedby="api-quota-filter-error"></div>
        <div class="filter-actions"><button class="btn btn-primary" type="submit" :disabled="loading"><AppIcon name="i-search" size="sm" />查询</button><button class="btn" type="button" @click="resetFilters">重置</button></div>
      </form>
      <p v-show="formError" id="api-quota-filter-error" class="field-error filter-error" role="alert">{{ formError }}</p>
      <div v-if="hasFilters" class="filter-chips"><span v-if="filters.user">用户 ID：{{ filters.user }}</span><span v-if="filters.name">昵称：{{ filters.name }}</span></div>
    </div>
    <div class="card table-card" :aria-busy="loading">
      <div class="table-toolbar"><span class="note">{{ loading ? '正在查询用户…' : total === null ? '查询尚未完成' : `共 ${total} 位可查询用户` }}</span><span v-if="hasFilters" class="tag tag-blue">已应用筛选</span><button class="btn btn-sm" type="button" :disabled="loading" @click="loadList">刷新列表</button></div>
      <div v-if="!loading && !listError && rows.length" class="table-wrap" role="region" aria-label="用户 AI 额度列表" tabindex="0"><table class="tbl"><thead><tr><th scope="col">用户 ID</th><th scope="col">昵称</th><th scope="col">AI 额度</th><th scope="col" class="op-cell">操作</th></tr></thead><tbody><tr v-for="user in rows" :key="user.id"><td><span class="num api-quota-id" :title="user.id">{{ user.id }}</span></td><td><div class="user-cell"><span class="avatar avatar-sm" aria-hidden="true">{{ initial(user) }}</span><span class="api-quota-name">{{ displayName(user) }}</span></div></td><td><span :class="quotaClass(user.aiQuota)"><i class="dot" />{{ quotaText(user.aiQuota) }}</span></td><td class="op-cell"><button :id="`ai-quota-${user.id}`" class="btn btn-text btn-sm" type="button" @click="openQuota(user)">设置额度</button></td></tr></tbody></table></div>
      <TableState v-if="loading" state="loading" title="正在查询用户" description="通过管理员接口读取用户额度。" />
      <TableState v-else-if="listError" state="error" title="用户查询未完成" :description="listError" @retry="loadList" />
      <TableState v-else-if="!rows.length" :state="hasFilters ? 'noresult' : 'empty'" :title="hasFilters ? '未找到符合条件的用户' : '暂无可查询用户'" :description="hasFilters ? '请调整筛选条件，或清空筛选后重试。' : '接口返回空列表；已软删除用户不在查询范围。'" @reset="resetFilters" />
      <TablePagination v-if="total !== null" :page="page" :page-size="size" :total="total" :disabled="loading || Boolean(listError)" @change="changePage" />
      <p class="table-footnote">额度只作用于 AI 快速记账解析接口；不限额账号的调用不占用全站每日 500 次总额度。修改记录写入操作日志，不包含任何密钥内容。</p>
    </div>
    <AppDialog :model-value="dialogOpen" title="设置 AI 额度" @update:model-value="value => { if (!value) closeQuota() }">
      <template v-if="editing">
        <div class="dialog-user"><span class="avatar avatar-lg" aria-hidden="true">{{ initial(editing) }}</span><div><h3>{{ displayName(editing) }}</h3><span class="num text-3">{{ editing.id }}</span></div></div>
        <div class="quota-options" role="radiogroup" aria-label="额度模式">
          <label class="quota-option" :class="{ selected: editor.mode === 'default' }">
            <input type="radio" name="ai-quota-mode" value="default" :checked="editor.mode === 'default'" data-dialog-autofocus @change="setMode('default')">
            <span><span class="opt-title">默认额度</span><span class="opt-desc">跟随全局默认：<b>50 次/天</b>，计入全站每日 500 次额度。</span></span>
          </label>
          <label class="quota-option" :class="{ selected: editor.mode === 'custom' }">
            <input type="radio" name="ai-quota-mode" value="custom" :checked="editor.mode === 'custom'" @change="setMode('custom')">
            <span><span class="opt-title">自定义额度</span><span class="opt-desc">单独设置每日次数（1–1000），计入全站每日 500 次额度。</span>
              <span class="custom-row"><input v-model.number="editor.dailyLimit" class="input num" type="number" min="1" max="1000" step="1" aria-label="自定义每日次数"><span class="unit">次/天</span></span>
            </span>
          </label>
          <label class="quota-option" :class="{ selected: editor.mode === 'unlimited' }">
            <input type="radio" name="ai-quota-mode" value="unlimited" :checked="editor.mode === 'unlimited'" @change="setMode('unlimited')">
            <span><span class="opt-title">不限额</span><span class="opt-desc">不受个人次数限制，且<b>不计入全站每日 500 次额度</b>；仅建议管理员自用或测试账号。</span></span>
          </label>
        </div>
        <p v-show="editorError" class="field-error" role="alert">{{ editorError }}</p>
        <p class="detail-note">保存后立即生效。该操作会写入操作日志（管理员、用户、时间、结果），不记录任何密钥。</p>
      </template>
      <template #footer><button class="btn" type="button" :disabled="writing" @click="closeQuota">取消</button><button class="btn btn-primary" type="button" :disabled="writing" @click="saveQuota">{{ writing ? '保存中…' : '保存' }}</button></template>
    </AppDialog>
  </section>
</template>

<style scoped>
.api-quota-id { display: inline-block; max-width: 190px; vertical-align: middle; text-align: left; white-space: normal; overflow-wrap: anywhere; }
.api-quota-name { max-width: 180px; white-space: normal; overflow-wrap: anywhere; }
.api-quota .avatar, .dialog-user .avatar { flex-shrink: 0; background: var(--primary-light); color: var(--primary); }
.dialog-user { display: flex; align-items: center; gap: 10px; padding: 10px 12px; background: var(--fill-1); border-radius: var(--radius-md); margin-bottom: 16px; }
.dialog-user h3 { font-size: 13.5px; }
.dialog-user .num { display: block; margin-top: 2px; font-size: 12px; overflow-wrap: anywhere; }
.quota-options { display: flex; flex-direction: column; gap: 10px; }
.quota-option { display: flex; gap: 10px; align-items: flex-start; padding: 12px; border: 1px solid var(--border); border-radius: var(--radius-md); cursor: pointer; transition: border-color .15s, background .15s; }
.quota-option:hover { border-color: var(--primary); }
.quota-option.selected { border-color: var(--primary); background: var(--primary-lighter); }
.quota-option input[type="radio"] { margin-top: 2px; accent-color: var(--primary); }
.opt-title { display: block; font-size: 13.5px; font-weight: 500; }
.opt-desc { display: block; font-size: 12px; color: var(--text-3); line-height: 1.6; margin-top: 2px; }
.opt-desc b { color: var(--text-2); font-weight: 600; }
.custom-row { display: flex; align-items: center; gap: 8px; margin-top: 8px; }
.custom-row .input { width: 120px; }
.custom-row .unit { font-size: 12.5px; color: var(--text-3); }
.detail-note { margin-top: 14px; }
@media (max-width: 768px) {
  .api-quota .btn { min-height: 44px; }
}
</style>
